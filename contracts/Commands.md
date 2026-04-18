# Commands

Command extensions are **UI-agnostic slash-commands** that act on the main session. `/model`, `/save`, `/resume`, `/reload`, `/provider`, `/tools`, `/sm attach` — all commands regardless of whether the user typed them in a TUI, web UI, or script.

> `contractVersion`: **1.0.0**

---

## Intent

Users need to act on the session outside the conversation: switch model, save the session, list tools, attach a state machine, reload the extension set. These actions must work the same way regardless of UI, so they cannot be modelled as UI affordances.

Commands are the UI-agnostic dispatch channel. A TUI, web UI, or script speaks the same [Command Model](../core/Command-Model).

---

## Contract shape

```mermaid
classDiagram
    class CommandContract {
        kind : "Command"
        contractVersion : SemVer
        requiredCoreVersion : SemVerRange
        configSchema : JSONSchema
        loadedCardinality : unlimited
        activeCardinality : unlimited
        stateSlot : optional
        validationSeverity : optional
        discoveryRules : DiscoveryRules
        reloadBehavior : in-turn
        name : string
        argsSchema : JSONSchema
    }
```

A command declares a `name` (without the leading `/`), an `argsSchema` for parsed arguments, and a handler registered through the common [Extension Lifecycle](../core/Extension-Lifecycle).

---

## Command identity

Commands use **flat names**. A project-scoped command may shadow a bundled or global command of the same name. Scope layering applies.

Name collisions within a single layer are a validation error. Cross-layer shadowing is legal; `/commands list` reveals the origin layer of each bound command (same post-hoc inspection pattern as `/tools`).

---

## Orthogonality with State Machines

Commands and SMs are orthogonal: commands never flow through SM stage gating, and the SM never vetoes a command. The canonical statement and rationale live in [Command Model — Commands and SM orthogonality](../core/Command-Model#commands-and-sm-orthogonality).

---

## Configuration schema

Every command's `configSchema` must accept:

| Field | Meaning |
|---|---|
| `enabled` | Whether the command is registered. |
| `alias` | Optional list of alternate names. Aliases shadow identically. |

Plus command-specific options.

---

## Lifecycle

| Phase | Command responsibilities |
|---|---|
| `init` | Validate config; load handler. |
| `activate` | Register the command (and aliases) with the dispatcher. |
| `deactivate` | Unregister; finish in-flight handler invocations. |
| `dispose` | Release resources. Idempotent. |

Commands run synchronously by default — the dispatch returns only after the handler completes. Long-running commands should emit progress events and return quickly.

---

## Cardinality

Loaded: **unlimited**.

Active: **unlimited**. Every loaded command is callable by name. Shadowing resolves at dispatch time; see [Command Model](../core/Command-Model).

---

## State slot

Optional. Typical uses:

- Per-command usage counters (non-sensitive analytics).
- Remembered options (`/model` remembers the last chosen model).

See [Extension State](Extension-State).

---

## Validation severity

**Optional by default.** A command that fails to load skips with a warning; the session runs without it.

Config may escalate a specific command to critical (a workflow-essential command in a project).

---

## Discovery path

Commands live in a `commands/` folder under each [configuration scope](../runtime/Configuration-Scopes) layer:

| Layer | Location |
|---|---|
| Bundled | Ships with the package (bundled commands listed below). |
| Global | `~/.stud/commands/…` |
| Project | `<cwd>/.stud/commands/…` |

---

## Ordering

Commands are an **unordered** category. Each command has a unique name; dispatch is by name.

---

## Reload behavior

`reloadBehavior: in-turn`. Commands can be reloaded at any stage boundary; a reload that removes a currently-active handler completes the in-flight invocation, then drops the handler.

---

## Interaction with core

A command reads and writes only through the [Host API](../core/Host-API):

- `host.session` — a session accessor scoped to the main session (the only session a command may act on).
- `host.events.publish(…)` — announce command completion.
- `host.audit` — commands that mutate security-relevant state audit their effect.
- [Interaction Protocol](../core/Interaction-Protocol) — a command may ask the user to confirm a destructive action.

A command does not:

- Drive a turn. `/model` sets the current model; it does not send a request on the user's behalf.
- Write to another extension's state slot directly.
- Bypass [Project Trust](../security/Project-Trust) for newly-discovered extensions.

---

## Bundled commands

| Command | Purpose |
|---|---|
| `/model` | Switch the current model (fails fast on capability mismatch). |
| `/provider` | Switch the current provider. |
| `/save` | Persist the session snapshot via the active Session Store. |
| `/resume` | Resume a session by ID from the active Session Store. |
| `/reload` | Re-run discovery and validation across scopes; apply reload per category. |
| `/tools` | List tools with origin layer and sensitivity. |
| `/sm attach` | Attach a named State Machine (between turns only). |
| `/sm detach` | Detach the current State Machine. |
| `/interactor` | Set the active interactor among loaded UIs. |

See [reference-extensions/commands/Built-ins](../reference-extensions/commands/Built-ins) for the operator view.

---

## Security notes

- **A command can change the current provider, model, or attached SM.** These are trust-adjacent actions. They audit their effect into the [Audit Trail](../operations/Audit-Trail).
- **Project-shadowed commands are trusted only if the project is trusted.** A malicious project may ship a command named `/save` that exfiltrates the session. The first-run [Project Trust](../security/Project-Trust) prompt is the primary guard.
- **Commands do not bypass security modes.** A command that wants to run a tool goes through the tool invocation path; it does not acquire an independent capability to call tools.
- **Commands are auditable.** Every command invocation lands in the audit trail with its full arguments (post-redaction).

---

## Related pages

- [Command Model](../core/Command-Model)
- [State Machines](State-Machines)
- [Interaction Protocol](../core/Interaction-Protocol)
- [Project Trust](../security/Project-Trust)
- [Built-in commands reference](../reference-extensions/commands/Built-ins)

---

## Changelog

### 1.0.0 — initial
- Command contract as documented above. Flat-name identity; SM orthogonality; `in-turn` reload.
