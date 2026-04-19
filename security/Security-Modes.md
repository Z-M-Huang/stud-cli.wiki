# Security Modes

Core-level gate for tool calls. Three modes — `ask`, `yolo`, `allowlist`. Mode is **fixed for the session lifetime**; there is no runtime switch. Security modes gate the work plane (tool calls) only; they are not a general extension sandbox.

---

## The three modes

| Mode | Behavior | Typical use |
|---|---|---|
| `ask` | Prompt the interactor for every tool call. | Interactive development, shared machines. |
| `yolo` | No prompt. Tools run as proposed. Recommended only inside a container. | Headless automation, CI, contained environments. |
| `allowlist` | Named tools run freely; others prompt. | Routine workflows with trusted subset. |

**Default: `ask`.**

---

## Mode is session-fixed

The mode is chosen at session start from `settings.json` (global or project) or a CLI flag. It does not change at runtime.

**Why:** changing the mode mid-session is a trust event. If the user wants different behavior, they start a new session. This keeps the security posture of a running session auditable and deterministic. A "mid-session switch to yolo" path would be the exact thing a prompt-injection attack would want.

See [CLAUDE.md](../CLAUDE) rule in the Never list: **Do not imply runtime mode switching exists.**

---

## Precedence: SM first, then mode

```mermaid
flowchart TD
    Proposed[tool call proposed] --> SM{SM attached?}
    SM -->|no| Mode{mode?}
    SM -->|yes| Envelope{"in allowedTools or<br/>matching grant token?"}
    Envelope -->|yes| Run[tool runs]
    Envelope -->|no| Grant[core auto-issues<br/>grantStageTool]
    Grant -->|approve| Run
    Grant -->|deny / defer / no interactor| Block[tool blocked]
    Mode -->|yolo| Run
    Mode -->|ask| Prompt[interactor prompts]
    Mode -->|allowlist + name match| Run
    Mode -->|allowlist + no match| Prompt
    Prompt -->|approve| Run
    Prompt -->|deny| Block
```

**The precedence rule (safety-critical invariant, repeated across pages):**

- **SM runs first on gated tool calls.**
- **SM-approve (call is in `allowedTools` or consumes a matching grant token) → tool runs in any mode. The mode gate is bypassed; guard hooks still run.**
- **SM-deny (out of envelope, no matching token, and the auto-issued `grantStageTool` returned `deny`/`defer` or no interactor was available) → tool blocked in any mode.**
- **No SM attached → mode gate applies.**

The SM has authority over the turn; mode is the default policy when no SM is attached. When an SM is attached, the mode gate does **not** see out-of-envelope proposals — they route through `grantStageTool`, not through `ask` / `yolo` / `allowlist`.

The attached SM's approval posture is its current stage's `allowedTools` plus any active one-shot [`grantStageTool`](../core/Interaction-Protocol#grantstagetool) grant. There is no per-call stage-author callback and no "defer" verdict the SM emits per proposal. The detailed stage-level mechanism lives in [State Machines](../contracts/State-Machines#precedence-invariants); this page does not restate it.

---

## `ask` mode

Every tool call triggers an interactor prompt with:

- Tool name and origin (bundled / global / project).
- Arguments (sensitive-argument fields shown by reference, not value, where the tool contract supports this).
- The sensitivity tier (read / mutate / network / shell).

If no interactor is attached and no SM is answering, the session errors at the first approval need. See [Headless and Interactor](../runtime/Headless-and-Interactor).

Parallel tool-call approvals are **serialized** through the interactor in tool-call order. The user sees one prompt at a time. See [Tool Approvals](Tool-Approvals).

---

## `yolo` mode

No interactor prompt. Tools run as proposed after any SM decision.

**Important caveats:**

- `yolo` is a work-plane gate only. It does **not** turn off the SM. A deny from SM still blocks.
- `yolo` is not a sandbox. See [Sandboxing](Sandboxing) — run in a container if you are running in yolo with an untrusted codebase or model.
- Every tool call still audits. `yolo` does not reduce audit output; it suppresses the human-in-the-loop prompt.

---

## `allowlist` mode

A named list of tools runs freely; everything else behaves like `ask`.

- Entries match by **flat tool name** (no origin prefix). This is a deliberate tradeoff — see [Tools (contract)](../contracts/Tools).
- Project-scope tool shadowing can change which tool a name refers to. The primary guard is [Project Trust](Project-Trust); `/tools` reveals the origin.
- Allowlist lives in `settings.json` under `securityMode.allowlist`.

---

## Where the mode comes from

```mermaid
flowchart LR
    CLI[CLI --mode flag] --> Chosen[chosen mode]
    ProjSet[project settings.json<br/>securityMode] --> Chosen
    GlobSet[global settings.json<br/>securityMode] --> Chosen
    Default["default: ask"] --> Chosen
```

Resolution order (highest wins):

1. CLI flag at session start.
2. Project `settings.json`.
3. Global `settings.json`.
4. Default `ask`.

The resolved mode is recorded in the session manifest. See [Session Manifest](../core/Session-Manifest).

---

## What modes do not gate

Security modes gate tool calls. They do not gate:

- Provider API calls (the LLM request itself).
- Event bus traffic.
- Extension lifecycle (init/activate/deactivate/dispose).
- File reads done outside the tool contract (by extensions directly through their trusted runtime).
- Network I/O done outside the tool contract.

This is a direct consequence of [Extension Isolation](Extension-Isolation) — v1 extensions are trusted, so the work-plane gate is a user-consent surface, not a capability boundary.

---

## Interaction with SMs and Context Providers

- **SMs** — see the precedence diagram; SM is authoritative over mode. The attached SM's per-stage `allowedTools` defines the coarse policy; per-call argument-sensitive policy belongs in guard hooks (see below). The SM contract and hook contract are orthogonal surfaces, specified in [State Machines](../contracts/State-Machines#sm-authority-vs-hook-authority).
- **Context Providers** — mode has no direct effect on context assembly. A Context Provider that wants to contribute a resource whose read is `network`-sensitive must handle that via its own capability flags; the mode gate doesn't stop a Context Provider from calling the network.
- **Hooks** — `guard` sub-kind hooks can block a tool call independently of mode. A guard hook denying a tool call results in the same outcome as a mode-gate deny (blocked, audited, surfaced to the SM).

---

## Audit

Every approval decision audits:

- `ToolCallApproved` — `decider`: `sm` (in `allowedTools` or grant-token match), `mode` (yolo), `allowlist`, or `interactor` (via `ask` / `allowlist`-miss when no SM is attached).
- `ToolCallDenied` — `decider`: `interactor` (user denied), `mode` (mode-gate block), `headless` (no interactor), or `guardHook` (guard-deny). `grantStageTool` denials also populate `grantProposalId`. See [Tool Approvals — Denial shapes](Tool-Approvals#denial-shapes) for the full code / decider mapping.
- `ToolCallModeInvoked` — records which gate produced the decision. Only emitted when the mode gate actually ran (no attached SM).

See [Audit Trail](../operations/Audit-Trail).

---

## Related pages

- [Tool Approvals](Tool-Approvals)
- [State Machines](../contracts/State-Machines)
- [Headless and Interactor](../runtime/Headless-and-Interactor)
- [Sandboxing](Sandboxing)
- [Tools (contract)](../contracts/Tools)
- [Hooks (contract)](../contracts/Hooks)
- [Session Manifest](../core/Session-Manifest)
- [Audit Trail](../operations/Audit-Trail)
