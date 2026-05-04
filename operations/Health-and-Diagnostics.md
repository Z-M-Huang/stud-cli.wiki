# Health and Diagnostics

> `contractVersion`: **1.1.0**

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

Health events are bus projections. The authoritative "ready to use" signal is the extension's activation returning successfully through the [Extension Lifecycle](Extension-Lifecycle). Health reports refine that during the session.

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

See [Validation Pipeline](Validation-Pipeline) for the full categorization.

---

## Runtime diagnostics

After session start:

| Diagnostic | Meaning |
|---|---|
| `CapabilityMismatch` | Runtime detected a capability loss (e.g., provider dropped tool-calling). The `paramsAffected` field enumerates session [provider params](Provider-Params) that will not apply on the destination model after a `/model`/`/provider` switch — see [Capability Negotiation § Diagnostic shape](Capability-Negotiation#diagnostic-shape). |
| `ResourceMissing` | A Context Provider's resource binding dangles. |
| `PromptMissing` | A Command's prompt dangles. |
| `SubscriberOverflow` | A subscriber queue dropped events. |
| `SuppressedError` | An extension deliberately suppressed an error. |
| `SuspectedSecretInLogStream` | A logger detected secret-shaped content from an emitter. |
| `ToolTimeout` | A tool call exceeded its declared timeout. |
| `ParamUnsupportedOnActive` | A configured [provider params](Provider-Params) value cannot apply on the active model. Two flavors: load-time "declared model may reject" (informational, grouped) and active-model (louder, surfaced on `/model`/`/provider` switch). |
| `ParamForbiddenKey` | A `defaultParams` (or runtime override) key matches a credential-shaped name (`apiKey`, `authorization`, `bearer`, `x-api-key`, `authorizationToken`, etc.) at any depth in the params tree. Hard validation failure per [Validation Pipeline § Provider-Params sub-checks](Validation-Pipeline#provider-params-sub-checks-provider-category-only). |
| `ParamSecretValue` | A `defaultParams` value matches a [Secrets Hygiene](Secrets-Hygiene) secret-shape pattern. Hard validation failure. |
| `ParamWireShape` | A `defaultParams` key uses wire snake_case (e.g., `reasoning_effort`, `output_config.effort`) instead of the canonical AI SDK camelCase form. Diagnostic names the camelCase equivalent. Hard validation failure. |
| `ParamUnknown` | A `defaultParams` key is neither in the [common bucket](Provider-Params#common-bucket-curated-subset) nor declared by the active adapter's `configSchema`. Hard validation failure. |
| `ParamReserved` | A `defaultParams` key is reserved by another contract (cache identity, second system-prompt surfaces, agent-skills, etc.). Hard validation failure; diagnostic names the owning contract. |
| `ParamCrossFieldInvalid` | A `defaultParams` value is internally consistent but invalid relative to another field (e.g., legacy Anthropic `thinking.budgetTokens > maxOutputTokens`; Gemini `thinkingBudget` outside the model-specific range). Hard validation failure (or wire-time rejection where model metadata is not load-time available). |
| `ParamsChanged` | A `/params` or `--param` mutation landed; payload is a redacted delta (path + shape-marker, never raw value). Emitted by the [Command Model § Mutation events](Command-Model#mutation-events). |
| `RuntimeParamsNotResumed` | Resume detected non-persisted `/params` / `--param` overrides in the prior audit trail; resume re-applied `defaultParams` only. Diagnostic enumerates the affected param paths so the user can re-issue them. See [Session Resume](Session-Resume). |
| `ManifestSizeBudgetExceeded` | The persisted [session manifest](Session-Manifest) exceeded its size threshold either before save or before resume hydration. Recommends forced compaction. Common when Anthropic `sendReasoning: true` accumulates deep thinking history. |
| `ReasoningProviderPortabilityWarning` | A `/provider` switch happened with reasoning blocks present in the manifest; the destination adapter strips or normalizes the blocks per its rules. See [Capability Mismatch Switch flow](Capability-Mismatch-Switch). |
| `DoubleCompactionConfigured` | Validation detected core compaction adjacent to Anthropic provider-native `contextManagement` on the same provider entry. Precedence is core compaction wins. See [Compaction and Memory](Compaction-and-Memory). |
| `CompactionReasoningDowngraded` | Core compaction summarized reasoning content as ordinary text. The summary is **not** repackaged as a provider-native thinking block. Surfaces fidelity loss. |
| `CompactionDoubleRan` | Both core compaction and Anthropic `contextManagement` ran on the same turn boundary. Manifest reflects core compaction's view; observability event surfaces potential cost spikes. |
| `ContinuationLimitExceeded` | The assistant exhausted the configured continuation-round budget for one turn. Earlier tool calls may already have completed successfully; the failure is the absence of another provider continuation, not retroactive tool failure. Default-chat uses `settings.json.runtime.continuation.maxIterations` (default `50`). |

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

See [Commands (contract)](Commands), [Bundled commands](Bundled).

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

The session does not load partially past a hard-fail in a critical category. See [Validation Pipeline](Validation-Pipeline).

---

## Warn-and-skip UX

A warn-and-skip diagnostic (e.g., a logger whose config is invalid) prints:

- A warning line at session start with the extension ID and reason.
- Continues session startup.
- Records a `WarningSkipped` audit entry.

The user can run `/health` to see the skipped extension's state and `/diagnostics` for the details.

---

## Observability contract

Diagnostics are first-class events on the bus. Loggers wanting alerting subscribe to `minSeverity = warn`. See [Loggers (contract)](Loggers).

Diagnostics are **not** control flow — a subscriber reacting to a `DeprecationWarning` cannot prevent the load. Mitigation is by user / operator action, not by event-driven logic.

---

## Health and SM

An SM observing `HealthDegraded` on a provider may respond through its stage's `Assert` (fail the attempt and retry) or `Next()` (route to a repair or abort stage). The bus event is an input to the SM's workflow logic, not a command to core. See [State Machines](State-Machines) and [SM Stage Lifecycle](SM-Stage-Lifecycle).

---

## Related pages

- [Observability](Observability)
- [Event Bus](Event-Bus)
- [Audit Trail](Audit-Trail)
- [Validation Pipeline](Validation-Pipeline)
- [Dependency Resolution](Dependency-Resolution)
- [Capability Negotiation](Capability-Negotiation)
- [Extension Lifecycle](Extension-Lifecycle)
- [Bundled commands](Bundled)
- [Provider Params](Provider-Params) — diagnostic taxonomy for `defaultParams` validation.

---

## Changelog

### 1.0.0 — initial

- Two axes: extension health (continuous; reported by extensions through the Host API) and core diagnostics (load / reload / resume / runtime).
- Health kinds: `HealthReady`, `HealthUnready`, `HealthDegraded`, `HealthDown`, `HealthRecovered`. Bundled commands `/health` and `/diagnostics` surface the projection.
- Startup-failure UX: hard-fail in critical category exits cleanly with diagnostic block and non-zero exit code; warn-and-skip continues startup with `WarningSkipped` audit entry.

### 1.1.0 — provider-params diagnostic taxonomy

- Runtime diagnostics table extended with the [provider-params](Provider-Params) diagnostic family: `ParamUnsupportedOnActive`, `ParamForbiddenKey`, `ParamSecretValue`, `ParamWireShape`, `ParamUnknown`, `ParamReserved`, `ParamCrossFieldInvalid`, plus the runtime-side `ParamsChanged`, `RuntimeParamsNotResumed`, `ManifestSizeBudgetExceeded`, `ReasoningProviderPortabilityWarning`, `DoubleCompactionConfigured`, `CompactionReasoningDowngraded`, `CompactionDoubleRan`.
- The `CapabilityMismatch` row gains a pointer to the new `paramsAffected` field documented in [Capability Negotiation § Diagnostic shape](Capability-Negotiation#diagnostic-shape).
- No removal of pre-existing diagnostics or change to the two-axis split.
