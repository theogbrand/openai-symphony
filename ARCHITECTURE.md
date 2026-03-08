# Architecture: Cron → Dispatch → Ralph Loop

This document distils the core runtime architecture of Symphony: **a cron job
polling Linear for tickets, dispatching each to an isolated worker that runs a
Ralph-style turn loop, using a single Linear comment as a persistent workpad**.

---

## 1. The Cron: Orchestrator Polling Loop

**File:** `elixir/lib/symphony_elixir/orchestrator.ex`

The `Orchestrator` is an OTP `GenServer` that acts as the scheduler. It
maintains a self-rescheduling timer (`:tick` → `:run_poll_cycle` → next
`:tick`) that fires every `polling.interval_ms` (default 5 s).

Each poll cycle does:

```
:tick
  → refresh_runtime_config(state)
  → :run_poll_cycle
      → maybe_dispatch(state)
          1. Config.validate!()            — verify WORKFLOW.md is well-formed
          2. Tracker.fetch_candidate_issues() — Linear GraphQL query for project issues
          3. choose_issues(issues, state)  — filter, sort by priority, dispatch
      → schedule_tick(poll_interval_ms)    — re-arm timer
```

**Key state** (`Orchestrator.State`):

| Field                  | Purpose                                       |
|------------------------|-----------------------------------------------|
| `running`              | `%{issue_id => %{pid, ref, issue, tokens…}}`  |
| `claimed`              | `MapSet` of issue IDs with active workers     |
| `completed`            | `MapSet` of issue IDs that finished normally   |
| `retry_attempts`       | `%{issue_id => {attempt, metadata}}`           |
| `max_concurrent_agents`| Concurrency cap from WORKFLOW.md               |
| `poll_interval_ms`     | Polling cadence from WORKFLOW.md               |

---

## 2. Dispatch: Spawning a Worker per Ticket

**File:** `elixir/lib/symphony_elixir/orchestrator.ex` (lines 598–647)

When `choose_issues/2` selects a candidate, `dispatch_issue/3` is called:

```
dispatch_issue(state, issue, attempt)
  → revalidate_issue_for_dispatch()   — re-fetch from Linear to avoid stale dispatch
  → do_dispatch_issue(state, issue, attempt)
      → Task.Supervisor.start_child(TaskSupervisor, fn ->
            AgentRunner.run(issue, recipient, attempt: attempt)
        end)
      → Process.monitor(pid)
      → Store {pid, ref, identifier, issue, session_id, tokens…} in state.running
```

**Dispatch guards** (`should_dispatch_issue?/5`):
- Issue is in an active state (`Todo`, `In Progress`, `Merging`, `Rework`)
- Issue is not in a terminal state (`Done`, `Closed`, `Cancelled`)
- `Todo` issues are not blocked by non-terminal dependencies
- Issue is not already `claimed` or `running`
- Global concurrency slots available (`max_concurrent_agents`)
- Per-state concurrency slots available

**Worker lifecycle** is monitored via `handle_info({:DOWN, ref, …})`:
- `:normal` exit → mark completed, schedule a continuation check (re-dispatch
  if the issue is still active)
- Abnormal exit → schedule retry with exponential backoff
  (`10s × 2^attempt`)

---

## 3. The Ralph Loop: Turn-Based Agent Iteration

**File:** `elixir/lib/symphony_elixir/agent_runner.ex`

Each dispatched worker runs `AgentRunner.run/3`, which executes the **Ralph
loop** — a recursive turn-based cycle within a single Codex session:

```
AgentRunner.run(issue, recipient, opts)
  1. Workspace.create_for_issue(issue)     — git clone into isolated directory
  2. Workspace.run_before_run_hook(…)      — pre-run shell hook
  3. run_codex_turns(workspace, issue, …)  — the loop
  4. Workspace.run_after_run_hook(…)       — post-run shell hook

run_codex_turns(workspace, issue, …)
  → AppServer.start_session(workspace)
  → do_run_codex_turns(session, …, turn=1, max_turns=20)   ← recursive

do_run_codex_turns(session, workspace, issue, …, turn, max_turns)
  1. build_turn_prompt(issue, turn)
       - Turn 1:  full prompt from WORKFLOW.md template (Solid/Liquid)
       - Turn 2+: short continuation guidance
  2. AppServer.run_turn(session, prompt, issue)
       - Sends JSON-RPC to Codex process via Erlang port
       - Codex executes, may call tools (linear_graphql, shell, etc.)
       - Returns on turn completion
  3. continue_with_issue?(issue)
       - Fetches fresh issue state from Linear
       - If still active AND turn < max_turns → recurse (turn + 1)
       - If still active AND turn = max_turns → return :ok
         (orchestrator will re-dispatch after normal-exit continuation check)
       - If terminal/inactive → return :ok (done)
```

This is the "Ralph" pattern: **prompt → execute → check state → loop or
stop**. The agent keeps working in consecutive turns until either the issue
leaves an active state or it exhausts `max_turns` (default 20). If
`max_turns` is hit but the issue is still active, the orchestrator's
`:DOWN`-handler schedules a continuation re-dispatch.

---

## 4. The Workpad: Linear Comment as Persistent State

**File:** `elixir/WORKFLOW.md` (lines 79–84, 139–166, 292–326)

The agent's durable memory across turns (and across re-dispatches) is a
**single Linear comment** on the issue, called the **Codex Workpad**:

### How it works

1. **Bootstrap:** On first arrival at a `Todo` issue, the agent creates a
   comment with the header `## Codex Workpad`.
2. **Reuse:** On subsequent turns or re-dispatches, the agent searches for an
   existing comment matching that header and edits it in place — never
   creating a second one.
3. **Read-before-write:** Every turn begins by opening and reading the workpad
   to restore context about completed work, current plan, and blockers.
