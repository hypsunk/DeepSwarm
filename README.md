<div align="center">

<a href="https://github.com/hypsunk/DeepSwarm">
  <img src="./assets/banner.jpg" alt="DeepSwarm — Low-noise 3-layer multi-agent orchestrator" width="100%" />
</a>

<br />
<br />

**A 3-layer, low-noise multi-agent orchestrator skill for AI coding agents.**<br />
Model-agnostic, role-free worker design: isolates all swarm chatter inside background orchestrator subagents and dynamically sizes **reasoning (`low` · `high` · `max`)** per task.

<p>
  <a href="https://github.com/hypsunk/DeepSwarm/releases/latest">
    <img src="https://img.shields.io/github/v/release/hypsunk/DeepSwarm?style=flat-square&color=5CE1B8&labelColor=111318" alt="Latest Release" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-F5B942?style=flat-square&labelColor=111318" alt="MIT License" />
  </a>
  <img src="https://img.shields.io/badge/reasoning-low%20%7C%20high%20%7C%20max-FF6B4A?style=flat-square&labelColor=111318" alt="Reasoning: low | high | max" />
  <a href="https://github.com/vercel-labs/skills">
    <img src="https://img.shields.io/badge/installer-npx%20skills%20add-5CE1B8?style=flat-square&labelColor=111318" alt="Vercel skills CLI" />
  </a>
</p>

<p>
  <a href="#install">Install</a> ·
  <a href="#why-deepswarm">Why DeepSwarm</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#subagent-count">Subagent Count</a> ·
  <a href="#needs-you-inbox">Needs-You Inbox</a> ·
  <a href="#dynamic-reasoning">Dynamic Reasoning</a> ·
  <a href="#agent-compatibility">Compatibility</a> ·
  <a href="#usage-examples">Examples</a>
</p>

</div>

---

## Install

