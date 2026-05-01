# Validation Pipeline

The load-time checks every extension passes through before it becomes `Loaded`. This is the gate between [discovery](Extension-Discovery) and the [Extension Lifecycle](Extension-Lifecycle).

> `contractVersion`: **1.1.0**

---

## Stages

```mermaid
flowchart LR
    Disc[Discovered] -->|next| Shape[shape check]
    Shape -->|ok| CV[contractVersion<br/>compat]
    CV -->|ok| RCV[core-version<br/>compat]
    RCV -->|ok| Config[config-schema<br/>validation]
    Config -->|ok| Register[register]
    Shape -. fail .-> Fail
    CV -. fail .-> Fail
    RCV -. fail .-> Fail
    Config -. fail .-> Fail
    Fail[disabled]
```

Validation runs in this exact order for each discovered extension:

1. `shape`
2. `contractVersion`
3. `requiredCoreVersion`
4. `configSchema`
5. `register`

A stage failure stops validation for that extension, records a structured diagnostic, and disables that extension. Validation failures do not abort session startup.

### 1. Shape check

Core verifies that the discovered manifest is structurally well-formed for validation purposes: required manifest fields exist, string fields are non-empty, and contract-provided validation inputs are usable.

Failures here disable the extension with stage `shape` and a manifest field path when available.

### 2. `contractVersion` compatibility

Core verifies that the extension's `contractVersion` is compatible with the current contract version.

Failures disable the extension with stage `contractVersion` and path `/contractVersion`.

### 3. `requiredCoreVersion` compatibility

Core verifies that the running core version satisfies the extension's declared `requiredCoreVersion` range.

Failures disable the extension with stage `requiredCoreVersion` and path `/requiredCoreVersion`.

### 4. `configSchema` validation

Core compiles the contract's `configSchema` and validates the extension's config block against it. Failures report the failing JSON Pointer into the config block or schema-adjacent manifest field when available.

If the pipeline itself cannot run — for example, the contract ships an invalid schema that cannot be compiled — core throws `Validation/InternalPipelineFailure`. Extension-caused validation failures never throw.

#### Provider-Params sub-checks (Provider category only)

When a Provider entry's `defaultParams` is present, an additional set of checks runs as part of `configSchema` validation, in this order:

