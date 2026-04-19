# Guard Deny + Reproposal

A tool call a guard hook denies. The LLM sees a typed error on the next turn and may repropose.

---

## Setup

- Session has a `TOOL_CALL/pre` guard that blocks `Bash` invocations whose `command` matches `rm -rf`.
- The LLM proposes a `Bash` call with `command: "rm -rf node_modules"` (picked up from a user request, say).
- Mode is `ask`; SM not attached. Without the guard, the user would see the mode prompt. The guard runs after the SM layer (no SM → skipped) but before the mode gate.

See [Hooks § Orthogonality with State Machines](../contracts/Hooks#orthogonality-with-state-machines) for the full precedence.

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    participant LLM as provider
    participant Core as message loop
    participant Guard as guard hook
    participant Mode as mode gate
    participant Tool as Bash tool
    participant UI as user

    LLM-->>Core: "ToolInvocationProposed<br/>{ Bash, rm -rf node_modules }"
    Core->>Guard: TOOL_CALL/pre — guard
    Guard-->>Core: "deny (reason: dangerous-delete)"
    Core->>Core: audit GuardDeny
    Note over Core,Tool: body not called<br/>post hooks skipped<br/>mode gate never consulted
    Core->>LLM: "follow-up turn<br/>tool-result: ToolCallDenied<br/>{ decider: guardHook, reason }"
    LLM-->>Core: "ToolInvocationProposed<br/>{ Bash, rm -rf node_modules/some-pkg }"
    Note over Core: narrower reproposal<br/>still denied
    Core->>Guard: TOOL_CALL/pre — guard
    Guard-->>Core: deny
    Core->>LLM: follow-up — deny
    LLM-->>Core: final text<br/>"I cannot run this under the guard policy"
    Core->>UI: render text
```

---

## What the LLM sees on the next turn

Core translates the deny into a typed tool-result visible to the LLM on its next turn, shaped like:

| Field | Value |
|---|---|
| `tool` | `Bash`. |
| `status` | `denied`. |
| `decider` | `guardHook`. |
| `extensionId` | The guard's extension id. |
| `reason` | The guard's deny reason string. |

The LLM can:

- Repropose with different arguments.
- Stop proposing the call and explain to the user.
- Ask the user for an alternative approach via text.

The LLM cannot bypass the guard by reproposing the same command — the guard is **pure** by contract (see [Hooks § Sub-kinds — guard](../contracts/Hooks#guard)). A reproposal with identical arguments gets the identical deny.

---

## What the user sees

- The mode prompt **does not** appear. The guard blocked the call before the mode gate ran.
- The UI renders the LLM's follow-up text (if any).
- An optional audit-aware UI panel may summarize "N tool calls denied this turn" from the [Audit Trail](../operations/Audit-Trail).

---

## Why the mode gate is not consulted

Precedence is specified in [Security Modes § Precedence](../security/Security-Modes) and [Hooks § Orthogonality with State Machines](../contracts/Hooks#orthogonality-with-state-machines). On a tool call with no SM attached:

```mermaid
flowchart LR
    Prop[LLM proposes tool call] -->|evaluate| Guard[guard hooks vote]
    Guard -->|deny| Blocked[blocked — audit GuardDeny]
    Guard -->|approve| Mode[mode gate]
    Mode -->|ask/yolo/allowlist outcome| Body[tool body]
```

A denied call never reaches the mode gate. This is the point: a guard is policy the user pre-decides, not a per-call interaction.

---

## Audit

| Event | Fields |
|---|---|
| `GuardDeny` | `extensionId`, `stage=TOOL_CALL`, `position=pre`, `tool`, `reason`. |
| `ToolCallDenied` | `decider=guardHook`, `extensionId`, `reason`. |
| `ToolReproposed` (optional) | On the LLM's repeat attempt. |

Silent denies are a security hazard — every deny audits.

---

## Related pages

- [Hooks (contract)](../contracts/Hooks)
- [Hook Taxonomy](../core/Hook-Taxonomy)
- [Security Modes](../security/Security-Modes)
- [Tool Approvals](../security/Tool-Approvals)
- [Guard hook (reference)](../reference-extensions/hooks/Guard-Example)
- [Tool Call Cycle](Tool-Call-Cycle)
- [Audit Trail](../operations/Audit-Trail)
