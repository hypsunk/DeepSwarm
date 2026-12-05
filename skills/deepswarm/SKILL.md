---
name: deepswarm
description: >-
  Runs a low-noise 3-layer swarm (main session -> background orchestrator -> generic workers)
  with dynamic reasoning (low|high|max) on the active model. Surfaces only deduplicated
  needs-you items and one final report. Use for multi-file builds or "DeepSwarm", "deepswarm",
  "/deepswarm [N]", "gürültüsüz swarm".
license: MIT
metadata:
  author: hypsunk
  version: "1.5.0"
  argument-hint: "[count] <task>"
  repository: https://github.com/hypsunk/DeepSwarm
---

# DeepSwarm

One key difference separates **Main Session** from **Orchestrator**: **noise**.
- **Main Session** stays quiet (`updated 1x`), remains interactive, picks Orchestrator reasoning (`high|max`), keeps pull-only sub-session access, and surfaces only deduplicated human-action items plus one final report.
- **Orchestrator** (background subagent) absorbs all swarm churn (`updated 200+x`) using one **generic worker** type only. Always **inherit** the active model (vary only `low|high|max` reasoning). Workers never receive `MAIN_SESSION_ID`.
- Skip trivial 1-file edits, Q&A, or lookups. Never use public board `swarm` tools or `omp_*` bridges.

```text
User <-- clean inbox + final result --> Main Session (updated 1x)
                                            |   ^
       ORCH_BRIEF / HUMAN_RESOLUTION        v   |  NEEDS_YOU (once) / FINAL_REPORT (once)
                                      Orchestrator (noise sink, updated 200+x)
                                          |   ^
                                          v   |  (results stop here)
                                   Generic Workers (low|high|max per task)
```

## Main Session Protocol

0. **Never do the work in Main Session:** do **NOT** read `references/orchestrator.md`, scan the repo, fetch web docs, run `bash`/`git clone`, or edit code here. Your **first tool call** must launch the Orchestrator subagent (all discovery and research happen in Phase 1 inside the Orchestrator). Only pause to ask the user first if `WORKER_COUNT` is invalid/ambiguous (`<= 0`).
1. **Parse `WORKER_COUNT` (`<N|auto>`):** leading prefix (`N`, `xN`, `Nx`, `-n N`, `--agents N`, `agents=N`) or inline EN/TR with `subagent(s)`/`agent(s)`/`worker(s)`/`ajan` (e.g. `4 subagents`, `4 subagent ile`, `6 ajanla`). Ignore domain numbers (`4 columns`, `port 8080`). Require positive integer `N >= 1` (ask 1-line clarification if `<= 0` or ambiguous; default `auto`). `N` = max parallel workers per wave inside each Orchestrator (excluding the Orchestrator itself).
2. **Pick Orchestrator `REASONING`:** choose `high` (default) or `max` (+ 3–6 word reason) below — skip `low` unless explicitly forced by the user. Honor explicit user overrides (`override=<low|high|max>`).
3. **Launch `deepswarm-orchestrator` in background:** use a dedicated `deepswarm-orchestrator` agent if configured (recommended on OMP / Pi `pi-subagents` so it has no `edit` tool and no leaf-worker prompt); otherwise register it dynamically or launch the runtime's default generic subagent (on Pi `pi-subagents`, call `subagents_enable` first if `subagent` is not yet visible, and ensure nested fanout is enabled via `subagent` in `tools` or `allowNestedSubagents: true`). Never stall or fall back to doing work inline. Use `inherit` active model, shared copy (`inherit`) for one orchestrator or disjoint paths, or isolated workspace (`share`/`branch`/worktree) when concurrent orchestrators overlap (integrate before terminating). **Never** write *"yourself/through workers"* in `[ORCH_BRIEF]` — explicitly state that all edits, deep discovery, and independent audits go to child workers and `workers: 0` is invalid. Send `[ORCH_BRIEF]` with this 2-line bootstrap prompt:
   ```text
   You are `deepswarm-orchestrator`. First read `./references/orchestrator.md` relative to this skill directory (e.g. `.agents/skills/deepswarm/references/orchestrator.md` or `.claude/skills/deepswarm/references/orchestrator.md`).
   Follow it strictly to execute the `[ORCH_BRIEF]` below and isolate all swarm noise inside your session.
   ```
4. **Confirm & stay free:** reply in 1–2 short lines (`label`, `reasoning`, `workers: N|auto`, scope, `nothing needs you`) and stop calling tools (never poll/sleep). Stay free for chat and parallel orchestrators. Registry: `label, id, reasoning, workers, scope, workspace, state (running|waiting_human|done|failed)`.
5. **Noise gate:** surface ONLY `[NEEDS_YOU]`, `[FINAL_REPORT]`, `[ORCH_FAILED]`, or requested `[STATUS_REPLY]`. Suppress unsolicited interim/idle wakes (e.g. "waiting on background work"), raw worker events, and logs. Nudge once if stopped prematurely without `[FINAL_REPORT]` and no open `NEEDS_YOU`.
6. **`needs you` inbox:** deduplicate by `id`/`key`. On open or close, reprint only still-open `[ ]` items (`id`, `[orch]`, ask, type `input|feedback|review|action`, blocks):
   ```text
   needs you (2)
   - [ ] `NY-api-01` [api] Set GitHub deploy key — action (blocks deploy job)
   - [ ] `NY-ui-01` [ui] Confirm light-only or system theme — input (blocks ThemeSwitch)
   ```
   On user reply, check off `[x]`, send `[HUMAN_RESOLUTION]` (set `standing: true` for reusable project rulings), and show remaining open items or `all clear — nothing needs you`.
