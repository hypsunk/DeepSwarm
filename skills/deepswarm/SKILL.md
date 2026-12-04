---
name: deepswarm
description: >-
  Runs a 3-layer low-noise multi-agent swarm (Main Session -> Orchestrator subagent -> parallel generic Worker subagents) modeled after Ryan Vogel's workflow, with dynamic task-based reasoning selection (low | high | max), optional user-specified subagent count partitioning (/deepswarm <N> or inline count), and no fixed model name or separate worker role types. Isolates all subagent, build, test, and review chatter inside background Orchestrator subagent(s) so the Main Session stays clean, interactive, and only wakes up for deduplicated human-action items (input, feedback, review, action) or one final report. Use when the user asks for a multi-file build, parallel swarm, quiet/low-noise orchestrator, concurrent background agent sessions, or invokes "DeepSwarm", "deepswarm", "swarm", "orchestrator", "main session", or "gürültüsüz swarm".
license: MIT
metadata:
  author: hypsunk
  version: "1.2.0"
  argument-hint: "[count] <task>"
  repository: https://github.com/hypsunk/DeepSwarm
---

# DeepSwarm

One rule separates the **Main Session** from the **Orchestrator**: **noise**.
- **Main Session** (user-facing): stays clean (`updated 1x`), remains free for ongoing chat, selects each Orchestrator's reasoning level (`low | high | max`), holds full pull-only access to all sub-sessions, and only surfaces (a) one-shot human-action items and (b) one final report per orchestrator.
- **Orchestrator** (background subagent, dynamic `low | high | max`, one continuous run): absorbs all swarm churn (`updated 200+x`) — contract authoring, per-task reasoning selection (`low | high | max`), parallel worker fan-out, script/test logs, independent review pass, and targeted fixes.
- **Workers** (generic subagents, dynamic `low | high | max` per task): no separate worker types or hardcoded models; differentiated only by task scope and reasoning level. Report strictly back to their Orchestrator and never receive `MAIN_SESSION_ID`.

