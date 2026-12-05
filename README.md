<div align="center">
<a href="https://github.com/hypsunk/DeepSwarm">
  <img src="./assets/banner.jpg" alt="DeepSwarm — Low-noise 3-layer multi-agent orchestrator" width="100%" />
</a>

**A 3-layer, low-noise multi-agent orchestrator skill for AI coding agents.**<br />
Model-agnostic, role-free generic workers: isolates all swarm chatter inside background orchestrators and dynamically sizes **reasoning (`low` · `high` · `max`)** per task.

<p>
  <a href="https://github.com/hypsunk/DeepSwarm/releases/latest"><img src="https://img.shields.io/github/v/release/hypsunk/DeepSwarm?style=flat-square&color=5CE1B8&labelColor=111318" alt="Latest Release" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-F5B942?style=flat-square&labelColor=111318" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/reasoning-low%20%7C%20high%20%7C%20max-FF6B4A?style=flat-square&labelColor=111318" alt="Reasoning: low | high | max" />
  <a href="https://github.com/vercel-labs/skills"><img src="https://img.shields.io/badge/installer-npx%20skills%20add-5CE1B8?style=flat-square&labelColor=111318" alt="Vercel skills CLI" /></a>
</p>

<p>
  <a href="#install">Install</a> · <a href="#why-deepswarm">Why</a> · <a href="#architecture">Architecture</a> · <a href="#subagent-count">Count</a> · <a href="#needs-you-inbox">Inbox</a> · <a href="#dynamic-reasoning">Reasoning</a> · <a href="#agent-compatibility">Compatibility</a> · <a href="#usage-examples">Examples</a>
</p>
</div>

## Install

```bash
npx skills add hypsunk/DeepSwarm
```

<details>
<summary>More install options (specific agent, global, non-interactive)</summary>

```bash
npx skills add hypsunk/DeepSwarm -a opencode      # or antigravity, claude-code, codex, cursor
npx skills add hypsunk/DeepSwarm -g               # global across projects
npx skills add hypsunk/DeepSwarm --skill deepswarm -y
```

</details>

## Why DeepSwarm?

