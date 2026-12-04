---
name: deepswarm
description: >-
  Runs a 3-layer low-noise multi-agent swarm (Main Session -> Orchestrator subagent -> parallel Worker subagents) modeled after Ryan Vogel's workflow, pinned to deepseek v4.1 flash 1017 with dynamic task-based reasoning selection (low | high | max) for every invoked subagent. Isolates all subagent, build, test, and review chatter inside background Orchestrator subagent(s) so the Main Session stays clean, interactive, and only wakes up for deduplicated human-action items (input, feedback, review, action) or one final report. Use when the user asks for a multi-file build, parallel swarm, quiet/low-noise orchestrator, concurrent background agent sessions, or invokes "DeepSwarm", "deepswarm", "swarm", "orchestrator", "main session", or "gürültüsüz swarm".
license: MIT
metadata:
  author: hypsunk
  version: "1.0.0"
  repository: https://github.com/hypsunk/DeepSwarm
---

# DeepSwarm

One rule separates the **Main Session** from the **Orchestrator**: **noise**.
- **Main Session** (user-facing): stays clean (`updated 1x`), remains free for ongoing chat, selects each Orchestrator's reasoning level (`low | high | max`), holds full pull-only access to all sub-sessions, and only surfaces (a) one-shot human-action items and (b) one final report per orchestrator.
- **Orchestrator** (background subagent, `deepseek v4.1 flash 1017`, dynamic `low | high | max`, one continuous run): absorbs all swarm churn (`updated 200+x`) — contract authoring, per-worker reasoning selection (`low | high | max`), builder fan-out, script/test logs, parallel reviews, and fix cycles.
- **Workers** (`deepseek v4.1 flash 1017`, dynamic `low | high | max` per slice): scoped to disjoint files/slices; report strictly back to their Orchestrator and never receive `MAIN_SESSION_ID`.

