# Validation Pipeline

The load-time checks every extension passes through before it becomes `Loaded`. This is the gate between [discovery](../runtime/Extension-Discovery) and the [Extension Lifecycle](../core/Extension-Lifecycle).

> `contractVersion`: **1.0.0**

---

## Stages

```mermaid
flowchart LR
    Disc[Discovered] --> Shape[shape check] --> CV[contractVersion<br/>compat] --> RCV[core-version<br/>compat] --> Config[config-schema<br/>validation] --> Register[register]
    Shape -. reject .-> Fail
    CV -. reject .-> Fail
    RCV -. reject .-> Fail
    Config -. reject .-> Fail
    Fail[validation failed]
```

### 1. Shape check

Does the extension declare a `kind`, `contractVersion`, `requiredCoreVersion`, lifecycle functions, and `configSchema`? Is the declaration itself well-formed?

Failures here mean the extension is structurally invalid. Severity: **always fatal for this extension** regardless of category.

### 2. `contractVersion` compatibility

Does `contractVersion` fall inside the range of versions core accepts for this category? See [Versioning and Compatibility](Versioning-and-Compatibility).

Failures: severity follows the category's `validationSeverity`.

### 3. Core version compatibility

Is the current core version inside the extension's `requiredCoreVersion` range? Failures: same as above.

### 4. Config-schema validation

Core validates the extension's config block against the contract's `configSchema`. Type mismatches, missing required fields, out-of-range values, unknown keys (in strict mode) — all surface here with field paths.

Failures: same as above.

### 5. Register

The extension becomes `Loaded`. It is known to core, queued for `init`, and appears in the [session manifest](../core/Session-Manifest) with its origin layer.

---

## Severity

Two levels:

| Severity | On validation failure | Default for |
|---|---|---|
| **critical** | Session does not start (hard-fail) | Providers, active Session Store, attached State Machine, MCP servers required by config, Context Providers feeding critical hooks |
| **optional** | Extension skipped with a warning; session continues | Loggers, observer-only Hooks, non-critical Commands |

Each per-category contract documents its default severity and the per-config overrides allowed. Config can escalate an optional extension to critical (rare but useful for workflow-essential tools); config can never escalate a core-critical category's failure to optional.

Reference:

| Category | Default severity |
|---|---|
| Providers | critical (if referenced) |
| Tools | critical only if the config declares them required |
| Hooks | critical for guard hooks attached to critical stages; optional otherwise |
| UI subscriber | optional |
| UI interactor | critical if selected as the active interactor |
| Loggers | optional |
| State Machines | critical only for the attached SM; loaded-only SMs are optional |
| Commands | optional by default |
| Session Store | **always critical** for the active store |
| Context Providers | critical if declared as feeding a critical stage |

See each contract's page for the precise rule.

---

## Diagnostics

Every validation failure produces a structured diagnostic carrying:

- Extension identifier (`kind` + name + origin layer).
- Failing stage (shape / contract-version / core-version / config-schema).
- Field path (for config failures).
- Expected vs actual.
- Severity actually applied.

Diagnostics emit on the [event bus](../core/Event-Bus) as `ValidationDiagnostic` events (projection) and in the [audit trail](../operations/Audit-Trail) as `ExtensionValidationResult` records (durable). See [Health and Diagnostics](../operations/Health-and-Diagnostics) for how operators read them.

---

## Ordering

Validation runs **per extension**, not as a bulk operation. Order within a category is the [Extension Discovery](../runtime/Extension-Discovery) order (bundled → global → project, with overrides resolved per [Configuration Scopes](../runtime/Configuration-Scopes)).

Validation does **not** run [Dependency Resolution](Dependency-Resolution). Dependencies are resolved after validation passes, before `init`. A validated-but-unresolvable extension (depends on an unavailable extension) is reported as a dependency diagnostic, not a validation diagnostic.

---

## Reload

A reload re-runs validation for the affected extensions. See [Extension Reloading](../runtime/Extension-Reloading). A re-validation failure at reload has the same severity as the initial load — critical failures abort the reload and keep the previous extension set active; optional failures swap in the new set minus the failing extension.

---

## What validation does not do

- **Does not run the extension.** `init` is after register. Runtime errors are not validation errors.
- **Does not check capability compatibility** between providers and session expectations — that is [Capability Negotiation](Capability-Negotiation), and it runs at session start and on `/model` or `/provider` switches.
- **Does not run secret-scanners.** Validation rejects config that embeds obvious credentials (a loud warning) but does not scan for all forms; [Secrets Hygiene](../security/Secrets-Hygiene) is the policy.
- **Does not sandbox.** v1 is in-process; see [Extension Isolation](../security/Extension-Isolation).
- **Does not warn on tool name shadowing.** Flat-name tools can shadow by design; `/tools` inspection is the post-hoc check. See [Tool Approvals](../security/Tool-Approvals).

---

## Relationship to other pages

- [Contract Pattern](Contract-Pattern) — source of `configSchema`, `validationSeverity`, `contractVersion`, `requiredCoreVersion`.
- [Versioning and Compatibility](Versioning-and-Compatibility) — version compat rules.
- [Configuration Scopes](../runtime/Configuration-Scopes) — which config is read and from which layer.
- [Extension Discovery](../runtime/Extension-Discovery) — ordering of candidates.
- [Extension Lifecycle](../core/Extension-Lifecycle) — what happens after register.
- [Audit Trail](../operations/Audit-Trail) — durable record of validation outcomes.

---

## Changelog

### 1.0.0 — initial
- Validation Pipeline spec as documented above. Five stages (shape → contractVersion → core-version → configSchema → register); validationSeverity outcomes; relationship to downstream lifecycle.