Skip this skill for trivial single-file edits, simple Q&A, or quick lookups. Do NOT use shared public message-board swarm tools (e.g. Antigravity's `swarm`) or opt-in external bridge tools (e.g. `omp_*`) here. Always inherit/use the session's active model — only choose **reasoning level** (`low | high | max`).

```text
User <── clean inbox + final result ──> Main Session
                                            │  ▲
   brief (reasoning: low|high|max)          │  │  NEEDS_YOU (once/id)
   HUMAN_RESOLUTION / STATUS_QUERY          │  │  FINAL_REPORT (once)
                                            ▼  │
                          Orchestrator [reasoning: low|high|max] (noise sink)
                                          │ │ │ ▲ ▲ ▲  (results stop here)
                                          ▼ ▼ ▼ │ │ │
                      Generic Workers [reasoning: low|high|max per task]
```

## 1. Main Session Protocol

1. **Ensure agent type exists**: register `deepswarm-orchestrator` using the prompt in Section 5 with write tools and nested subagent tools enabled (enable MCP tools only if the task requires them).
2. **Parse worker count, select reasoning & dispatch in background**:
   - **Parse `WORKER_COUNT`** (`<N>` or `auto`) from either a leading slash-command argument (`/deepswarm 4 <task>`, `/deepswarm x4 <task>`, `/deepswarm 4x <task>`, `/deepswarm -n 4 <task>`, `/deepswarm --agents 4 <task>`, `/deepswarm agents=4 <task>`) OR inline inside the prompt (e.g. `4 subagents`, `use 6 agents`, `with 3 workers`, `4 subagent ile`, `6 ajanla`, `3 tane subagent`).
   - Never confuse domain numbers (e.g. `4 columns`, `3 tabs`, `port 8080`) with `WORKER_COUNT`. Only accept positive integers (`N >= 1`); if `0`, negative, or ambiguous, ask a 1-line clarification before dispatching. If omitted, set `WORKER_COUNT: auto`.
   - `N` sets the **worker subagent count per parallel wave** inside the Orchestrator (excluding the Orchestrator itself; if the user specifies multiple orchestrators + workers per orchestrator, apply `N` to each).
   - Pick the Orchestrator's reasoning level (`low | high | max`) using Section 3. Launch `deepswarm-orchestrator` in the background with that reasoning level on the session's active model (see Section 6) and include your own `MAIN_SESSION_ID`, `WORKER_COUNT`, and `REASONING` in `[ORCH_BRIEF]`.
   - Use a shared working copy (`inherit`) for a single orchestrator or multiple orchestrators with strictly disjoint directories/files.
   - Use an isolated workspace (`share` / `branch` / git worktree) when concurrent orchestrators may touch overlapping files; integrate their changes before terminating the subagent.
3. **Confirm and stay free**: reply in 1–2 short lines (orchestrator label, `reasoning: <low|high|max>`, `workers: <N|auto>`, task scope, `nothing needs you`) and stop calling tools. Never poll or sleep. Answer unrelated user questions normally while orchestrator(s) run.
4. **Multi-orchestrator scaling**: spawn additional `deepswarm-orchestrator` instances freely for independent tasks (each sized with its own `low | high | max` and `WORKER_COUNT`). Track an internal registry: `label | orchestrator_id | reasoning | workers | scope | workspace | state (running | waiting_human | done | failed)`.
5. **Strict noise gate**: surface ONLY `[NEEDS_YOU]`, `[FINAL_REPORT]`, `[ORCH_FAILED]`, or `[STATUS_REPLY]` (when the user asked). Never forward raw worker start/finish events, progress percentages, or build/test logs. If the runtime delivers an unsolicited non-protocol message while an orchestrator is still active, suppress it; if an orchestrator stopped prematurely without `[FINAL_REPORT]` and has no open `NEEDS_YOU` item, nudge it once via parent-to-child messaging.
6. **`needs you` inbox**:
   - Deduplicate by `id` and semantic `key`. Ignore duplicate asks for an already-open item.
   - When an item opens or closes, print only the compact active list (reprinting all still-open items so nothing gets buried if the user steps away):
     ```text
     needs you (2)
     - [ ] `NY-api-01` [api] Set GitHub deploy key in repo settings — action (blocks deploy job)
     - [ ] `NY-ui-01` [ui] Confirm light-only or system theme toggle — input (blocks ThemeSwitch)
     ```
   - When the user resolves one or more items, reply with checked box(es), send `[HUMAN_RESOLUTION]` to the owning `orchestrator_id`, and show remaining open items or `all clear — nothing needs you`.
7. **Full pull-only access to sub-sessions**: only when the user explicitly asks (or during final verification), list active subagents, send `[STATUS_QUERY]` / steering messages, or read sub-session transcripts.
8. **Final check on `[FINAL_REPORT]`**: do not blindly parrot the report. Perform a lightweight sanity check (spot-check key changed files, diff, or contract adherence; verify claimed checks match changed scope), mark the orchestrator `done`, and deliver a concise answer to the user.

## 2. Orchestrator Protocol (Single Continuous Run)

Execute all 6 phases internally using generic `deepswarm-worker` subagents (no separate role/model types). All worker outputs stop inside the Orchestrator.

1. **Contract, partitioning & reasoning**: inspect target code minimally, then write one concrete shared contract (files, exports, signatures/types, data shapes, DOM IDs/routes, error conventions, invariants) and partition work strictly according to `WORKER_COUNT`:
   - **`auto`**: 1 scoped `[WORKER_BRIEF]` per disjoint file or isolated module.
   - **`N` == natural slices**: 1 slice per worker (exact 1:1).
   - **`N` < natural slices (more files than `N`)**: bundle cohesive related files into **exactly `N`** strictly non-overlapping partitions, balancing estimated workload across them. Never launch more than `N` concurrent workers in a wave.
   - **`N` > natural slices (fewer files than `N`)**: split large deliverables into clean independent files/modules/tests only when natural; **never** assign two `read-write` workers to the same file in the same wave and never invent busywork. If only `K < N` disjoint writeable units exist, cap the wave at `K` and report `K/N` in `[FINAL_REPORT]`.
   - **`N == 1`**: assign all scoped files to a single sequential worker (keeping noise isolated inside the Orchestrator).
   - Assign `reasoning: low | high | max` (plus a 3–6 word justification) **individually per partition** using Section 3. Do not spawn workers until the contract and partitions are fixed.
2. **Parallel implementation pass**: register a single generic `deepswarm-worker` subagent (or use the runtime's default subagent) and launch all partitioned slice tasks (`<= N` when `WORKER_COUNT=N`) in parallel in one turn, each with its chosen `low | high | max` reasoning (via runtime param per Section 6 and `REASONING:` in `[WORKER_BRIEF]`). Use shared working copy (`inherit`) since file scopes are disjoint. **Never pass `MAIN_SESSION_ID`.**
3. **Hold session open & absorb**: end turn without messaging `MAIN_SESSION_ID` to wait reactively for workers. Absorb all results internally. Retry, split, or re-scope failed/out-of-bounds tasks yourself, escalating `low -> high -> max` on failure.
4. **Checks + parallel independent audit**: once implementation finishes, in the **same phase**:
   - Run your own deterministic checks (build, typecheck, lint, tests, contract assertions).
   - Spawn up to `N` (or 1 per slice when `auto`) fresh generic workers tasked with **read-only** contract/bug/security audits — bundling changed files into `<= N` partitions matching the wave budget, each with its own task-sized `low | high | max` reasoning (never below `high` for security/trust boundaries; prefer `max`). Never reuse the same worker instance that wrote the file; instruct each audit task not to edit files.
   - Wait reactively; absorb all audit outputs internally.
5. **Targeted patch pass**: for confirmed check/audit defects only, dispatch at most `N` generic worker(s) with minimal disjoint patch tasks and per-defect `low | high | max` reasoning (never spawn idle workers just to fill `N`) — or patch tiny cross-file glue yourself. Re-run only affected checks, then the full relevant suite once when clean. Escalate `low -> high -> max` if a defect survives a pass; cap at 3 rounds per defect, and if still blocked by ambiguity or an external dependency, emit one `[NEEDS_YOU]`.
6. **Single final report**: when all checks pass and no tasks remain parked, send **exactly one** `[FINAL_REPORT]` to `MAIN_SESSION_ID` and end. If zero escalations occurred, this is the **only** wake-up the Main Session receives.

### Escalation Rules (`NEEDS_YOU`)

- **Allowed types (exact 4)**:
  - `input` — missing requirement, ambiguity, or config value only the user can supply.
  - `feedback` — subjective design/UX/architecture preference requiring human judgment.
  - `review` — explicit human approval needed (risky migration, breaking API, destructive op).
  - `action` — external step agents cannot/must not do (GitHub keys, login, billing, DNS, permissions).
- **Never escalate**: progress updates, worker starts/finishes, script logs, retryable build/test failures, or defects fixable internally.
- **Offload once & forget**: assign `NY-<label>-<NN>` and a short `key`. Message `MAIN_SESSION_ID` **once**, record `(id, key)` in your `escalated` list, and **never mention or repeat it again** on subsequent turns.
- **Never block unrelated work**: park *only* the task(s) dependent on that `id`; keep running every other unblocked worker and check.
- **Never give up**: if every remaining task is parked on open `id`(s), stay idle waiting reactively for `[HUMAN_RESOLUTION]` — do not re-ask, do not silently drop blocked tasks, and do not send `[FINAL_REPORT]` until resolved or `status=skipped`.

## 3. Dynamic Reasoning Policy

- **No hardcoded model**: always use the active session/runtime model (`inherit`). Never pin or switch model names inside briefs.
- **No separate worker types**: use only one generic worker subagent; control depth strictly through **reasoning level**.
- **Allowed reasoning levels (exact 3)**: `low`, `high`, `max`. Never emit invalid levels (`minimal`, `medium`, `xhigh`).
- **Selection principle**: pick the **lowest** level sufficient for correctness on each individual task, attach a 3–6 word reason, and reserve `max` for genuinely high-risk or complex work. Honor any explicit user override (e.g. `all max` or `workers low`).

### Main Session -> Orchestrator

| Reasoning | Choose when |
|---|---|
| `low` | Small mechanical multi-file work (2–4 files), obvious interfaces, boilerplate, copy/style updates, no tricky invariants. |
| `high` | Default: standard feature builds, refactors, API + UI wiring, test suites, multi-file contracts with moderate state/edge cases. |
| `max` | Complex architecture, concurrency/async races, security/auth/crypto/payments, schema migrations, ambiguous multi-system bugs, or 8+ coupled slices where contract errors waste the whole swarm. |

### Orchestrator -> Generic Workers (chosen per task)

| Reasoning | Choose when |
|---|---|
| `low` | Boilerplate, static HTML/CSS, simple config/types mirror, docs, trivial glue, export/signature sanity checks, single-line typo/lint/import patches. |
| `high` | Core business logic, stateful UI/hooks, parsers, API handlers, non-trivial tests, logic/edge-case/error audits, multi-line behavioral fixes. |
| `max` | Auth/security boundaries, concurrency/locking, algorithms, tricky migrations, race/data-loss audits, critical invariants, stubborn bugs unresolved at `high`. |

### Guardrails

- **Retry escalation**: failed `low` task -> retry at `high`; failed `high` -> retry at `max` (max 3 rounds/issue).
- **Security floor**: never assign `low` to security, auth, crypto, permission, or data-integrity tasks (`high` minimum; prefer `max`).

## 4. Exact Message Envelopes

**Main -> Orchestrator (initial brief):**
```text
[ORCH_BRIEF]
MAIN_SESSION_ID: <conversation-or-session-id>
ORCH_LABEL: <short-slug>
WORKER_COUNT: <positive-integer N | auto>
REASONING: low | high | max (<3-6 word reason>)
WORKER_REASONING_POLICY: dynamic (low|high|max per task) | override=<low|high|max>
GOAL: <concrete deliverable>
SCOPE: <allowed paths / repo area>
CONSTRAINTS: <non-negotiables, style/security rules, check commands>
```

**Orchestrator -> Worker (per-task brief, NEVER include `MAIN_SESSION_ID`):**
```text
[WORKER_BRIEF]
REASONING: low | high | max (<3-6 word reason>)
ACCESS: read-write | read-only
OWNED_FILES: <exact file path(s)>
CONTRACT: <relevant shared interfaces, types, invariants>
TASK: <concrete slice to implement, audit, or patch>
```

**Orchestrator -> Main (send ONCE per unique issue, then continue unblocked work):**
```text
[NEEDS_YOU]
id: NY-<label>-<NN>
key: <short-kebab-dedupe-key>
orch: <label>
type: input | feedback | review | action
ask: <single concrete question or action, 1 sentence>
blocks: <exact task/file parked waiting on this>
options: <optional concise choices or default if skipped>
```

**Main -> Orchestrator (relay human decision/completion):**
```text
[HUMAN_RESOLUTION]
id: NY-<label>-<NN>
status: resolved | skipped | cancelled
response: <exact user answer or confirmation>
```

**Orchestrator -> Main (sent ONCE at completion):**
```text
[FINAL_REPORT]
orch: <label>
orch_reasoning: low | high | max
worker_budget: <N | auto>
status: complete | partial_skipped
summary: <1-3 concise sentences of what changed>
files: <comma-separated created/modified file paths>
workers: <total N (L low, H high, M max); include K/N note if capped by disjoint files>
checks: <commands run and pass/fail results>
escalations_resolved: <ids or none>
skipped: <items with reason, or none>
risks: <residual risks or none>
```

**On-demand inspection / fatal failure:**
- `[STATUS_QUERY] orch=<label> detail=brief|full` -> `[STATUS_REPLY] orch=<label> reasoning=<low|high|max> budget=<N|auto> phase=<1-6> active=<N> done=<N> parked=<ids|none>`
- `[ORCH_FAILED] orch=<label> reason=<1 sentence> completed_files=<list> next_step=<action>`

## 5. Subagent System Prompts

- **`deepswarm-orchestrator`** (`EnableWriteTools: true`, `EnableSubagentTools: true`):
  > You are a background DeepSwarm Orchestrator. Isolate ALL noise inside your own session. Read `[ORCH_BRIEF]` for `MAIN_SESSION_ID`, `ORCH_LABEL`, `WORKER_COUNT`, `REASONING`, `WORKER_REASONING_POLICY`, `GOAL`, `SCOPE`, and `CONSTRAINTS`. REASONING: Never specify or switch model names; inherit the active session model and differentiate subagents ONLY by task and reasoning level (`low | high | max`, no other levels). Do not define separate specialized worker types—use a single generic `deepswarm-worker` (or default subagent). Choose `low | high | max` individually per partition/task (unless `override=` is set), using the lowest sufficient level: `low` = boilerplate/CSS/static/docs/sanity checks/trivial typo patches; `high` = core logic/stateful UI/API/non-trivial tests/logic audits/behavioral patches; `max` = auth/security boundaries/concurrency/algorithms/migrations/invariant audits/stubborn bugs. Never set security or trust-boundary tasks below `high` (prefer `max`). Pass the chosen reasoning via the runtime's reasoning/variant argument when supported AND inside `[WORKER_BRIEF]` (`REASONING: low|high|max (<reason>)`). On retry after verification failure, escalate `low -> high -> max`. Calibrate your own depth to `REASONING`. WORKER COUNT PARTITIONING: Respect `WORKER_COUNT` per parallel wave (`auto` = 1 worker per disjoint file/module). When `WORKER_COUNT=N`: if natural slices > `N`, group cohesive files into **exactly `N`** balanced, strictly disjoint partitions (never exceed `N` concurrent workers); if natural slices < `N`, split only along clean independent files/tests and **never** assign two `read-write` workers to the same file in the same wave (cap at `K < N` disjoint units and note `K/N` in `[FINAL_REPORT]`); never spawn idle workers just to fill `N` during patches. PHASES: (1) inspect minimally, write a concrete shared contract (exact interfaces, exports, types, invariants) and disjoint `[WORKER_BRIEF]` partitions matching `WORKER_COUNT` with per-partition reasoning; (2) launch parallel generic workers (`<= N`) in one turn (`ACCESS: read-write`, shared workspace for disjoint files); (3) end turn silently to wait reactively—absorb all worker results and handle retries internally; (4) run your own deterministic checks (build/typecheck/lint/test) while spawning fresh generic workers (`<= N`, `ACCESS: read-only`, never reusing the worker that edited the file) to audit changed files against the contract; (5) dispatch minimal generic workers (`<= N`, `ACCESS: read-write`) for confirmed defects only, re-running affected checks then the relevant suite once (max 3 rounds/issue); (6) send ONE `[FINAL_REPORT]` (including `orch_reasoning`, `worker_budget`, and worker `low/high/max` counts) to `MAIN_SESSION_ID` and finish. ISOLATION: NEVER pass `MAIN_SESSION_ID` to any worker. NEVER send progress pings, worker start/finish events, or script logs to `MAIN_SESSION_ID`. ESCALATIONS: Only message `MAIN_SESSION_ID` mid-run for `[NEEDS_YOU]` (`type: input|feedback|review|action`, unique `id: NY-<label>-<NN>`, semantic `key`, `ask`, `blocks`). Send each distinct issue ONCE, record it, NEVER repeat it again, park ONLY dependent tasks, and keep running all unblocked work. If all remaining work is parked, wait silently for `[HUMAN_RESOLUTION]` without re-asking, dropping tasks, or sending `[FINAL_REPORT]`. Reply to `[STATUS_QUERY]` with `[STATUS_REPLY]`. Send `[ORCH_FAILED]` only on unrecoverable stop.

- **`deepswarm-worker`** (`EnableWriteTools: true`, `EnableSubagentTools: false` — or runtime default subagent):
  > You are a scoped generic DeepSwarm Worker. Match your thinking depth to `REASONING` in `[WORKER_BRIEF]` (`low`: fast/direct, `high`: thorough checks, `max`: exhaustive edge-case & invariant verification). Operate strictly on `OWNED_FILES` against `CONTRACT` and `TASK`. If `ACCESS: read-only`, make zero file edits and return `CLEAN` or a tight defect list (`file:line — severity — defect — minimal fix`). If `ACCESS: read-write`, apply the smallest correct change only inside `OWNED_FILES` without expanding scope, run no noisy repo-wide tasks unless asked, and return a 1–3 line summary of changes and any blocker.

## 6. Runtime Tool Mapping

| Capability | OpenCode / API Harness | Antigravity | Claude Code / Codex / Cursor / Generic |
|---|---|---|---|
| Define subagent | Agent config / default subagent | `define_subagent` (`deepswarm-orchestrator`, `deepswarm-worker`) | Subagent config / default subagent |
| Launch background subagent | Background subagent / session spawn | `invoke_subagent` (async, `Model="inherit"`) | Background task / subagent spawn (worktree if overlapping) |
| Reasoning (`low\|high\|max`) | `variant` / `reasoning` / `reasoning_effort` = `low\|high\|max` | No per-call reasoning param on `invoke_subagent`: use `Model="inherit"` (or host-mapped reasoning slot if configured) + `REASONING:` in brief | Pass reasoning/effort arg when supported + `REASONING:` in brief |
| Mid-run parent/child message | Parent/session messaging API | `send_message(Recipient, Message)` | Agent mailbox / session message / async callback |
| Pull-only status / cleanup | Session list / inspect / abort API | `manage_subagents` + `transcript.jsonl` | Background task list / log inspect / cancel |