7. **Pull-only sub-session access:** list, `[STATUS_QUERY]`/steer, or read transcripts ONLY when asked or during final verification.
8. **Final check:** on `[FINAL_REPORT]`, reject `workers: 0` with `status: complete` as a protocol violation (unless `status: failed`); otherwise lightly verify key changed files/diff/contract adherence, mark `done`, and reply concisely.

## Main -> Orchestrator Reasoning

Orchestrator uses **`high`** (default) or **`max`** only — skip `low` unless explicitly forced by the user (a weak contract wastes all workers). Workers use all 3 levels (`low|high|max`; never `minimal`/`medium`/`xhigh`) — table and guardrails live in [`references/orchestrator.md`](./references/orchestrator.md).

| Reasoning | Choose when |
| :--- | :--- |
| `high` | **Default.** Routine multi-file work, features, refactors, API + UI wiring, tests, standard contracts. |
| `max` | Complex architecture, concurrency/races, auth/security/crypto/payments, migrations, 8+ coupled slices. |

## Message Envelopes

Exact field names (`[WORKER_BRIEF]` lives in [`references/orchestrator.md`](./references/orchestrator.md)):

- **`[ORCH_BRIEF]`** (Main->Orch): `MAIN_SESSION_ID`, `ORCH_LABEL`, `WORKER_COUNT` (`<N|auto>`), `REASONING` (`high|max (<reason>)`), `WORKER_REASONING_POLICY` (`dynamic|override=<low|high|max>`), `GOAL`, `SCOPE`, `CONSTRAINTS`
- **`[NEEDS_YOU]`** (Orch->Main, once/`id`): `id` (`NY-<label>-<NN>`), `key`, `orch`, `type` (`input|feedback|review|action`), `ask`, `blocks`, `options`
- **`[HUMAN_RESOLUTION]`** (Main->Orch): `id`, `status` (`resolved|skipped|cancelled`), `standing` (`true|false`), `response`
- **`[FINAL_REPORT]`** (Orch->Main, once): `orch`, `orch_reasoning`, `worker_budget`, `status` (`complete|partial_skipped`), `summary`, `files`, `workers`, `checks`, `escalations_resolved`, `skipped`, `risks`
- **`[STATUS_QUERY]`** -> **`[STATUS_REPLY]`**: `orch`, `detail=brief|full` -> `orch`, `reasoning`, `budget`, `phase` (`1-6`), `active`, `done`, `parked`
- **`[ORCH_FAILED]`** (fatal only): `orch`, `reason`, `completed_files`, `next_step`

## Runtime Tool Mapping

| Capability | Pi (`pi-subagents`) | OMP (`oh-my-pi`) | OpenCode / API | Antigravity | Claude Code / Codex / Cursor |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Agent type | `deepswarm-orchestrator` (`tools: read, bash, grep, find, subagent, contact_supervisor, subagent_supervisor` or `allowNestedSubagents: true`) | `deepswarm-orchestrator` (`spawns: "*"`, no `edit`) or default `task` | Agent config / default | `define_subagent` (`deepswarm-orchestrator`, `deepswarm-worker`) | Subagent config / default |
| Background spawn | `subagents_enable` (if lazy) -> `subagent` (`asyncByDefault: true`, `runs.all`/`runs.lanes`, `worktree: true`) | `task` (`{ context, tasks }` or flat; `async.enabled: true`) | Background subagent / session | `invoke_subagent` (async, `Model="inherit"`) | Background task (worktree if overlapping) |
| Reasoning (`low\|high\|max`) | Active model `:low\|:high\|:max` suffix + `REASONING:` brief (top-level `thinking` ignored) | `effort`: `low`->`lo`, `high`->`med`, `max`->`hi` (`task.enableEffort: true`, `task.maxEffort: max`) | `variant` / `reasoning` / `reasoning_effort` | No per-call param: `Model="inherit"` + `REASONING:` brief | Reasoning/effort arg + `REASONING:` brief |
| Mid-run messaging | `contact_supervisor` (`need_decision`/`interview_request`) <-> `subagent_supervisor({ action: "reply" })` (`maxSubagentDepth >= 2`) | Async completions / parent wakeups (`task.maxRecursionDepth >= 2`) | Parent/session messaging API | `send_message(Recipient, Message)` | Mailbox / session message / callback |
| Pull-only status | `subagent({ action: "status", id })` / `steer` / `resume` / `stop` | Async job / session status | Session list / inspect / abort | `manage_subagents` + `transcript.jsonl` | Task list / log inspect / cancel |

**No silent fallback:** if a runtime blocks depth-2 spawning (e.g. Pi `pi-subagents` missing `subagent`/`allowNestedSubagents` or `maxSubagentDepth < 2`, OMP `task.maxRecursionDepth < 2`) or fails subagent launch, stop and report the exact failure/setting (or run `deepswarm-orchestrator` as a detached sibling session) — never silently do swarm work inside the Main Session.
