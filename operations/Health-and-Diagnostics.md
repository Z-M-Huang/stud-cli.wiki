# Health and Diagnostics

How extensions surface readiness, liveness, and problems to core, and how core surfaces startup and runtime diagnostics to the user and operator.

---

## Two axes

```mermaid
flowchart LR
    Health[extension health] --> Live{live?}
    Live -->|yes| Ready{ready?}
    Live -->|no| Down[marked down]
    Ready -->|yes| Green[available to route]
    Ready -->|no| Starting[registered, not yet ready]
    Diagnostics[core diagnostics] --> Validate[validation diagnostics]
    Diagnostics --> Deprecate[deprecation warnings]
    Diagnostics --> Deps[dependency diagnostics]
    Diagnostics --> Health
```

| Axis | Who emits | When |
|---|---|---|
| Extension health | The extension, through the Host API | Continuously during the session |
| Core diagnostics | Core | Load, reload, resume, runtime |

---

## Extension health

An extension reports health as typed events on the bus:

| Kind | Meaning |
|---|---|
| `HealthReady` | Registered, activated, ready to handle requests. |
| `HealthUnready` | Activated but not yet ready (warming cache, connecting to upstream, etc.). |
| `HealthDegraded` | Ready but partially functional (e.g., provider at rate limit). |
| `HealthDown` | Cannot serve requests; recovery may be in progress. |
| `HealthRecovered` | Came back up after `HealthDown`. |

Extensions **must** fire `HealthReady` before they are routed to. Core treats the registered-but-not-ready window as "do not route" for the relevant category (providers, session stores, context providers).

Health events are bus projections. The authoritative "ready to use" signal is the extension's activation returning successfully through the [Extension Lifecycle](../core/Extension-Lifecycle). Health reports refine that during the session.

---

## Startup diagnostics

Core emits diagnostics during session start before the first turn. They are also events on the bus (with `ValidationDiagnostic`, `DependencyDiagnostic`, `CapabilityDiagnostic`, etc.):

| Diagnostic | Severity |
|---|---|
| `ShapeInvalid` | Error on the affected extension; hard-fail if category is critical. |
| `ContractVersionMismatch` | Error on affected extension. |
| `CoreVersionIncompatible` | Error on affected extension. |
| `ConfigSchemaViolation` | Error. |
| `DependencyMissing` | Error. |
| `DependencyCycle` | Error; session refuses to start. |
| `CapabilityMismatchAtSessionStart` | Error. |
| `DeprecationWarning` | Warn. |
| `ProjectEnvValueLooksSecret` | Warn. |
| `MCPServerAbsolutePath` | Warn. |
| `MissingInteractor` | Warn (errors at first approval need). |

See [Validation Pipeline](../contracts/Validation-Pipeline) for the full categorization.

---

## Runtime diagnostics

After session start:

| Diagnostic | Meaning |
|---|---|
| `CapabilityMismatch` | Runtime detected a capability loss (e.g., provider dropped tool-calling). |
| `ResourceMissing` | A Context Provider's resource binding dangles. |
| `PromptMissing` | A Command's prompt dangles. |
| `SubscriberOverflow` | A subscriber queue dropped events. |
| `SuppressedError` | An extension deliberately suppressed an error. |
| `SuspectedSecretInLogStream` | A logger detected secret-shaped content from an emitter. |
| `ToolTimeout` | A tool call exceeded its declared timeout. |

---

## The `/health` command (bundled)

```
/health
```

Prints one row per loaded extension:

- Category.
- ID / name.
- Origin layer (bundled / global / project).
- Active? (`yes` / `no`).
- Current health (`ready` / `unready` / `degraded` / `down`).
- Last health change timestamp.

A second form:

```
/health verbose
```

Adds the extension's last diagnostic (if any), its dependency list, and its reload behavior.

See [Commands (contract)](../contracts/Commands), [Commands Built-ins](../reference-extensions/commands/Built-ins).

---

## The `/diagnostics` command (bundled)

```
/diagnostics
```

Lists every diagnostic emitted this session, grouped by class (validation / dependency / capability / runtime / deprecation). Supports filters by severity and class.

---

## Startup failure UX

A hard-fail at session start (e.g., missing dependency for a critical Provider) exits cleanly with:

- A printed diagnostic block enumerating the failures by extension.
- A suggested fix where known (e.g., "MCP server `linear` failed handshake; check path").
- A non-zero exit code for CI.

The session does not load partially past a hard-fail in a critical category. See [Validation Pipeline](../contracts/Validation-Pipeline).

---

## Warn-and-skip UX

A warn-and-skip diagnostic (e.g., a logger whose config is invalid) prints:

- A warning line at session start with the extension ID and reason.
- Continues session startup.
- Records a `WarningSkipped` audit entry.

The user can run `/health` to see the skipped extension's state and `/diagnostics` for the details.

---

## Observability contract

Diagnostics are first-class events on the bus. Loggers wanting alerting subscribe to `minSeverity = warn`. See [Loggers (contract)](../contracts/Loggers).

Diagnostics are **not** control flow — a subscriber reacting to a `DeprecationWarning` cannot prevent the load. Mitigation is by user / operator action, not by event-driven logic.

---

## Health and SM

An SM observing `HealthDegraded` on a provider may respond through its stage's `Assert` (fail the attempt and retry) or `Next()` (route to a repair or abort stage). The bus event is an input to the SM's workflow logic, not a command to core. See [State Machines](../contracts/State-Machines) and [SM Stage Lifecycle](../contracts/SM-Stage-Lifecycle).

---

## Related pages

- [Observability](Observability)
- [Event Bus](../core/Event-Bus)
- [Audit Trail](Audit-Trail)
- [Validation Pipeline](../contracts/Validation-Pipeline)
- [Dependency Resolution](../contracts/Dependency-Resolution)
- [Capability Negotiation](../contracts/Capability-Negotiation)
- [Extension Lifecycle](../core/Extension-Lifecycle)
- [Commands Built-ins](../reference-extensions/commands/Built-ins)