1. **Forbidden keys** — any key matching credential-shaped names at any depth in the params tree (`apiKey`, `api_key`, `authorization`, `bearer`, `x-api-key`, `authorizationToken`, or other credential-shaped HTTP header names) fails with `ParamForbiddenKey`.
2. **Forbidden values** — values matching the [Secrets Hygiene](Secrets-Hygiene) secret-shape patterns fail with `ParamSecretValue`.
3. **Wire-shape rejection** — wire snake_case keys (e.g., `reasoning_effort`, `output_config.effort`, `thinking_config.thinking_budget`) fail with `ParamWireShape`. The diagnostic names the AI SDK camelCase equivalent the active adapter expects. The single accepted shape is the AI SDK `providerOptions.<vendor>` form per the package tuple pinned in [Provider Params](Provider-Params).
4. **Schema** — every key must be listed in either the [Provider Params common bucket](Provider-Params#common-bucket-curated-subset) or the active adapter's `configSchema`. Unknown keys fail with `ParamUnknown`.
5. **Reserved keys** — keys reserved by another contract (cache identity, second system-prompt surfaces, agent-skills, etc.) fail with `ParamReserved`, naming the owning contract.
6. **Cross-field constraints** — adapter-specific (e.g., legacy Anthropic `thinking.budgetTokens < maxOutputTokens`; Gemini `thinkingBudget` within model range) fail with `ParamCrossFieldInvalid`.

The first six checks are hard failures. A seventh check is a **warning**, not an error:

7. **Capability-mismatch surfacing** — values that pass the above but cannot apply on at least one model in the entry's `models[]` emit `ParamUnsupportedOnActive`. Two flavors:
   - **Load-time "declared model may reject"** — informational; emitted once per entry per offending param path; grouped in the validation outcome registrar.
   - **Active-model diagnostic** — emitted both at validation time and on `/model`/`/provider` switch; appears as `paramsAffected` in the [Capability Negotiation](Capability-Negotiation) diagnostic on switch.

A separate validation surface runs at session start when both core compaction and provider-native context management are configured on the same provider entry: `DoubleCompactionConfigured`. Documented on [Compaction and Memory](Compaction-and-Memory). Precedence is core compaction wins.

### 5. Register

A fully validated extension is registered into the loaded set, becomes eligible for downstream dependency resolution and lifecycle work, and is surfaced via [Extension Discovery](Extension-Discovery), `/tools` / `/providers` / `/health`, and the event stream with its origin layer. The slim [session manifest](Session-Manifest) does not persist the loaded set or origin layers.

---

## Failure semantics (Q-3)

There is no per-extension severity. Any extension that fails any validation stage is **disabled** and omitted from the loaded set. The session continues. The session **never fails to start** because of a failing extension.

The TUI startup surface is the pure projection consumed at session start. It exposes `{ loadedCount, disabledCount, warnings, disabled }`, where `loadedCount` is the number of successfully registered extensions and `disabledCount` is the number of disabled validation outcomes. The `warnings` list contains registered-but-warned entries and fallback-backed failures; the `disabled` list contains every disabled extension diagnostic for navigable detail.

### TUI startup counter

The TUI renders the counter at session start as: `N warnings, M errors`. Operators (and headless audit) navigate into a detail view that lists every failed extension with the failing stage and field path. The counter is read-only projection over the startup outcome registrar; no validation state is mutated by the surface.

Severity is derived from outcome semantics:

- **error** — the extension is disabled and no already-valid lower-layer replacement remains active.
- **warning** — a project-scope override failed validation, was disabled, and a matching global extension stayed active as fallback.

Every discovered extension still yields exactly one validation outcome.

### Project-scope override fallback

Project-scope overrides are validated before they replace a global extension.

When a project-scope extension fails validation:

1. The project override is recorded as a disabled validation outcome.
2. If a matching global extension has already validated successfully, the global extension remains in the loaded set.
3. The failure is counted as a `warning`, not an `error`, because session behavior falls back to the previously valid global extension.
4. If no matching global extension exists, the project extension is simply disabled and the failure counts as an `error`.

This is override-then-fallback, not replace-then-fail.

---

## Diagnostics

Every validation failure produces a structured diagnostic carrying:

- extension identifier (`id` + origin layer)
- extension kind/category
- failing stage (`shape` / `contractVersion` / `requiredCoreVersion` / `configSchema` / `register`)
- severity (`warning` or `error`)
- field path as a JSON Pointer when available
- message describing the failure
- fallback metadata when a project-scope extension falls back to a global or bundled predecessor

These diagnostics are published to the process-local startup outcome registrar consumed by the TUI startup surface. Operators can inspect counts and per-extension details via diagnostics surfaces such as `/health`. A startup detail row renders as `<scope>/<id> (<kind>): <stage> — <message>`.

---

## Ordering

Validation runs **per extension**, not as a bulk pass. Candidate order is the [Extension Discovery](Extension-Discovery) order: bundled → global → project.

That ordering matters for override fallback: a project override can only fall back to a matching global extension that already validated earlier in discovery order.

Validation does not resolve dependencies. Dependency resolution runs after validation against the loaded set only.

---

## Reload

A reload re-runs validation for the affected extensions. The same disabled-with-fallback semantics apply: a newly failing candidate is disabled, and a still-valid lower-layer extension remains active when available.

---

## What validation does not do

- **Does not run the extension.** `init` is after register.
- **Does not perform dependency resolution.** That is a later pipeline step.
- **Does not perform capability negotiation.** That is covered by [Capability Negotiation](Capability-Negotiation).
- **Does not sandbox execution.** See the runtime security model.

---

## Relationship to other pages

- [Contract Pattern](Contract-Pattern)
- [Versioning and Compatibility](Versioning-and-Compatibility)
- [Configuration Scopes](Configuration-Scopes)
- [Extension Discovery](Extension-Discovery)
- [Extension Lifecycle](Extension-Lifecycle)
- [Health and Diagnostics](Health-and-Diagnostics)

---

## Changelog

### 1.0.0 — initial

- Five-stage pipeline: `shape` → `contractVersion` → `requiredCoreVersion` → `configSchema` → `register`.
- No per-extension `validationSeverity` field. Required-by-shape categories (Providers, SessionStore) hard-fail at zero loaded; everything else continues. Failed extensions are disabled; the session **never fails to start** because of a failing extension.
- Project-scope override fallback: validate project override first; if the override fails, retain the previously valid global extension and surface as `warning`, not `error`.
- TUI startup outcome registrar with counter rendering `N warnings, M errors` and a navigable detail view; startup surface shape `{ loadedCount, disabledCount, warnings, disabled }` is a read-only projection over the registrar.

### 1.1.0 — Provider-Params sub-checks

- `configSchema` validation gains a Provider-Params sub-pipeline: `ParamForbiddenKey`, `ParamSecretValue`, `ParamWireShape`, `ParamUnknown`, `ParamReserved`, `ParamCrossFieldInvalid` (hard failures, in that order); `ParamUnsupportedOnActive` (warning, two flavors: load-time grouped vs active-model louder).
- New `DoubleCompactionConfigured` warning emitted when a provider entry configures core compaction adjacent to a provider-native context-management surface (Anthropic `contextManagement`); precedence is core compaction wins.
- No removal or renaming of pre-existing diagnostics; pre-existing extensions continue to validate the same way. The new sub-checks are additive on Provider entries with `defaultParams` set.
