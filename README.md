# DeepSwarm

A 3-layer, low-noise multi-agent orchestrator skill (`Main Session -> Orchestrator -> Workers`) modeled after [Ryan Vogel's workflow](https://x.com/ryanvogel/status/2128847936935313413), pinned to **`deepseek v4.1 flash 1017`** with dynamic task-based reasoning selection (`low | high | max`) for every invoked subagent.

Installable across AI coding agents via [Vercel's `skills` CLI](https://github.com/vercel-labs/skills).

## Install

```bash
npx skills add hypsunk/DeepSwarm
```

Install globally or target specific agents:

```bash
# Global install
npx skills add hypsunk/DeepSwarm -g

# Target specific agent(s)
npx skills add hypsunk/DeepSwarm -a opencode
npx skills add hypsunk/DeepSwarm -a antigravity
npx skills add hypsunk/DeepSwarm -a claude-code
npx skills add hypsunk/DeepSwarm -a codex
npx skills add hypsunk/DeepSwarm -a cursor

# Non-interactive install for all detected agents
npx skills add hypsunk/DeepSwarm --skill deepswarm -g -y
```

## Why DeepSwarm?

> *"A lot of people don't understand the difference between the main session and the orchestrator. One simple key difference: **noise**."* — [@ryanvogel](https://x.com/ryanvogel/status/2128847936935313413)

Talking directly to an orchestrator buries questions under hundreds of subagent starts/finishes, progress logs, builds, and tests. When you step away, the orchestrator either spams the same request repeatedly or gives up asking.

DeepSwarm isolates all churn inside background Orchestrator subagent(s) so your Main Session stays quiet, responsive, and free for unrelated questions or additional parallel swarms:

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

## Core Architecture

### 1. Six-Phase Single Run (Orchestrator)
Based on the companion [workflow breakdown](https://x.com/ryanvogel/status/2128290510133444669):
1. **Contract & Briefs** — writes one concrete shared contract and strictly non-overlapping per-file `[WORKER_BRIEF]`s with per-worker reasoning tiers.
2. **Parallel Builders** — spawns `deepswarm-builder` subagents in parallel (shared working copy for disjoint files; workers never receive `MAIN_SESSION_ID`).
3. **Hold Open & Absorb** — waits reactively; all worker outputs stop at the Orchestrator with zero upward chatter.
4. **Checks + Parallel Reviewers** — runs deterministic checks (`build`, `typecheck`, `lint`, `test`) **while** spawning fresh, independent read-only `deepswarm-reviewer` subagents (1 per slice).
5. **Targeted Fix Loop** — dispatches minimal `deepswarm-fixer` subagent(s) only for confirmed defects (max 3 rounds/issue).
6. **Single Final Report** — sends one `[FINAL_REPORT]` wake-up to the Main Session, which lightly verifies the work before answering you.

### 2. Send-Once-and-Forget `needs you` Inbox
When human intervention is genuinely required, the Orchestrator emits `[NEEDS_YOU]` **exactly once** using one of 4 types (`input`, `feedback`, `review`, `action`), parks **only** dependent tasks, keeps running everything unblocked, and never nags again:

```text
needs you (2)
- [ ] `NY-api-01` [api] Set GitHub deploy key in repo settings — action (blocks deploy job)
- [ ] `NY-ui-01` [ui] Confirm light-only or system theme toggle — input (blocks ThemeSwitch)
```

When you reply, the Main Session relays `[HUMAN_RESOLUTION]` to the owning Orchestrator, checks items off, and returns to `all clear — nothing needs you`.

### 3. Single-Model Dynamic Reasoning (`deepseek v4.1 flash 1017`)
Every subagent runs exclusively on **`deepseek v4.1 flash 1017`** using only its three reasoning levels (`low | high | max`). Both layers pick the lowest sufficient level per task:

- **Main Session → `deepswarm-orchestrator`**
  - `low`: mechanical 2–4 file changes, obvious interfaces, boilerplate/copy/style updates.
  - `high`: standard feature builds, refactors, API + UI wiring, test suites (default).
  - `max`: complex architecture, concurrency/races, auth/security/crypto/payments, migrations, 8+ coupled slices.
- **Orchestrator → Workers** (set **individually per worker**)
  - `low`: boilerplate, static HTML/CSS, trivial glue/docs, export checklists, single-line typo/lint fixes.
  - `high`: core logic, stateful UI/hooks, API handlers, non-trivial tests, logic/edge-case reviews, behavioral bug fixes.
  - `max`: security boundaries, locking/concurrency, algorithms, critical invariant audits, stubborn root-cause fixes.
- **Guardrails**: automatic retry escalation (`low -> high -> max` on failure) and a security review floor (`high` min; prefer `max`). Explicit user overrides (e.g. `all max` or `workers low`) take precedence.

## Agent Compatibility

| Agent / Runtime | Notes |
|---|---|
| **OpenCode / API harnesses** | Native support for passing the configured `deepseek v4.1 flash 1017` ID + per-call `variant` / `reasoning` / `reasoning_effort` (`low \| high \| max`) and mid-run parent messaging. |
| **Antigravity** | Uses `define_subagent`, `invoke_subagent`, `send_message`, and `manage_subagents`. Native `invoke_subagent` exposes `Model: inherit \| flash_lite \| flash \| pro` without a per-call reasoning field, so DeepSwarm uses `inherit` (when running `deepseek v4.1 flash 1017`) or host-mapped slots plus explicit `MODEL` / `REASONING` brief headers. |
| **Claude Code / Codex / Cursor / Generic** | Maps directly to background subagent spawn, worktree isolation (for overlapping orchestrators), and brief-level reasoning metadata. |

## Usage Examples

- **Start a build**: *"Use DeepSwarm to build the calculator module (`engine.js`, `app.js`, `index.html`, `styles.css`) and keep the main session quiet."*
- **Run parallel swarms**: *"Spawn two DeepSwarm orchestrators in parallel — one for auth middleware, one for the settings UI."*
- **Override reasoning**: *"Run DeepSwarm on this migration with all subagents on `max`."*
- **Inspect on demand**: *"Status of `api` orchestrator?"*
- **Resolve inbox items**: *"Done with `NY-api-01`, deploy key is set. For `NY-ui-01`, use system theme toggle."*

## Repository Structure

```text
DeepSwarm/
├── README.md
├── LICENSE
└── skills/
    └── deepswarm/
        └── SKILL.md
```

## Credits

Workflow architecture inspired by Ryan Vogel ([@ryanvogel](https://x.com/ryanvogel)):
- [Main session vs. orchestrator (noise isolation)](https://x.com/ryanvogel/status/2128847936935313413)
- [3-layer parallel build & single wake-up workflow](https://x.com/ryanvogel/status/2128290510133444669)

## License

[MIT](./LICENSE)
