# Headless and Interactor

> `contractVersion`: **1.0.0**

The matrix of session-start combinations of SM, security mode, and interactor — covering headless runs (CI, scripts, scheduled jobs) and interactive sessions. Resolves every case unambiguously so operators don't discover "session stuck waiting for input" at runtime.

> **Headless emit-and-halt (Q-7).** When any Interaction Protocol request is raised in headless mode, core emits a structured "permission required" message (the full Interaction Protocol request shape — `kind`, `correlationId`, `context`) and **halts the turn**. There is no per-request-kind decision matrix; every kind halts. The `--yolo` CLI flag is the escape valve: in headless it skips all Interaction Protocol prompts (auto-approves all); in interactive mode it skips tool approvals only (and never flips the security mode).

---

## The axes

```mermaid
flowchart LR
    SM{SM attached?}
    Mode{mode?}
    Inter{interactor?}
    SM -->|yes / no| Decide
    Mode -->|ask / yolo / allowlist| Decide
    Inter -->|yes / no| Decide
    Decide[decision<br/>table]
```

| Axis | Values |
|---|---|
| SM attached | yes / no |
| Security mode | `ask` / `yolo` / `allowlist` |
| Interactor present | yes / no |

---

## The decision table

The SM does **not** answer individual approval requests. The stage's `allowedTools` declares the envelope deterministically; mid-`Act` out-of-envelope proposals become `grantStageTool` requests routed to the interactor.

| SM | Proposal | Mode | Interactor | Result |
|---|---|---|---|---|
| yes | in stage `allowedTools` | any | any | Runs without prompt. Guard hooks still apply. Headless-safe. |
| yes | out of `allowedTools` | any | yes | `grantStageTool` interaction; user approves/denies. Approve token consumption bypasses mode gate. Interactive-safe. |
| yes | out of `allowedTools` | any | no | **Emit-and-halt** (Q-7): core emits `HeadlessInteractionRequired` with the full `grantStageTool` request shape and halts the turn. `--yolo` is the only escape (auto-approves). |
| no | any | `yolo` | any | Tools run without prompt. Headless-safe. |
| no | any | `ask` | yes | Interactor prompts per tool call. Interactive-safe. |
| no | any | `ask` | no | **Emit-and-halt** at first approval need: `HeadlessInteractionRequired` is emitted; `--yolo` is the only escape. `MissingInteractor` warning at session start. |
| no | any | `allowlist` | yes | Matched approval-keys run; unmatched prompt interactor. Interactive-safe. |
| no | matched | `allowlist` | no | Runs (no IP request fires for an approval-key match). Headless-safe. |
| no | unmatched | `allowlist` | no | **Emit-and-halt** at first unmatched call. |

---

## Why SM makes any mode headless-safe

An attached SM's current stage owns the approval posture through its declared `allowedTools`:

- A proposal matching `allowedTools` runs without prompt — the stage's declared envelope is approve-by-construction for those tools.
- A proposal outside `allowedTools` auto-issues `grantStageTool` (see [Interaction Protocol](../core/Interaction-Protocol#grantstagetool)). Without an interactor — and without `--yolo` — the request **emit-and-halts** uniformly with every other Interaction Protocol kind: core emits `HeadlessInteractionRequired` carrying the full request shape, and the turn pauses. The caller resolves by re-launching with `--yolo` or with the missing approval already in place.
- Guard hooks still run on every executed call; a guard deny blocks in any mode.

Headless workflows that pre-declare every needed tool inside the stage's `allowedTools` (or run with `--yolo`) terminate without halting. Workflows that propose out-of-envelope tools without `--yolo` halt at the first such proposal. See [State Machines](../contracts/State-Machines), [SM Stage Lifecycle](../contracts/SM-Stage-Lifecycle), [Security Modes](../security/Security-Modes).

---

## Why `ask` without both SM and interactor is a misconfig

`ask` mode asks the user. If nothing is there to answer, the session blocks — and `ask` has no timeout to auto-deny. The result in CI would be a stuck job burning time.

Core emits a `MissingInteractor` diagnostic at session start if:

- `mode = ask` AND
- no interactor registered AND
- no SM attached.

The diagnostic is a **warning** at session start, not an error — the session may still work if tool calls never happen (e.g., a turn with only text generation). It becomes an error at the **first approval need**.

---

## `allowlist` without interactor

`allowlist` tools on the list run freely. Tools off the list would normally prompt. Without an interactor, off-list tools fail.

This is a valid configuration for strictly scripted workflows: the allowlist is the contract of "what this script may do." Anything outside is a hard failure, which is the correct CI behavior.

---

## Interactor registration at session start

A session may have **multiple active interactors concurrently** (see [UI contract — `roles` array](../contracts/UI), [Interaction Protocol — multiple interactors](../core/Interaction-Protocol#multiple-interactors)). Each Interaction Protocol request fans out to every active interactor; the first to respond wins (`InteractionAnswered` is broadcast; late responses receive `Session/InteractionAlreadyAnswered`).

Interactor activation:

1. Every loaded UI extension whose `roles` array includes `interactor` is active as an interactor.
2. If no loaded UI declares `interactor` in `roles`, the session is **headless**: no interactor is active, and the emit-and-halt rule (above) governs every Interaction Protocol request.

Subscribers and interactors are not mutually exclusive — a UI may declare both via its `roles` array.

---

## Headless-specific behaviors

In a headless session:

- No interactor prompts. The UI subscribers (loggers, file-based output) observe only.
- The attached SM's stage `allowedTools` is the sole decision-maker for tool approvals.
- Compaction / auth / model-pick questions that would ordinarily ask the user either resolve via SM or fail deterministically.

`Auth.DeviceCode` interaction is **not** headless-safe without an interactor — the device code flow requires a human to complete the OAuth step. A headless session relying on device-code auth will fail unless credentials are pre-provisioned through [Env Provider](../core/Env-Provider).

---

## Headless behavior: emit-and-halt (Q-7)

When `--headless` is set and any Interaction Protocol request is raised, core does **not** consult a per-kind decision matrix. The behavior is uniform: emit a structured `HeadlessInteractionRequired` event carrying the full request shape, then halt the turn. The session does not block waiting for input; it terminates the current turn with a typed audit record.

```
event: HeadlessInteractionRequired
{
  requestKind: "Approve" | "grantStageTool" | "Ask" | "Select" | "Confirm" | "Auth.DeviceCode" | "Auth.Password",
  correlationId: string,
  context: { ... full request payload ... },
  decision: "halt",
  reason: "headless: no interactor and no --yolo escape"
}
```

The audit trail records `{requestKind, decision: "halt", reason}` for every halted request. Operators wire the emitted event into their job-control surface (CI logs, scheduled-job alerting) to know which Interaction Protocol prompt blocked the run.

### `--yolo` escape

The `--yolo` CLI flag is the escape valve when headless workflows **must** auto-resolve prompts:

| Context | `--yolo` behavior |
|---|---|
| `--headless --yolo` | All Interaction Protocol prompts auto-approve. No emit-and-halt; the session runs through. |
| Interactive mode `--yolo` | Tool approvals are skipped (equivalent to `mode: yolo` for the approval gate). The security mode is **not** flipped — `mode` remains whatever was recorded at session start (invariant #3). |

`--yolo` does not turn off the SM (an SM-deny still blocks) and does not bypass guard hooks (a guard-deny still wins). It bypasses only the human-in-the-loop prompts.

### No API key via argv

Credentials are **never** passed as command-line arguments. There is no `--api-key`, `--token`, `--password`, or equivalent flag. Credentials are pre-provisioned through the [Env Provider](../core/Env-Provider) — OS env or `settings.json` (`env` section) — and resolved by their declared name at request time. A headless session that depends on provider auth requires the provider's `apiKeyRef` to point to an env name that resolves at startup.

### Pre-configured provider/model required

Headless sessions require a default provider and model resolved from `settings.json` (project or global) or env. There is no interactive provider/model picker in headless. A session launched with `--headless` and no resolvable default fails fast at session start with `Validation/MissingHeadlessDefaults`.

See [Launch Arguments](Launch-Arguments) for the full flag set.

---

## Serialized parallel approvals

When multiple tool calls fan out and need approval, they are **serialized** through the interactor. For each proposed call, SM precedence runs first: calls in the stage's `allowedTools` (or covered by a matching one-shot grant token) are SM-approved; out-of-envelope calls cause core to auto-issue a `grantStageTool` interaction that the interactor prompts for in sequence. See [Tool Approvals](../security/Tool-Approvals), [Parallel Tool Approvals](../flows/Parallel-Tool-Approvals).

---

## Fail-fast behavior for misconfig

The `MissingInteractor` warning becomes a hard error on first approval need. The error shape:

```
error: session requires approval but no interactor is attached
  session.id: …
  requestedBy: tool <name>
  mode: ask
  sm: none

suggestion:
  - attach an interactor
  - start the session in yolo mode (inside a container) — mode is session-fixed
  - attach a State Machine
```

The session terminates cleanly with a non-zero exit code. Audit records `SessionTerminatedMisconfigured`.

---

## Example flows

See:

- [Default Chat](../flows/Default-Chat) — interactive, no SM.
- [Headless Run](../flows/Headless-Run) — three variations of the headless matrix.
- [State Machine Workflow](../flows/State-Machine-Workflow) — SM-driven, headless-safe.

---

## Related pages

- [UI (contract)](../contracts/UI)
- [State Machines](../contracts/State-Machines)
- [Security Modes](../security/Security-Modes)
- [Tool Approvals](../security/Tool-Approvals)
- [Interaction Protocol](../core/Interaction-Protocol)
- [Session Lifecycle](../core/Session-Lifecycle)
- [Launch Arguments](Launch-Arguments)
- [Health and Diagnostics](../operations/Health-and-Diagnostics)

---

## Changelog

### 1.0.0 — initial

- SM × mode × interactor matrix; `MissingInteractor` warning at session start; serialized parallel approvals; `Auth.DeviceCode` not headless-safe without pre-provisioned credentials.
- **Headless emit-and-halt:** any Interaction Protocol request in headless mode emits `HeadlessInteractionRequired` (full request shape audited) and halts the turn — uniform across every request kind, no per-kind carve-out.
- `--yolo` escape: in headless, skips all Interaction Protocol prompts (auto-approves all); in interactive, skips tool approvals only without flipping the session-fixed mode.
- No API key via argv: credentials come from env / `settings.json` only; no `--api-key` flag exists.
- Pre-configured provider/model requirement; missing defaults fail fast with `Validation/MissingHeadlessDefaults`.