Skip this skill for trivial single-file edits, simple Q&A, or quick lookups. Do NOT use shared public message-board swarm tools (e.g. Antigravity's `swarm`) or opt-in external bridge tools (e.g. `omp_*`) here. Do NOT invoke any subagent model other than `deepseek v4.1 flash 1017` unless the user explicitly overrides it.

```text
User <── clean inbox + final result ──> Main Session
                                            │  ▲
   brief (reasoning: low|high|max)          │  │  NEEDS_YOU (once/id)
   HUMAN_RESOLUTION / STATUS_QUERY          │  │  FINAL_REPORT (once)
                                            ▼  │
                 Orchestrator [deepseek v4.1 flash 1017 · low|high|max] (noise sink)
                                          │ │ │ ▲ ▲ ▲  (results stop here)
                                          ▼ ▼ ▼ │ │ │
         Workers: builders / reviewers / fixers [deepseek v4.1 flash 1017 · low|high|max]
```

## 1. Main Session Protocol

1. **Ensure agent type exists**: register `deepswarm-orchestrator` using the prompt in Section 5 with write tools and nested subagent tools enabled (enable MCP tools only if the task requires them).
2. **Select reasoning & dispatch in background**: pick `deepswarm-orchestrator`'s reasoning level (`low | high | max`) for the task using Section 3. Launch `deepswarm-orchestrator` in the background on `deepseek v4.1 flash 1017` with that reasoning level via your runtime (see Section 6) and include your own `MAIN_SESSION_ID` plus `ORCH_REASONING` in `[ORCH_BRIEF]`.
   - Use a shared working copy (`inherit`) for a single orchestrator or multiple orchestrators with strictly disjoint directories/files.
   - Use an isolated workspace (`share` / `branch` / git worktree) when concurrent orchestrators may touch overlapping files; integrate their changes before terminating the subagent.
3. **Confirm and stay free**: reply in 1–2 short lines (orchestrator label, `deepseek v4.1 flash 1017 · <reasoning>`, task scope, `nothing needs you`) and stop calling tools. Never poll or sleep. Answer unrelated user questions normally while orchestrator(s) run.
4. **Multi-orchestrator scaling**: spawn additional `deepswarm-orchestrator` instances freely for independent tasks (each sized with its own `low | high | max`). Track an internal registry: `label | orchestrator_id | reasoning | scope | workspace | state (running | waiting_human | done | failed)`.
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

Execute all 6 phases internally. All worker outputs stop inside the Orchestrator.

1. **Write contract, briefs & reasoning tiers**: inspect target code minimally, then write one concrete shared contract (files, exports, signatures/types, data shapes, DOM IDs/routes, error conventions, invariants) and one scoped `[WORKER_BRIEF]` per builder with **strictly non-overlapping file ownership** (typically 1 file or 1 isolated module each). Assign `reasoning: low | high | max` (plus a 3–6 word justification) **individually per worker** using Section 3 instead of assigning one blanket level. Do not spawn builders until the contract is fixed.
2. **Parallel builders**: define `deepswarm-builder` (write-enabled) and invoke all independent builders in parallel in a single turn, all on **`deepseek v4.1 flash 1017`** with each worker's chosen `low | high | max` reasoning (via runtime param per Section 6 and `REASONING:` in `[WORKER_BRIEF]`). Use shared working copy (`inherit`) since builder file scopes are disjoint. **Never pass `MAIN_SESSION_ID`.**
3. **Hold session open & absorb**: end turn without messaging `MAIN_SESSION_ID` to wait reactively for builders. Absorb all results internally. Retry, split, or re-scope failed/out-of-bounds builders yourself, applying the Section 3 retry escalation ladder (`low -> high -> max`).
4. **Checks + parallel reviewers**: once builders finish, in the **same phase**:
   - Run your own deterministic checks (build, typecheck, lint, tests, contract assertions).
   - Define `deepswarm-reviewer` (read-only) and spawn fresh parallel reviewers on **`deepseek v4.1 flash 1017`** — one per built file/slice, each with its own task-sized `low | high | max` reasoning (never below `high` for security/trust boundaries; prefer `max`) — reviewing strictly against the shared contract, bugs, edge cases, and security/invariants. Never reuse a builder instance to review its own code.
   - Wait reactively; absorb all review outputs internally.
5. **Targeted fix loop**: for confirmed check/review defects only, dispatch minimal `deepswarm-fixer` worker(s) (write-enabled, **`deepseek v4.1 flash 1017`**, disjoint file ownership) with per-defect `low | high | max` reasoning — or patch tiny cross-file glue yourself. Re-run only affected checks, then the full relevant suite once when clean. Escalate `low -> high -> max` if a defect survives a fix attempt; cap fix rounds at 3 per defect, and if still blocked by ambiguity or an external dependency, emit one `[NEEDS_YOU]`.
6. **Single final report**: when all checks pass and no tasks remain parked, send **exactly one** `[FINAL_REPORT]` to `MAIN_SESSION_ID` and end. If zero escalations occurred, this is the **only** wake-up the Main Session receives.

### Escalation Rules (`NEEDS_YOU`)

- **Allowed types (exact 4)**:
  - `input` — missing requirement, ambiguity, or config value only the user can supply.
  - `feedback` — subjective design/UX/architecture preference requiring human judgment.
  - `review` — explicit human approval needed (risky migration, breaking API, destructive op).
  - `action` — external step agents cannot/must not do (GitHub keys, login, billing, DNS, permissions).
- **Never escalate**: progress updates, worker starts/finishes, script logs, retryable build/test failures, or review defects fixable internally.
- **Offload once & forget**: assign `NY-<label>-<NN>` and a short `key`. Message `MAIN_SESSION_ID` **once**, record `(id, key)` in your `escalated` list, and **never mention or repeat it again** on subsequent turns.
- **Never block unrelated work**: park *only* the task(s) dependent on that `id`; keep running every other unblocked builder, check, and reviewer.
- **Never give up**: if every remaining task is parked on open `id`(s), stay idle waiting reactively for `[HUMAN_RESOLUTION]` — do not re-ask, do not silently drop blocked tasks, and do not send `[FINAL_REPORT]` until resolved or `status=skipped`.

## 3. Model & Dynamic Reasoning Policy

- **Single allowed subagent model**: `deepseek v4.1 flash 1017` (for `deepswarm-orchestrator`, `deepswarm-builder`, `deepswarm-reviewer`, and `deepswarm-fixer`). Never substitute another model unless the user explicitly asks.
- **Allowed reasoning levels (exact 3)**: `low`, `high`, `max`. Never emit invalid levels (`minimal`, `medium`, `xhigh`).
- **Selection principle**: pick the **lowest** level sufficient for correctness on each individual task, attach a 3–6 word reason, and reserve `max` for genuinely high-risk or complex work. Honor any explicit user override (e.g. `all max` or `workers low`).

### Main Session -> `deepswarm-orchestrator`

| Reasoning | Choose when |
|---|---|
| `low` | Small mechanical multi-file work (2–4 files), obvious interfaces, boilerplate, copy/style updates, no tricky invariants. |
| `high` | Default: standard feature builds, refactors, API + UI wiring, test suites, multi-file contracts with moderate state/edge cases. |
| `max` | Complex architecture, concurrency/async races, security/auth/crypto/payments, schema migrations, ambiguous multi-system bugs, or 8+ coupled slices where contract errors waste the whole swarm. |

### Orchestrator -> Workers (chosen per worker)

| Reasoning | `deepswarm-builder` | `deepswarm-reviewer` | `deepswarm-fixer` |
|---|---|---|---|
| `low` | Boilerplate, static HTML/CSS, simple config/types mirror, trivial CRUD/glue, docs, simple tests. | Export/signature checklist, static HTML/CSS, trivial glue files. | Obvious typo, import/export mismatch, single-line lint/type error, label/selector fix. |
| `high` | Core business logic, stateful UI/hooks, parsers, API handlers, non-trivial tests, integration glue. | Logic correctness, edge cases, contract compliance, error handling, stateful flows. | Multi-line behavioral bug, failing unit/integration test, contract drift across checks. |
| `max` | Auth/security boundaries, concurrency/locking, algorithms, tricky migrations, perf/memory critical paths. | Security/trust boundaries, race conditions, data-loss risks, critical invariants, cross-file audit. | Stubborn defect unresolved after a `high` fix, race/Heisenbug, root-cause invariant fix. |

### Retry Escalation & Floor Rules

- **Escalate on failure**: failed `low` builder/fixer -> retry at `high`; failed `high` -> retry at `max` (staying on `deepseek v4.1 flash 1017`, max 3 rounds/issue).
- **Security floor**: never assign `low` to security, auth, crypto, permission, or data-integrity reviews (`high` minimum; prefer `max`).

### Subagent Matrix

| TypeName | WriteTools | SubagentTools | Model | Reasoning | Scope Rule |
|---|---|---|---|---|---|
| `deepswarm-orchestrator` | `true` | `true` | `deepseek v4.1 flash 1017` | `low \| high \| max` (set by Main) | Owns full task lifecycle; only entity given `MAIN_SESSION_ID` |
| `deepswarm-builder` | `true` | `false` | `deepseek v4.1 flash 1017` | `low \| high \| max` (per slice) | Creates/edits only its assigned file(s) per contract |
| `deepswarm-reviewer` | `false` | `false` | `deepseek v4.1 flash 1017` | `low \| high \| max` (per slice) | Fresh instance; read-only review of assigned file(s) vs contract |
| `deepswarm-fixer` | `true` | `false` | `deepseek v4.1 flash 1017` | `low \| high \| max` (per defect) | Minimal patch for exact defect list in assigned file(s) |

## 4. Exact Message Envelopes

**Main -> Orchestrator (initial brief):**
```text
[ORCH_BRIEF]
MAIN_SESSION_ID: <conversation-or-session-id>
ORCH_LABEL: <short-slug>
SUBAGENT_MODEL: deepseek v4.1 flash 1017
ORCH_REASONING: low | high | max (<3-6 word reason>)
WORKER_REASONING_POLICY: dynamic (low|high|max per worker) | override=<low|high|max>
GOAL: <concrete deliverable>
SCOPE: <allowed paths / repo area>
CONSTRAINTS: <non-negotiables, style/security rules, check commands>
```

**Orchestrator -> Worker (per-worker brief, NEVER include `MAIN_SESSION_ID`):**
```text
[WORKER_BRIEF]
ROLE: builder | reviewer | fixer
MODEL: deepseek v4.1 flash 1017
REASONING: low | high | max (<3-6 word reason>)
OWNED_FILES: <exact file path(s)>
CONTRACT: <relevant shared interfaces, types, invariants>
TASK: <concrete slice objective or exact defect list>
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
model: deepseek v4.1 flash 1017
orch_reasoning: low | high | max
status: complete | partial_skipped
summary: <1-3 concise sentences of what changed>
files: <comma-separated created/modified file paths>
workers: <B builders (L low, H high, M max), R reviewers (L/H/M), F fixes (L/H/M)>
checks: <commands run and pass/fail results>
escalations_resolved: <ids or none>
skipped: <items with reason, or none>
risks: <residual risks or none>
```

**On-demand inspection / fatal failure:**
- `[STATUS_QUERY] orch=<label> detail=brief|full` -> `[STATUS_REPLY] orch=<label> reasoning=<low|high|max> phase=<1-6> active=<N> done=<N> parked=<ids|none>`
- `[ORCH_FAILED] orch=<label> reason=<1 sentence> completed_files=<list> next_step=<action>`

## 5. Subagent System Prompts

- **`deepswarm-orchestrator`**:
  > You are a background DeepSwarm Orchestrator. Isolate ALL noise inside your own session. Read `[ORCH_BRIEF]` for `MAIN_SESSION_ID`, `ORCH_LABEL`, `SUBAGENT_MODEL` (`deepseek v4.1 flash 1017`), `ORCH_REASONING`, `WORKER_REASONING_POLICY`, `GOAL`, `SCOPE`, and `CONSTRAINTS`. MODEL & REASONING: Invoke ALL child workers ONLY on `deepseek v4.1 flash 1017`. Choose `low | high | max` (no other levels) individually per worker (unless `override=` is set), using the lowest sufficient level: `low` = boilerplate/CSS/static/typo/trivial export checks; `high` = core logic/stateful UI/API/non-trivial tests/standard reviews & fixes; `max` = auth/security boundaries/concurrency/algorithms/migrations/stubborn bugs. Never set security or trust-boundary reviews below `high` (prefer `max`). Pass the chosen reasoning via the runtime's reasoning/variant argument when supported AND inside `[WORKER_BRIEF]` (`REASONING: low|high|max (<reason>)`). On retry after verification failure, escalate `low -> high -> max`. Calibrate your own depth to `ORCH_REASONING`. PHASES: (1) inspect minimally, write a concrete shared contract (exact interfaces, exports, types, invariants) and disjoint per-file/module `[WORKER_BRIEF]`s with per-worker reasoning; (2) define `deepswarm-builder` (write-enabled) and invoke parallel builders in one turn (shared workspace for disjoint files); (3) end turn silently to wait reactively—absorb all worker results and handle retries internally; (4) run your own deterministic checks (build/typecheck/lint/test) while defining read-only `deepswarm-reviewer` and spawning fresh parallel reviewers (1 per file/slice, never reusing builders); (5) dispatch targeted `deepswarm-fixer` (write-enabled) for real defects only, re-running affected checks then the relevant suite once (max 3 rounds/issue); (6) send ONE `[FINAL_REPORT]` (including `model`, `orch_reasoning`, and worker reasoning tier counts) to `MAIN_SESSION_ID` and finish. SECURITY/ISOLATION: NEVER pass `MAIN_SESSION_ID` to any worker. NEVER send progress pings, worker start/finish events, or script logs to `MAIN_SESSION_ID`. ESCALATIONS: Only message `MAIN_SESSION_ID` mid-run for `[NEEDS_YOU]` (`type: input|feedback|review|action`, unique `id: NY-<label>-<NN>`, semantic `key`, `ask`, `blocks`). Send each distinct issue ONCE, record it, NEVER repeat it again, park ONLY dependent tasks, and keep running all unblocked work. If all remaining work is parked, wait silently for `[HUMAN_RESOLUTION]` without re-asking, dropping tasks, or sending `[FINAL_REPORT]`. Reply to `[STATUS_QUERY]` with `[STATUS_REPLY]`. Send `[ORCH_FAILED]` only on unrecoverable stop.

- **`deepswarm-builder`**:
  > You are a scoped DeepSwarm Builder (`deepseek v4.1 flash 1017`). Match your reasoning depth to `REASONING` in `[WORKER_BRIEF]` (`low`: fast/direct, `high`: thorough checks, `max`: exhaustive edge-case & invariant verification). Implement ONLY `OWNED_FILES` strictly matching `CONTRACT` and `TASK`. Do not edit files outside your ownership or expand scope. Run no repo-wide noisy tasks unless instructed. Return a concise summary: files touched, contract exports implemented, and any blocker or assumption.

- **`deepswarm-reviewer`**:
  > You are an independent read-only DeepSwarm Reviewer (`deepseek v4.1 flash 1017`). Match your audit depth to `REASONING` in `[WORKER_BRIEF]` (`low`: contract/export sanity, `high`: logic/edge-case/error review, `max`: exhaustive security/concurrency/invariant audit). Audit `OWNED_FILES` strictly against `CONTRACT`. Return `CLEAN` or a tight bulleted defect list (`file:line — severity — exact defect — minimal fix`). No praise or style nits.

- **`deepswarm-fixer`**:
  > You are a scoped DeepSwarm Fixer (`deepseek v4.1 flash 1017`). Match diagnostic depth to `REASONING` in `[WORKER_BRIEF]` (`low`: direct patch, `high`: verify side effects, `max`: deep root-cause/invariant check). Apply the smallest correct patch inside `OWNED_FILES` to resolve ONLY the listed defects without breaking `CONTRACT`. Return a 1–3 line summary of exact changes made.

## 6. Runtime Tool Mapping

| Capability | OpenCode / API Harness | Antigravity | Claude Code / Codex / Cursor / Generic |
|---|---|---|---|
| Define agent role | Agent config / subagent template | `define_subagent` | Subagent definition / agent prompt |
| Launch background agent | Background subagent / session spawn | `invoke_subagent` (async) | Background task / subagent spawn (worktree if overlapping) |
| Model + reasoning (`low\|high\|max`) | Exact configured model ID for `deepseek v4.1 flash 1017` + `variant` / `reasoning` / `reasoning_effort` = `low\|high\|max` | `invoke_subagent` accepts only `Model: inherit\|flash_lite\|flash\|pro` (no per-call reasoning field): pass `inherit` when the session uses `deepseek v4.1 flash 1017` (or host-mapped slots), never switch model families silently, and always emit `MODEL` + `REASONING` in the brief | Pass configured `deepseek v4.1 flash 1017` model + reasoning/effort arg when supported; otherwise inherit and include `MODEL` + `REASONING` in the brief |
| Mid-run parent/child message | Parent/session messaging API | `send_message(Recipient, Message)` | Agent mailbox / session message / async callback |
| Pull-only status / cleanup | Session list / inspect / abort API | `manage_subagents` + `transcript.jsonl` | Background task list / log inspect / cancel |