Install directly into any project via [Vercel's `skills` CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add hypsunk/DeepSwarm
```

<details>
<summary>More install options (global, specific agent, non-interactive)</summary>

```bash
# Target a specific agent inside the current project
npx skills add hypsunk/DeepSwarm -a opencode
npx skills add hypsunk/DeepSwarm -a antigravity
npx skills add hypsunk/DeepSwarm -a claude-code
npx skills add hypsunk/DeepSwarm -a codex
npx skills add hypsunk/DeepSwarm -a cursor

# Install globally across all projects
npx skills add hypsunk/DeepSwarm -g

# Non-interactive install for all detected agents
npx skills add hypsunk/DeepSwarm --skill deepswarm -y
```

</details>

---

## Why DeepSwarm?

> *"A lot of people don't understand the difference between the main session and the orchestrator. One simple key difference: **noise**."* — [@ryanvogel](https://x.com/ryanvogel/status/2128847936935313413)

When you talk directly to a swarm orchestrator, questions get buried under hundreds of subagent start/finish notifications, progress logs, builds, and test runs. Step away for five minutes and the orchestrator either spams the same request repeatedly or gives up asking.

| | Talking to an Orchestrator | With **DeepSwarm** |
| :--- | :--- | :--- |
| **Chat signal** | `200+×` updates, raw worker & test logs | `1×` clean final report (plus true blockers only) |
| **While a build runs** | Session drowned in swarm churn | Main Session stays quiet & free for other questions |
| **Human action needed** | Repeated across turns, buried, or dropped | Sent **once**, parked cleanly in `needs you (N)` |
| **Unblocked work** | Stalls or repeats asks between waves | Continues running in parallel without nagging |
| **Multiple swarms** | Unmanageable noise explosion | Scale concurrent orchestrators behind one inbox |
| **Worker setup** | Rigid role/model sprawl | Model-agnostic generic workers, sized only by `low` / `high` / `max` |

---

## Architecture

DeepSwarm separates conversation from execution across three strict layers. There are **no hardcoded model names** and **no separate worker role types** — every worker is a generic subagent running your session's active model with a task-specific reasoning level (`low | high | max`). Workers **never** receive `MAIN_SESSION_ID`.

```mermaid
flowchart TD
    U(["You"]) <-->|"Clean inbox + final result"| M["Main Session · updated 1x"]
    M -->|"Brief + REASONING (low / high / max)"| O["Orchestrator · updated 200+x"]
    O -.->|"NEEDS_YOU (once/id) · FINAL_REPORT (once)"| M
    M -.->|"HUMAN_RESOLUTION · pull-only STATUS_QUERY"| O
    O --> W1["Worker · reasoning: low"]
    O --> W2["Worker · reasoning: high"]
    O --> W3["Worker · reasoning: max"]
    W1 -->|"Results stop here"| O
    W2 -->|"Results stop here"| O
    W3 -->|"Results stop here"| O
```

### Six-Phase Single Run

Modeled after the companion [workflow breakdown](https://x.com/ryanvogel/status/2128290510133444669) (*e.g. 20 minutes, 8 workers, 1 wake-up*):

| Phase | Owner | What happens |
| :---: | :--- | :--- |
| **1** | Orchestrator | Inspects minimally; writes one concrete shared **contract** and disjoint per-file `[WORKER_BRIEF]`s with individual `low \| high \| max` reasoning levels. |
| **2** | Workers (`read-write`) | Launches parallel generic workers in a single turn (1 file/module each, disjoint ownership, shared working copy). |
| **3** | Orchestrator | Holds its session open and waits reactively. Absorbs all worker results silently; retries or re-scopes internally. |
| **4** | Orchestrator + Workers (`read-only`) | Runs deterministic checks (`build`, `typecheck`, `lint`, `test`) **while** spawning fresh generic workers to independently audit each file/slice against the contract (never reusing the worker that edited it). |
| **5** | Workers (`read-write`) | Dispatches minimal generic workers only for confirmed defects, re-verifying affected checks then the relevant suite once (capped at **3 rounds** per issue). |
| **6** | Main Session | Receives **one** `[FINAL_REPORT]`, lightly sanity-checks the delivered files/diff against the contract, and answers you. |

> [!NOTE]
> The Main Session keeps **full pull-only access** to all sub-sessions (list, status query, steering, or transcript inspection) — used only when you explicitly ask or during final verification.

---

## Subagent Count

Specify how many parallel worker subagents (`WORKER_COUNT`) to split the task across — either **before your prompt** right after the `/` command or **inline inside your prompt**. Omit it to let DeepSwarm auto-size (`auto`, 1 worker per disjoint file/module).

```text
/deepswarm 4 Build the REST API routes, validation, storage layer, and tests
/deepswarm --agents 6 Refactor auth and billing modules
/deepswarm Split this dashboard redesign across 3 subagents
/deepswarm Bu projeyi 5 subagent ile refactor et
```

Accepted forms: leading `N`, `xN`, `Nx`, `-n N`, `--agents N`, `agents=N`, or inline counts paired with `subagent(s)` / `agent(s)` / `worker(s)` / `ajan`. Domain numbers (like *"4 columns"* or *"port 8080"*) are never mistaken for worker count.

| Case | How tasks are partitioned |
| :--- | :--- |
| **`N == slices`** | 1 disjoint file/module per worker. |
| **`N < slices`** | Cohesive files are bundled into **exactly `N`** balanced, non-overlapping partitions (concurrency never exceeds `N`). |
| **`N > slices`** | Large deliverables split only along clean independent files/tests; two `read-write` workers **never** edit the same file in the same wave. If only `K < N` disjoint units exist, the wave caps at `K` and reports `K/N` in `[FINAL_REPORT]`. |
| **Audit & patch waves** | Audit bundles stay `<= N`; patch passes spawn only as many workers as needed for confirmed defects (`<= N`, zero idle workers). |

Each partition still receives its own dynamically chosen **`low` / `high` / `max`** reasoning level.

---

## `needs you` Inbox

When an Orchestrator genuinely requires human intervention, it emits `[NEEDS_YOU]` **exactly once** with a deterministic ID and deduplication key, **forgets about reminding you**, parks *only* dependent tasks, and keeps executing everything unblocked.

| Type | Trigger | Example |
| :--- | :--- | :--- |
| `input` | Missing requirement, ambiguity, or config value | Choose light-only vs. system theme toggle |
| `feedback` | Subjective design, UX, or architecture call | Confirm API response pagination style |
| `review` | Explicit sign-off on risky or destructive change | Approve production schema migration |
| `action` | External step an agent cannot/must not perform | Add deploy key in GitHub repository settings |

```text
needs you (2)
- [ ] `NY-api-01` [api] Set GitHub deploy key in repo settings — action (blocks deploy job)
- [ ] `NY-ui-01` [ui] Confirm light-only or system theme toggle — input (blocks ThemeSwitch)
```

Reply in plain language — even hours later or for multiple orchestrators at once. The Main Session relays `[HUMAN_RESOLUTION]` to each owning Orchestrator, checks items off, and returns to `all clear — nothing needs you`.

---

## Dynamic Reasoning

DeepSwarm never pins a model name — every subagent inherits your active session model and varies **only** its reasoning level: **`low`**, **`high`**, or **`max`**.

Both the **Main Session** and the **Orchestrator** pick the **lowest** reasoning level sufficient for correctness on each individual task (with a 3–6 word justification).

### Main Session → Orchestrator

| Level | When to choose |
| :--- | :--- |
| 🟢 **`low`** | Mechanical 2–4 file tasks, obvious interfaces, boilerplate, copy or style updates, no tricky invariants. |
| 🟡 **`high`** | **Default.** Standard feature builds, refactors, API + UI wiring, test suites, multi-file contracts with moderate state. |
| 🔴 **`max`** | Complex architecture, concurrency/races, auth/security/crypto/payments, migrations, ambiguous multi-system bugs, or 8+ coupled slices. |

### Orchestrator → Generic Workers *(set individually per task)*

| Level | When to choose |
| :--- | :--- |
| 🟢 **`low`** | Boilerplate, static HTML/CSS, simple config/types mirror, docs, trivial glue, export/signature sanity checks, single-line typo/lint/import patches. |
| 🟡 **`high`** | Core business logic, stateful UI/hooks, parsers, API handlers, non-trivial tests, logic/edge-case/error audits, multi-line behavioral fixes. |
| 🔴 **`max`** | Auth/security boundaries, concurrency/locking, algorithms, tricky migrations, race/data-loss audits, critical invariants, stubborn bugs unresolved at `high`. |

> [!TIP]
> **Built-in Guardrails:**
> - **Automatic retry escalation:** failed `low` task → retries at `high`; failed `high` → retries at `max` (max 3 rounds/issue).
> - **Security floor:** security, auth, crypto, permission, and data-integrity tasks never drop below **`high`** (prefer **`max`**).
> - **User overrides:** explicit instructions like *"run everything on `max`"* or *"keep workers on `low`"* always take precedence.

<details>
<summary>Message protocol envelopes</summary>

- **`[ORCH_BRIEF]`** (`Main → Orchestrator`): `MAIN_SESSION_ID`, `ORCH_LABEL`, `WORKER_COUNT` (`<N | auto>`), `REASONING`, `WORKER_REASONING_POLICY`, `GOAL`, `SCOPE`, `CONSTRAINTS`
- **`[WORKER_BRIEF]`** (`Orchestrator → Worker`, never includes `MAIN_SESSION_ID`): `REASONING`, `ACCESS` (`read-write | read-only`), `OWNED_FILES`, `CONTRACT`, `TASK`
- **`[NEEDS_YOU]`** (`Orchestrator → Main`, once per unique `id`/`key`): `id`, `key`, `orch`, `type`, `ask`, `blocks`, `options`
- **`[HUMAN_RESOLUTION]`** (`Main → Orchestrator`): `id`, `status` (`resolved | skipped | cancelled`), `response`
- **`[FINAL_REPORT]`** (`Orchestrator → Main`, once at completion): `orch`, `orch_reasoning`, `worker_budget`, `status`, `summary`, `files`, `workers` *(total + `low`/`high`/`max` counts + `K/N` cap note if applicable)*, `checks`, `escalations_resolved`, `skipped`, `risks`
- **Pull-only / Failure**: `[STATUS_QUERY]` → `[STATUS_REPLY]` and `[ORCH_FAILED]`

See [`skills/deepswarm/SKILL.md`](./skills/deepswarm/SKILL.md) for the full specification and subagent system prompts.

</details>

---

## Agent Compatibility

| Agent / Runtime | Subagent Spawn | Reasoning (`low \| high \| max`) | Mid-Run Messaging |
| :--- | :--- | :--- | :--- |
| **OpenCode / API harnesses** | Agent config / default background subagent | Per-call `variant` / `reasoning` / `reasoning_effort` | Native parent/session messaging API |
| **Antigravity** | `define_subagent` + async `invoke_subagent` (`Model="inherit"`) | Explicit `REASONING:` brief header *(see note below)* | `send_message(Recipient, Message)` |
| **Claude Code / Codex / Cursor / Generic** | Background task / default subagent (worktree if overlapping) | Reasoning/effort arg when supported + `REASONING:` brief header | Mailbox / session message / async callback |

> [!NOTE]
> **Antigravity native `invoke_subagent`:** Antigravity's built-in `invoke_subagent` tool does not expose a dedicated per-call reasoning parameter. DeepSwarm keeps `Model="inherit"` (or host-mapped reasoning slots if configured) and passes `REASONING: low | high | max` inside every brief.

---

## Usage Examples

| Goal | Example prompt |
| :--- | :--- |
| **Auto-sized quiet build** | *"`/deepswarm` Build the calculator module (`engine.js`, `app.js`, `index.html`, `styles.css`) and keep the main session quiet."* |
| **Fixed count (prefix)** | *"`/deepswarm 4` Refactor the API routes, validation, store, and tests."* |
| **Fixed count (inline)** | *"`/deepswarm` Split the settings feature across 3 subagents."* |
| **Parallel swarms** | *"Spawn two DeepSwarm orchestrators in parallel — one for auth middleware (`auth`), one for the settings UI (`ui`)."* |
| **Reasoning override** | *"Run DeepSwarm on this database migration with all subagents on `max`."* |
| **Pull-only inspection** | *"Status of the `auth` orchestrator?"* |
| **Resolve inbox items** | *"Done with `NY-api-01`, deploy key is added. For `NY-ui-01`, go with system theme toggle."* |

---

## Repository Structure

```text
DeepSwarm/
├── assets/
│   └── banner.jpg              # README hero banner
├── skills/
│   └── deepswarm/
│       └── SKILL.md            # Complete DeepSwarm skill spec & prompts
├── LICENSE                     # MIT
└── README.md
```

---

## Credits

Workflow architecture inspired by Ryan Vogel ([@ryanvogel](https://x.com/ryanvogel)):
- [Main session vs. orchestrator — noise isolation](https://x.com/ryanvogel/status/2128847936935313413)
- [3-layer parallel build & single wake-up workflow](https://x.com/ryanvogel/status/2128290510133444669)

## License

Released under the [MIT License](./LICENSE).
