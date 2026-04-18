# Headless and Interactor

The matrix of session-start combinations of SM, security mode, and interactor — covering headless runs (CI, scripts, scheduled jobs) and interactive sessions. Resolves every case unambiguously so operators don't discover "session stuck waiting for input" at runtime.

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
| yes | out of `allowedTools` | any | no | `grantStageTool` **auto-denies**. Stage `Assert` sees the failed attempt. Headless-safe. |
| no | any | `yolo` | any | Tools run without prompt. Headless-safe. |
| no | any | `ask` | yes | Interactor prompts per tool call. Interactive-safe. |
| no | any | `ask` | no | **Fails at first approval need.** Misconfig; `MissingInteractor` warning at session start. |
| no | any | `allowlist` | yes | Matched tools run; unmatched prompt interactor. Interactive-safe. |
| no | matched | `allowlist` | no | Runs. Headless-safe for allowlisted tools. |
| no | unmatched | `allowlist` | no | Fails at first unmatched call. |

---

## Why SM makes any mode headless-safe

An attached SM's current stage owns the approval posture through its declared `allowedTools`:

- A proposal matching `allowedTools` runs without prompt — the stage's declared envelope is approve-by-construction for those tools.
- A proposal outside `allowedTools` auto-issues `grantStageTool` (see [Interaction Protocol](../core/Interaction-Protocol#grantstagetool)). Without an interactor the request auto-denies; the stage's `Assert` sees the failed attempt and either retries or fails the workflow per `resolutionPolicy`.
- Guard hooks still run on every executed call; a guard deny blocks in any mode.

Headless workflows are usually SM-driven precisely because the stage's `allowedTools` provides deterministic decisions without human input. See [State Machines](../contracts/State-Machines), [SM Stage Lifecycle](../contracts/SM-Stage-Lifecycle), [Security Modes](../security/Security-Modes).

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

The session has at most **one active interactor**. Multiple UIs may subscribe to events, but only one handles Interaction Protocol requests. See [UI (contract)](../contracts/UI).

Interactor selection:

1. If the config declares a preferred interactor by ID, use it.
2. Otherwise, the first UI with `role: interactor` or `role: both` becomes the interactor.
3. If none qualifies, the session is headless.

Later UIs register as subscribers regardless.

---

## Headless-specific behaviors

In a headless session:

- No interactor prompts. The UI subscribers (loggers, file-based output) observe only.
- The attached SM's stage `allowedTools` is the sole decision-maker for tool approvals.
- Compaction / auth / model-pick questions that would ordinarily ask the user either resolve via SM or fail deterministically.

`Auth.DeviceCode` interaction is **not** headless-safe without an interactor — the device code flow requires a human to complete the OAuth step. A headless session relying on device-code auth will fail unless credentials are pre-provisioned through [Env Provider](../core/Env-Provider).

---

## Headless behavior per interaction kind

The kinds enumerated in [Interaction Protocol — Request kinds](../core/Interaction-Protocol#request-kinds) resolve as follows when no interactor is attached:

| Kind | Headless behavior |
|---|---|
| `Approve` | SM approves via stage `allowedTools`; otherwise — in `yolo` — auto-approve; otherwise session errors at first prompt. |
| `grantStageTool` | **Auto-denies.** The denial appears in the current attempt's `grants[]` entry with `outcome: "deny"`; `Assert` sees the failed attempt and may retry or fail per `retryPolicy`. No prompt, no wait. |
| `Ask` | Session errors at first request. Used only by tools that explicitly prompt the user. |
| `Select` | Session errors at first request. |
| `Confirm` | Session errors at first request. |
| `Auth.DeviceCode` / `Auth.Password` | Session errors at first request. Credentials must be pre-provisioned via [Env Provider](../core/Env-Provider). |

Auto-denial of `grantStageTool` is intentional: granting the LLM a tool it was not pre-authorized for must never happen silently in an unattended session. Stage authors who anticipate a need for out-of-bound tools should declare them in `allowedTools` up front; otherwise the stage should fail the retry and either loop to a previous stage or abort per its resolution policy. See [Stage Executions — one-shot tool grants](../core/Stage-Executions#one-shot-tool-grants).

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
- [Health and Diagnostics](../operations/Health-and-Diagnostics)