4. **Edit-in-place:** Progress, checklist updates, validation results, and
   handoff notes are written back to the same comment via Linear's GraphQL API.

### Workpad structure

```markdown
## Codex Workpad

```text
<hostname>:<abs-workdir>@<short-sha>
```

### Plan
- [ ] 1. Parent task
  - [ ] 1.1 Child task

### Acceptance Criteria
- [ ] Criterion 1

### Validation
- [ ] targeted tests: `<command>`

### Notes
- <progress note>

### Confusions
- <anything unclear during execution>
```

### Why a comment?

- **Persistence across process boundaries:** The Elixir worker process is
  ephemeral; the comment survives crashes, retries, and re-dispatches.
- **Visibility:** Humans can see progress on the Linear issue in real time.
- **No external state store:** Linear itself is the database.

### Tool bridge

The agent talks to Linear via a `linear_graphql` dynamic tool
(`elixir/lib/symphony_elixir/codex/dynamic_tool.ex`) that proxies raw
GraphQL mutations/queries through `Linear.Client.graphql/3`
(`elixir/lib/symphony_elixir/linear/client.ex`).

---

## 5. Key Files at a Glance

### Orchestration & Scheduling

| File | Role |
|------|------|
| `elixir/lib/symphony_elixir/orchestrator.ex` | Cron loop, dispatch, concurrency, retries |
| `elixir/lib/symphony_elixir/agent_runner.ex` | Per-issue Ralph loop (turn iteration) |
| `elixir/lib/symphony_elixir.ex` | OTP Application entry; boots supervisors |

### Configuration

| File | Role |
|------|------|
| `elixir/WORKFLOW.md` | YAML front matter (config) + Liquid body (prompt template) |
| `elixir/lib/symphony_elixir/config.ex` | Parses/validates WORKFLOW.md config sections |
| `elixir/lib/symphony_elixir/workflow.ex` | Loads WORKFLOW.md (YAML + Markdown split) |
| `elixir/lib/symphony_elixir/workflow_store.ex` | Caches workflow, hot-reloads on change |

### Linear Integration

| File | Role |
|------|------|
| `elixir/lib/symphony_elixir/linear/client.ex` | GraphQL client: queries, pagination, issue normalization |
| `elixir/lib/symphony_elixir/linear/adapter.ex` | Tracker impl: `create_comment/2`, `update_issue_state/2` |
| `elixir/lib/symphony_elixir/linear/issue.ex` | Normalized `Issue` struct |
| `elixir/lib/symphony_elixir/tracker.ex` | Adapter interface (routes to Linear or Memory) |

### Codex / Agent Execution

| File | Role |
|------|------|
| `elixir/lib/symphony_elixir/codex/app_server.ex` | Codex process I/O via JSON-RPC over Erlang port |
| `elixir/lib/symphony_elixir/codex/dynamic_tool.ex` | Exposes `linear_graphql` tool to Codex |
| `elixir/lib/symphony_elixir/prompt_builder.ex` | Renders prompt from WORKFLOW.md via Solid template engine |

### Workspace

| File | Role |
|------|------|
| `elixir/lib/symphony_elixir/workspace.ex` | Per-issue workspace: create, hooks, cleanup |

---

## 6. End-to-End Flow

```
                    WORKFLOW.md
                    (config + prompt template)
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│                    Orchestrator (GenServer)                   │
│                                                              │
│  :tick ──► fetch_candidate_issues() ──► choose & dispatch    │
│    ▲              (Linear GraphQL)           │               │
│    │                                         ▼               │
│    │         ┌──────────────────────────────────────┐        │
│    │         │  Task.Supervisor.start_child(fn ->   │        │
│    │         │    AgentRunner.run(issue)             │        │
│    │         │  end)                                 │        │
│    │         └──────────────┬───────────────────────┘        │
│    │                        │                                │
│    │              Process.monitor(pid)                        │
│    │                        │                                │
│    │                        ▼                                │
│    │         ┌──────────────────────────────────────┐        │
│    │         │         AgentRunner (Ralph Loop)      │        │
│    │         │                                       │        │
│    │         │  Workspace.create_for_issue()         │        │
│    │         │        │                              │        │
│    │         │        ▼                              │        │
│    │         │  ┌─── Turn 1 ◄──────────────────┐    │        │
│    │         │  │  build prompt (WORKFLOW.md)   │    │        │
│    │         │  │  AppServer.run_turn()         │    │        │
│    │         │  │    ├─ Codex executes          │    │        │
│    │         │  │    ├─ reads/edits workpad     │    │        │
│    │         │  │    │  (linear_graphql tool)   │    │        │
│    │         │  │    └─ writes code, runs tests │    │        │
│    │         │  │  continue_with_issue?()       │    │        │
│    │         │  │    ├─ still active → Turn N+1 ┘    │        │
│    │         │  │    └─ done/inactive → return :ok   │        │
│    │         │  └────────────────────────────────    │        │
│    │         └──────────────┬───────────────────────┘        │
│    │                        │                                │
│    │              {:DOWN, ref, …, reason}                     │
│    │                        │                                │
│    │         :normal → schedule continuation check            │
│    │         error  → schedule retry (exponential backoff)    │
│    │                        │                                │
│    └────────────────────────┘                                │
└──────────────────────────────────────────────────────────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │   Linear Issue      │
              │                     │
              │  State transitions: │
              │  Todo → In Progress │
              │  → Human Review     │
              │  → Merging → Done   │
              │                     │
              │  ## Codex Workpad   │  ◄── single comment =
              │  - Plan             │      persistent agent state
              │  - Acceptance       │
              │  - Validation       │
              │  - Notes            │
              └─────────────────────┘
```
