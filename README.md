<div align="center">

<a href="https://github.com/hypsunk/DeepSwarm">
  <img src="./assets/banner.jpg" alt="DeepSwarm — Low-noise 3-layer multi-agent orchestrator" width="100%" />
</a>

<br />
<br />

**A 3-layer, low-noise multi-agent orchestrator skill for AI coding agents.**<br />
Isolates all swarm chatter inside background orchestrator subagents while dynamically sizing **`deepseek v4.1 flash 1017`** reasoning (`low` · `high` · `max`) per task.

<p>
  <a href="https://github.com/hypsunk/DeepSwarm/releases/latest">
    <img src="https://img.shields.io/github/v/release/hypsunk/DeepSwarm?style=flat-square&color=5CE1B8&labelColor=111318" alt="Latest Release" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-F5B942?style=flat-square&labelColor=111318" alt="MIT License" />
  </a>
  <img src="https://img.shields.io/badge/model-deepseek%20v4.1%20flash%201017-FF6B4A?style=flat-square&labelColor=111318" alt="Model: deepseek v4.1 flash 1017" />
  <img src="https://img.shields.io/badge/reasoning-low%20%7C%20high%20%7C%20max-242833?style=flat-square&labelColor=111318" alt="Reasoning: low | high | max" />
  <a href="https://github.com/vercel-labs/skills">
    <img src="https://img.shields.io/badge/installer-npx%20skills%20add-5CE1B8?style=flat-square&labelColor=111318" alt="Vercel skills CLI" />
  </a>
</p>

<p>
  <a href="#install">Install</a> ·
  <a href="#why-deepswarm">Why DeepSwarm</a> ·
  <a href="#architecture">Architecture</a> ·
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
| **Reasoning spend** | One-size-fits-all budget | Dynamic `low` / `high` / `max` per orchestrator & worker |

---

## Architecture

DeepSwarm separates conversation from execution across three strict layers. Workers **never** receive `MAIN_SESSION_ID` — all raw worker output stops inside the Orchestrator.

```mermaid
flowchart TD
    U(["You"]) <-->|"Clean inbox + final result"| M["Main Session · updated 1x"]
    M -->|"Brief + ORCH_REASONING (low / high / max)"| O["Orchestrator · 200+x · deepseek v4.1 flash 1017"]
    O -.->|"NEEDS_YOU (once/id) · FINAL_REPORT (once)"| M
    M -.->|"HUMAN_RESOLUTION · pull-only STATUS_QUERY"| O
    O --> B["Parallel Builders (1 file / module each)"]
    O --> R["Fresh Parallel Reviewers (read-only vs contract)"]
    O --> F["Targeted Fixers (confirmed defects only)"]
    B -->|"Results stop here"| O
    R -->|"Results stop here"| O
    F -->|"Results stop here"| O
```

### Six-Phase Single Run

