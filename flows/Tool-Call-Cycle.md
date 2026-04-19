# Tool Call Cycle

A single tool-call turn end-to-end, including approval, hooks, execution, and the follow-up that sends the tool result back to the LLM.

---

## Setup

- TUI interactor.
- No SM attached.
- Security mode: `ask`.
- One tool proposed by the model: `Edit`.

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant TUI as TUI / Interactor
    participant Core
    participant Hooks as pre-/post-TOOL_CALL hooks
    participant Tool as Edit
    participant Provider as Provider
    participant LLM

    User->>TUI: 'rename foo to bar in src/'
    TUI->>Core: input
    Core->>Provider: request (stage SEND_REQUEST)
    Provider-->>Core: "tool_calls = [Edit(...)]"
    Core->>Core: ToolInvocationProposed
    Core->>TUI: approval request
    TUI->>User: approve Edit in src/foo.ts?
    User-->>TUI: yes
    TUI-->>Core: approved
    Core->>Hooks: pre-TOOL_CALL (transform + guard)
    Hooks-->>Core: pass
    Core->>Tool: execute
    Tool-->>Core: "{ pathEdited, replacementCount }"
    Core->>Hooks: post-TOOL_CALL (observer + transform)
    Hooks-->>Core: pass
    Core->>Core: ToolInvocationSucceeded event
    Core->>Provider: follow-up request<br/>with tool result
    Provider-->>Core: assistant response
    Core-->>TUI: render response
```

---

## What approval covered

- SM would have run first if attached; here it's absent, so the **mode gate** (`ask`) fired the interactor request.
- Guard hooks ran after approval, **before** execute.
- In `allowlist` mode with `Edit` allowlisted, approval would have skipped the interactor.

See [Tool Approvals](../security/Tool-Approvals).

---

## What a denial would have done

A denial (by user, SM, or a guard hook):

- `ToolInvocationCancelled` emitted.
- A typed `ToolTerminal` / `UserDenied` (or `GuardDenied`) error returned to the LLM in the follow-up.
- The LLM decides how to react (give up, ask the user, propose a different tool).

See [Error Model](../core/Error-Model).

---

## Pre- vs post-tool hooks

| Hook position | Role |
|---|---|
| `pre-TOOL_CALL transform` | Normalize tool arguments (e.g., resolve relative paths). |
| `pre-TOOL_CALL guard` | Deny dangerous calls (e.g., writes under `node_modules`). |
| `post-TOOL_CALL transform` | Redact sensitive output; limit size. |
| `post-TOOL_CALL observer` | Log, audit, metric. |

See [Hooks (contract)](../contracts/Hooks), [Hook-Interception](Hook-Interception).

---

## Audit

Records emitted:

- `ToolCallApproved` with decider=`interactor`.
- `ToolInvocationStarted`.
- `ToolInvocationSucceeded`.

Correlation ID threads all three. See [Audit Trail](../operations/Audit-Trail).

---

## Follow-up request

After the tool result, core composes a **follow-up request** that includes the tool result in the message history. The provider may respond with plain text (done), more tool calls (continue), or both. The cycle repeats until the model produces a terminal turn.

---

## Related pages

- [Message Loop](../core/Message-Loop)
- [Tools (contract)](../contracts/Tools)
- [Hooks (contract)](../contracts/Hooks)
- [Tool Approvals](../security/Tool-Approvals)
- [Interaction Protocol](../core/Interaction-Protocol)
- [Hook-Interception](Hook-Interception)
- [State-Machine-Workflow](State-Machine-Workflow)