> *"A lot of people don't understand the difference between the main session and the orchestrator. One simple key difference: **noise**."* — [@ryanvogel](https://x.com/ryanvogel/status/2128847936935313413)

| | Direct Orchestrator | With **DeepSwarm** |
| :--- | :--- | :--- |
| **Chat signal** | `200+×` worker & test logs | `1×` clean final report (plus true blockers only) |
| **While running** | Session drowned in churn | Main Session stays quiet & free for chat |
| **Human actions** | Repeated, buried, or dropped | Sent **once**, tracked in `needs you (N)` |
| **Unblocked work** | Stalls between waves | Continues in parallel without nagging |
| **Worker setup** | Rigid role/model sprawl | Active-model generic workers (`low` / `high` / `max`) |

## Architecture

DeepSwarm splits Main Session and Orchestrator via progressive disclosure: the Main Session loads only [`SKILL.md`](./skills/deepswarm/SKILL.md) and **never does discovery, `bash`, or coding inline** — its first tool call launches `deepswarm-orchestrator`, which reads [`references/orchestrator.md`](./skills/deepswarm/references/orchestrator.md) on spawn. Workers inherit the active model, share one generic type, and never receive `MAIN_SESSION_ID`.

```mermaid
flowchart TD
    U(["You"]) <-->|"Clean inbox + final result"| M["Main Session · updated 1x"]
    M -->|"ORCH_BRIEF (high / max)"| O["Orchestrator · updated 200+x"]
    O -.->|"NEEDS_YOU (once/id) · FINAL_REPORT (once)"| M
    M -.->|"HUMAN_RESOLUTION · pull-only STATUS_QUERY"| O
    O --> W1["Worker · low"]
    O --> W2["Worker · high"]
    O --> W3["Worker · max"]
    W1 -->|"Results stop here"| O
    W2 -->|"Results stop here"| O
    W3 -->|"Results stop here"| O
```

**Six-phase single run** ([workflow inspiration](https://x.com/ryanvogel/status/2128290510133444669)):
1. **Pre-flight, contract & seam partition** — Orchestrator verifies subagent-spawn capability before starting (no silent inline fallback), caps solo discovery at `<= 5` reads (fanning heavy discovery to `read-only` workers), classifies **single-seam** vs **multi-seam**, writes one shared contract, and partitions disjoint files by `WORKER_COUNT`.
2. **Parallel implementation** — Launches generic `read-write` workers in one turn (`workers >= 1` always; Orchestrator **never** edits repo files directly).
3. **Hold & absorb** — Waits reactively without pinging Main; absorbs outputs and retries internally (`low → high → max`).
4. **Checks + independent audit & triage** — Runs build/typecheck/lint/tests **while** spawning fresh `read-only` workers to audit changed files (never reusing the worker that edited it), then classifies findings as **Blocker**, **Non-blocker**, **Stale/Speculative**, or **Policy** (`NEEDS_YOU`).
5. **Targeted patch** — Minimal `read-write` workers for confirmed **Blockers** only (zero idle workers, max 3 rounds/issue).
6. **Single final report** — Main Session receives one `[FINAL_REPORT]` (rejecting `workers: 0`), lightly sanity-checks files/diff against the contract, and answers concisely. *(Full pull-only access to sub-sessions stays available on request.)*

## Subagent Count

Set `WORKER_COUNT` via leading prefix (`N`, `xN`, `Nx`, `-n N`, `--agents N`, `agents=N`) or inline count paired with `subagent(s)` / `agent(s)` / `worker(s)` / `ajan`. Omit for `auto` (1 per disjoint file/module). Domain numbers (*"4 columns"*, *"port 8080"*) are ignored.

```text
/deepswarm 4 Build API routes, validation, storage, and tests
/deepswarm Split this dashboard redesign across 3 subagents
/deepswarm Bu projeyi 5 subagent ile refactor et
```

- **`N == slices`**: 1 disjoint file/module per worker. **`N == 1`**: single sequential worker.
- **`N < slices`**: cohesive files bundled into **exactly `N`** balanced, disjoint partitions.
- **`N > slices`**: natural file/test splits only; never two `read-write` workers on the same file in one wave (caps at `K < N` and reports `K/N`). Audit waves stay `<= N`; patch passes spawn zero idle workers.

## `needs you` Inbox

True human blockers are emitted **once** with a deterministic ID and dedupe key, then parked without interrupting unblocked tasks. Allowed types: **`input`** (missing requirement/config), **`feedback`** (subjective UX/architecture call), **`review`** (risky/destructive sign-off), **`action`** (external step: keys, login, billing, DNS).

```text
needs you (2)
- [ ] `NY-api-01` [api] Set GitHub deploy key in repo settings — action (blocks deploy job)
- [ ] `NY-ui-01` [ui] Confirm light-only or system theme toggle — input (blocks ThemeSwitch)
```

Reply in plain language — Main relays `[HUMAN_RESOLUTION]` (marking reusable project rulings `standing: true` so sibling variants aren't re-asked), checks off `[x]`, and returns to `all clear — nothing needs you`.

## Dynamic Reasoning

Every subagent inherits the active session model and varies **only** reasoning level. The Orchestrator floors at **`high`** (default) or **`max`** so bad contracts never waste downstream workers; generic workers use all three levels (`low | high | max`):

| Level | Main → Orchestrator | Orchestrator → Generic Worker (per task) |
| :--- | :--- | :--- |
| 🟢 **`low`** | *Skipped (user override only)* | Static HTML/CSS, docs, simple config/types, sanity checks, 1-line patches |
| 🟡 **`high`** | **Default.** Routine multi-file work, features, refactors, API + UI, tests | Core logic, stateful UI, parsers, API handlers, tests, logic audits, behavioral fixes |
| 🔴 **`max`** | Complex architecture, concurrency, auth/security, migrations, 8+ coupled slices | Security boundaries, locking, algorithms, migrations, race audits, stubborn bugs |

**Guardrails:** retry escalation (`low → high → max`, max 3 rounds/issue) · security floor (`high` min; prefer `max`) · explicit user overrides (`override=low|high|max`) always apply.

<details>
<summary>Message protocol envelopes</summary>

- **`[ORCH_BRIEF]`** (`Main → Orch`): `MAIN_SESSION_ID`, `ORCH_LABEL`, `WORKER_COUNT`, `REASONING`, `WORKER_REASONING_POLICY`, `GOAL`, `SCOPE`, `CONSTRAINTS`
- **`[WORKER_BRIEF]`** (`Orch → Worker`, never includes `MAIN_SESSION_ID`): `REASONING`, `ACCESS` (`read-write | read-only`), `OWNED_FILES`, `CONTRACT`, `TASK`
- **`[NEEDS_YOU]`** (`Orch → Main`, once per `id`/`key`): `id`, `key`, `orch`, `type`, `ask`, `blocks`, `options`
- **`[HUMAN_RESOLUTION]`** (`Main → Orch`): `id`, `status` (`resolved | skipped | cancelled`), `standing` (`true | false`), `response`
- **`[FINAL_REPORT]`** (`Orch → Main`, once): `orch`, `orch_reasoning`, `worker_budget`, `status`, `summary`, `files`, `workers`, `checks`, `escalations_resolved`, `skipped`, `risks`
- **Pull-only / Failure**: `[STATUS_QUERY]` → `[STATUS_REPLY]` and `[ORCH_FAILED]`

</details>

## Agent Compatibility

| Agent / Runtime | Subagent Spawn | Reasoning (`low \| high \| max`) | Mid-Run Messaging |
| :--- | :--- | :--- | :--- |
| **Pi ([`pi-subagents`](https://pi.dev/packages/pi-subagents))** | `subagents_enable` (if lazy) → `subagent` (`asyncByDefault: true`, `runs.all`/`runs.lanes`, `worktree: true`) | Active model `:low \| :high \| :max` suffix + `REASONING:` brief | Native `contact_supervisor` ↔ `subagent_supervisor` (`maxSubagentDepth >= 2`) |
| **OMP (`oh-my-pi`)** | `task` tool with `deepswarm-orchestrator` or default agent (`async.enabled: true`) | `effort`: `lo` / `med` / `hi` (`task.enableEffort: true`, `task.maxEffort: max`) | Async completions (`task.maxRecursionDepth: 2`) |
| **OpenCode / API harnesses** | Agent config / default subagent | `variant` / `reasoning` / `reasoning_effort` | Parent/session messaging API |
| **Antigravity** | `define_subagent` + async `invoke_subagent` (`Model="inherit"`) | `REASONING:` brief header *(no per-call param)* | `send_message(Recipient, Message)` |
| **Claude Code / Codex / Cursor** | Background task / default subagent (worktree if overlapping) | Reasoning/effort arg + `REASONING:` brief header | Mailbox / session message / callback |

> [!NOTE]
> - **Pi (`pi-subagents`):** install via `pi install npm:pi-subagents`; give your orchestrator `subagent`, `contact_supervisor`, and `subagent_supervisor` in `tools` (or `allowNestedSubagents: true`) without `edit`/`write` so it physically delegates writes (`maxSubagentDepth` defaults to `2`).
> - **OMP (`oh-my-pi`):** enable 3-layer fan-out and non-blocking dispatch once via `omp config set task.maxRecursionDepth 2`, `omp config set task.enableEffort true`, `omp config set task.maxEffort max`, and `omp config set async.enabled true`.
> - **Depth-limited runtimes:** never silently fall back to doing swarm work in the Main Session — run `deepswarm-orchestrator` as a detached sibling session or report the missing depth setting.

<details>
<summary>Optional: dedicated custom agent wrappers (and why we don't ship <code>.agents/agents/</code>)</summary>

We intentionally distribute everything under `skills/deepswarm/` rather than shipping root `.agents/agents/*.md`:
- `npx skills add` (`skills@1.10.1`) installs **only** `skills/<name>/` directories — root `.agents/agents/` is silently ignored ([`vercel-labs/skills#1929`](https://github.com/vercel-labs/skills/issues/1929)).
- Only **Antigravity** reads `.agents/agents/*.md`; other harnesses use separate paths (**Pi**: `.pi/agents/*.md` or `~/.pi/agent/agents/*.md`, **OMP**: `.omp/agents/*.md` or `~/.omp/agent/agents/*.md`, **OpenCode**: `.opencode/agents/*.md`, **Claude Code**: `.claude/agents/*.md`, **Codex CLI**: `.codex/agents/*.toml`, **Cursor**: `.cursor/agents/*.md`).

A thin **no-`edit`** orchestrator wrapper eliminates leaf-worker prompt collisions without duplicating doctrine:

```markdown
---
name: deepswarm-orchestrator
description: Background DeepSwarm orchestrator — coordinates workers, never edits repo files directly.
# Pi (pi-subagents): tools: read, bash, grep, find, subagent, contact_supervisor, subagent_supervisor
# OMP (oh-my-pi):    tools: read, find, grep, glob, bash, web_search, ast_grep, lsp, task, write  |  spawns: "*"
---
Load the `deepswarm` skill and read its `references/orchestrator.md` before executing `[ORCH_BRIEF]`. Never edit repository files directly.
```

- **Antigravity caveat:** an unmapped or misspelled tool name in `tools:` can hang the subagent process, while omitting `tools:` defaults to a small read-only tool set — pass exact Antigravity tool names or rely on runtime `define_subagent`.
- **OpenCode caveat:** a Markdown agent file body sets `system`, which **replaces** the provider's base prompt; prefer leaving `system` unset and referencing `deepswarm` via minimal `instructions` config.

</details>

## Usage Examples

| Goal | Example prompt |
| :--- | :--- |
| **Auto-sized build** | *"`/deepswarm` Build the calculator module (`engine.js`, `app.js`, `index.html`, `styles.css`)."* |
| **Fixed count** | *"`/deepswarm 4` Refactor the API routes, validation, store, and tests."* |
| **Parallel swarms** | *"Spawn two DeepSwarm orchestrators — one for auth (`auth`), one for settings UI (`ui`)."* |
| **Reasoning override** | *"Run DeepSwarm on this migration with all subagents on `max`."* |
| **Status / inbox reply** | *"Status of `auth`?"* / *"Done with `NY-api-01`. For `NY-ui-01`, always use system theme."* |

## Repository Structure

```text
DeepSwarm/
├── assets/banner.jpg
├── skills/deepswarm/
│   ├── SKILL.md                     # Main Session protocol, compact envelopes & tool mapping
│   └── references/orchestrator.md   # Canonical Orchestrator doctrine & generic worker prompt
├── LICENSE                          # MIT
└── README.md
```

## Credits & License

Workflow inspired by Ryan Vogel ([@ryanvogel](https://x.com/ryanvogel)): [noise isolation](https://x.com/ryanvogel/status/2128847936935313413) · [3-layer parallel workflow](https://x.com/ryanvogel/status/2128290510133444669). Released under the [MIT License](./LICENSE).
