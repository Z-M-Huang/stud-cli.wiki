# Hook Interception

A tool call with three hooks attached to its TOOL_CALL stage — one transform, one observer, one guard — showing how they collaborate.

---

## Setup

Hooks at `TOOL_CALL`:

- **pre-TOOL_CALL transform**: path-normalizer. Resolves relative paths to absolute.
- **pre-TOOL_CALL guard**: dangerous-write-blocker. Denies writes under `node_modules` or `.git`.
- **post-TOOL_CALL observer**: edit-logger. Logs every successful edit to a file.

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Core
    participant Norm as path normalizer<br/>(transform)
    participant Block as dangerous-write-blocker<br/>(guard)
    participant Edit as Edit tool
    participant Log as edit logger<br/>(observer)

    Core->>Core: "ToolInvocationProposed with { path: './src/foo.ts', ... }"
    Core->>Norm: pre-TOOL_CALL transform
    Norm-->>Core: "{ path: '/abs/.../src/foo.ts', ... }"
    Core->>Block: pre-TOOL_CALL guard
    Block-->>Core: pass (path outside node_modules)
    Core->>Edit: execute
    Edit-->>Core: "{ pathEdited, replacementCount: 3 }"
    Core->>Log: post-TOOL_CALL observer
    Log-->>Core: recorded
    Core->>Core: ToolInvocationSucceeded
```

---

## What each hook did

| Hook | Sub-kind | Effect |
|---|---|---|
| Path normalizer | `transform` | Mutated arguments in place. Subsequent hooks and the tool see the normalized path. |
| Dangerous-write-blocker | `guard` | Inspected arguments. Passed; could have denied by returning a typed reject. |
| Edit logger | `observer` | Read the tool result. Did not mutate. Could not block. |

---

## Ordering within stage × position

Order determined by the [ordering manifest](../runtime/Configuration-Scopes) of each layer. In this example, transform runs before guard (transforms prepare the arguments the guard inspects). Observers run last, after the tool.

Within a position (e.g., `pre-TOOL_CALL`), the declared sequence is deterministic. See [Hooks (contract)](../contracts/Hooks).

---

## If the guard denied

```mermaid
sequenceDiagram
    autonumber
    participant Core
    participant Block as dangerous-write-blocker<br/>(guard)
    participant Log as edit logger<br/>(observer)
    participant Provider as LLM provider

    Core->>Block: pre-TOOL_CALL guard
    Block-->>Core: "deny — path under node_modules"
    Core->>Core: ToolInvocationCancelled (GuardDenied)
    Note over Log: not called<br/>post hooks skip on pre deny
    Core->>Provider: follow-up with typed error
```

The observer is **not** called because the tool never ran. Only hooks whose position matches the lifecycle reached are invoked.

---

## When an observer must not block the stage

Some post-TOOL_CALL observation needs to happen but cannot sit in the sync path — posting to an analytics endpoint, emitting an external audit event, firing a webhook. These observers declare `firing: async`. Core schedules them on a detached task; the stage does not await. The turn continues while the observer runs in the background.

Async observers are observer-only. They carry an `asyncTimeoutMs`; core cancels them on turn cancellation or session close. Failures audit as `HookAsyncFailed` and never affect the turn. See [Hooks contract §Firing mode](../contracts/Hooks#firing-mode) for the full rules.

---

## Audit

- `ToolCallApproved` by mode / SM still fired.
- `ToolCallDenied` with `decider=guardHook` when denied.
- Observer hook's own log file is an extension-maintained artifact, not part of the audit trail.

See [Audit Trail](../operations/Audit-Trail).

---

## Related pages

- [Hooks (contract)](../contracts/Hooks)
- [Tool-Call-Cycle](Tool-Call-Cycle)
- [Hook Taxonomy](../core/Hook-Taxonomy)
- [Configuration Scopes](../runtime/Configuration-Scopes)
- [Tool Approvals](../security/Tool-Approvals)