Modeled after the companion [workflow breakdown](https://x.com/ryanvogel/status/2128290510133444669) (*e.g. 20 minutes, 8 workers, 1 wake-up*):

| Phase | Owner | What happens |
| :---: | :--- | :--- |
| **1** | Orchestrator | Inspects minimally; writes one concrete shared **contract** and disjoint per-file `[WORKER_BRIEF]`s with individual `low \| high \| max` reasoning tiers. |
| **2** | Builders | Launches parallel `deepswarm-builder` workers in a single turn (disjoint file ownership, shared working copy). |
| **3** | Orchestrator | Holds its session open and waits reactively. Absorbs all worker results silently; retries or re-scopes internally. |
| **4** | Orchestrator + Reviewers | Runs deterministic checks (`build`, `typecheck`, `lint`, `test`) **while** spawning fresh, independent read-only `deepswarm-reviewer` workers (1 per slice — never the builder that wrote it). |
| **5** | Fixers | Dispatches minimal `deepswarm-fixer` workers only for confirmed defects, re-verifying affected checks then the relevant suite once (capped at **3 rounds** per issue). |
| **6** | Main Session | Receives **one** `[FINAL_REPORT]`, lightly sanity-checks the delivered files/diff against the contract, and answers you. |

> [!NOTE]
> The Main Session keeps **full pull-only access** to all sub-sessions (list, status query, steering, or transcript inspection) — used only when you explicitly ask or during final verification.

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

All invoked subagents (`deepswarm-orchestrator`, `deepswarm-builder`, `deepswarm-reviewer`, `deepswarm-fixer`) are pinned exclusively to **`deepseek v4.1 flash 1017`** using only its three valid reasoning levels: **`low`**, **`high`**, and **`max`**.

Both the **Main Session** and the **Orchestrator** pick the **lowest** reasoning level sufficient for correctness on each individual task (with a 3–6 word justification).

### Main Session → `deepswarm-orchestrator`

| Level | When to choose |
| :--- | :--- |
| 🟢 **`low`** | Mechanical 2–4 file tasks, obvious interfaces, boilerplate, copy or style updates, no tricky invariants. |
| 🟡 **`high`** | **Default.** Standard feature builds, refactors, API + UI wiring, test suites, multi-file contracts with moderate state. |
| 🔴 **`max`** | Complex architecture, concurrency/races, auth/security/crypto/payments, migrations, ambiguous multi-system bugs, or 8+ coupled slices. |

### Orchestrator → Workers *(set individually per worker)*

| Level | `deepswarm-builder` | `deepswarm-reviewer` | `deepswarm-fixer` |
| :--- | :--- | :--- | :--- |
| 🟢 **`low`** | Boilerplate, static HTML/CSS, config/types mirror, simple CRUD/glue, docs. | Export & signature checklist, static markup/CSS, trivial glue files. | Obvious typo, import/export mismatch, single-line lint/type error. |
| 🟡 **`high`** | Core business logic, stateful UI/hooks, parsers, API handlers, real tests. | Logic correctness, edge cases, contract compliance, error handling. | Multi-line behavioral bug, failing test, contract drift across checks. |
| 🔴 **`max`** | Auth/security boundaries, locking/concurrency, algorithms, tricky migrations. | Security & trust boundaries, race conditions, data-loss risks, invariants. | Stubborn defect surviving a `high` fix, Heisenbug, root-cause invariant fix. |

> [!TIP]
> **Built-in Guardrails:**
> - **Automatic retry escalation:** failed `low` worker → retries at `high`; failed `high` → retries at `max` (staying on `deepseek v4.1 flash 1017`, max 3 rounds/issue).
> - **Security review floor:** security, auth, crypto, permission, and data-integrity reviews never drop below **`high`** (prefer **`max`**).
> - **User overrides:** explicit instructions like *"run everything on `max`"* or *"keep workers on `low`"* always take precedence.

<details>
<summary>Message protocol envelopes</summary>

- **`[ORCH_BRIEF]`** (`Main → Orchestrator`): `MAIN_SESSION_ID`, `ORCH_LABEL`, `SUBAGENT_MODEL`, `ORCH_REASONING`, `WORKER_REASONING_POLICY`, `GOAL`, `SCOPE`, `CONSTRAINTS`
- **`[WORKER_BRIEF]`** (`Orchestrator → Worker`, never includes `MAIN_SESSION_ID`): `ROLE`, `MODEL`, `REASONING`, `OWNED_FILES`, `CONTRACT`, `TASK`
- **`[NEEDS_YOU]`** (`Orchestrator → Main`, once per unique `id`/`key`): `id`, `key`, `orch`, `type`, `ask`, `blocks`, `options`
- **`[HUMAN_RESOLUTION]`** (`Main → Orchestrator`): `id`, `status` (`resolved | skipped | cancelled`), `response`
- **`[FINAL_REPORT]`** (`Orchestrator → Main`, once at completion): `orch`, `model`, `orch_reasoning`, `status`, `summary`, `files`, `workers` *(with L/H/M tier counts)*, `checks`, `escalations_resolved`, `skipped`, `risks`
- **Pull-only / Failure**: `[STATUS_QUERY]` → `[STATUS_REPLY]` and `[ORCH_FAILED]`

See [`skills/deepswarm/SKILL.md`](./skills/deepswarm/SKILL.md) for the full specification and ready-to-use subagent system prompts.

</details>

---

## Agent Compatibility

| Agent / Runtime | Role & Background Spawn | Model & Reasoning (`low \| high \| max`) | Mid-Run Messaging |
| :--- | :--- | :--- | :--- |
| **OpenCode / API harnesses** | Agent config + background subagent spawn | Passes exact `deepseek v4.1 flash 1017` model ID + `variant` / `reasoning` / `reasoning_effort` | Native parent/session messaging API |
| **Antigravity** | `define_subagent` + async `invoke_subagent` | `inherit` (or host-mapped slot) + explicit brief headers *(see note below)* | `send_message(Recipient, Message)` |
| **Claude Code / Codex / Cursor / Generic** | Subagent definition + background task / worktree | Passes model + reasoning/effort arg when supported; brief headers always included | Mailbox / session message / async callback |

> [!NOTE]
> **Antigravity native `invoke_subagent`:** Antigravity's built-in `invoke_subagent` tool currently accepts `Model: inherit | flash_lite | flash | pro` without a dedicated per-call reasoning parameter. DeepSwarm never silently switches model families — run your session on `deepseek v4.1 flash 1017` with `inherit` (or configure host-mapped slots for `low`/`high`/`max`), while every envelope carries explicit `MODEL` and `REASONING` headers.

---

## Usage Examples

| Goal | Example prompt |
| :--- | :--- |
| **Single quiet build** | *"Use DeepSwarm to build the calculator module (`engine.js`, `app.js`, `index.html`, `styles.css`) and keep the main session quiet."* |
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
