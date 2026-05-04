# Extension Lifecycle

Every extension passes through a fixed sequence. Core's Extension Lifecycle manager orchestrates it, handles reload safety, and drains on shutdown.

Terminology from [Glossary](Glossary): `loaded`, `active`, `attached`.

---

## States

```mermaid
stateDiagram-v2
    [*] --> Discovered: found by scan
    Discovered --> Validated: validation pipeline pass
    Discovered --> Failed: pipeline fail
    Validated --> Inited: init()
    Inited --> Active: activate()
    Active --> Deactivated: deactivate()
    Deactivated --> Disposed: dispose()
    Deactivated --> Active: re-activate (hot reload)
    Active --> Failed: runtime error (critical)
    Failed --> Disposed: dispose
    Disposed --> [*]
```

| State | Meaning |
|---|---|
| `Discovered` | Found during [discovery](Extension-Discovery). |
| `Validated` | Passed shape, contract-version, core-version, config-schema checks. See [Validation Pipeline](Validation-Pipeline). |
| `Inited` | The executable runtime instance was materialized and `init()` succeeded. Host API context is available. No session work yet. |
| `Active` | `activate()` succeeded. Participating in the session. |
| `Deactivated` | `deactivate()` succeeded. Holds state but is not participating. Can be re-activated (e.g., after a reload). |
| `Disposed` | `dispose()` ran. All resources released. Terminal. |
| `Failed` | Validation, init, or runtime failure. For `critical` categories, session fails. For `optional`, the extension is skipped; session continues. |

---

## Transitions

### `init`

Called once per executable runtime instance after validation and materialization. Receives the Host API context. Should:

- Wire up internal state.
- Read own config from `host.config.readOwn()`.
- Prepare for activation.

Should **not**:
- Open network connections (defer to `activate`).
- Publish events (the event bus is available but session is not yet active).
- Request interactions (no interactor is bound yet).

### Descriptor registration vs runtime materialization

Validation and registration may operate on a **startup-safe descriptor** instead of the full runtime implementation. This keeps cheap startup paths cheap:

- Providers can expose labels, `configSchema`, defaults, and capability claims without loading SDK-backed protocol adapters.
- Tools can expose names, descriptions, approval metadata, and argument schemas without loading every executor.
- UIs can expose the fact that a renderer exists without constructing the renderer at process boot.

Materialization is the point where the real executable implementation is loaded and enters the `init -> activate` part of the lifecycle.

### `activate`

Called after init. Marks the materialized runtime as participating in session work. Now:

- Subscriptions take effect.
- Tools/Providers/Stores register their active entries.
- Hooks attach to their stages.
- SM (if attached) starts gating.

### `deactivate`

Called when the extension must step out of session work but retain state. Triggers:

- Hot reload that affects this extension.
- Manual `/disable <extension>` command.
- Session close preceding `dispose`.

> **SM attachment handover does not fire `deactivate`.** `/sm attach <new>` fires `detach` on the prev-attached SM and `attach` on the new one; both SMs remain `active` across the swap. See [State Machines § Lifecycle](State-Machines#lifecycle) and [Cardinality and Activation § "Attached" vs "active"](Cardinality-and-Activation#attached-vs-active).

The extension should:
- Drain in-flight work using cancellation tokens.
- Stop consuming events, answering interactions, or participating in stages.
- **Not** discard state — dispose handles that.

### `dispose`

Terminal. Called at session close, on unrecoverable error, or after deactivate when the extension is being unloaded.

The extension should:
- Flush any buffered output (especially loggers).
- Close network connections (providers, MCP clients).
- Release file handles (session stores).
- Clear its state slot cache if appropriate.

Dispose is idempotent. Calling dispose on a disposed extension is a no-op.

---

## Cardinality and activation

The **loaded** set is fixed at session start (modulo reloads). The **active** set depends on category rules and user selection.

| Category | Loaded | Active | Activation trigger |
|---|---|---|---|
| Providers | many | many | config enables |
| Tools | many | many | config enables |
| Hooks | many | many (by stage) | config enables |
| UI subscribers | many | many | config enables |
| UI interactors | many | many | config enables |
| UI region contributors | many | many | config enables |
| Loggers | many | many | config enables |
| State Machines | many | **one attached** | user selection or config |
| Commands | many | many | registered on activate |
| Session Stores | many | **one** | config selects |
| Context Providers | many | many | config enables |

See [Cardinality and Activation](Cardinality-and-Activation) for the precise contract.

---

## Reload safety

Reload is a deliberate `deactivate → validate (re-read) → init → activate` cycle on one or more extensions at a stage boundary.

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Core
    participant Ext as Target extension

    User->>Core: /reload
    Core->>Core: wait for stage boundary
    Core->>Ext: deactivate
    Core->>Core: re-validate (new config)
    Core->>Ext: init
    Core->>Ext: activate
    Core->>Core: revise session manifest
```

Some categories cannot hot-reload:

| Category | Reload in session? | Rationale |
|---|---|---|
| Providers | **No** mid-turn; yes between turns | Capability drift must be re-negotiated |
| State Machines | **No** mid-turn | SM holds turn-critical state |
| Session Stores | **No** | One active; changing store mid-session would lose data |
| UI interactors | Yes between interactions | Interactor-capable UIs can be added, removed, or reloaded when no request is in flight |
| Hooks, Loggers, Context Providers, Commands, UI subscribers, UI region contributors, Tools | Yes at stage boundary | No turn-critical state |

See [Extension Reloading](Extension-Reloading) for the full table and the `revisionId` bump rules.

---

## Shutdown draining

At session close core walks the lifecycle in reverse dependency order:

1. Deny new requests into the extension set.
2. Wait for in-flight turns and interactions to complete (bounded — long work receives a cancellation token).
3. Deactivate active extensions (loggers last so others can still log during deactivation).
4. Dispose all extensions.
5. Close the active session store (last).

Shutdown has a timeout; exceeding it moves to hard-close (dispose without drain) and logs an audit event.

---

## Error posture

| Where it fails | Behavior |
|---|---|
| Validation | See [Validation Pipeline](Validation-Pipeline) — hard-fail or warn-skip by category |
| `init` | Same severity as validation for that category |
| `activate` | Same severity; failed extension is skipped for optional categories, session fails for critical |
| Runtime (after activate) | Critical extension crash → session fails; optional extension crash → extension marked `Failed`, an audit event fires, session continues |
| `deactivate` or `dispose` | Logged, audit event, continue — cannot stop shutdown |

An extension that fails its own `dispose` is not re-attempted; leaks are surfaced in [Health and Diagnostics](Health-and-Diagnostics).

---

## Where the lifecycle shows up

| Page | What it references |
|---|---|
| [Extension Reloading](Extension-Reloading) | Which categories can/cannot reload in-session |
| [Concurrency and Cancellation](Concurrency-and-Cancellation) | Cancellation tokens during deactivate and dispose |
| [integrations/MCP](MCP) | MCP server startup aligns with `activate`; cleanup on `dispose` |
| [contracts/Loggers](Loggers) | Flush on deactivate; drain on dispose |
| [contracts/UI](UI) | Interactor detach on deactivate |
| [contracts/Providers](Providers) | Connection shutdown on deactivate |
| [contracts/Session-Store](Session-Store) | Final fsync / commit on dispose |
