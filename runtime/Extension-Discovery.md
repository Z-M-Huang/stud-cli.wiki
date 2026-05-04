# Extension Discovery

> `contractVersion`: **1.0.0**

How core finds extensions across layers, orders them, validates them, and registers them. Discovery is **core-owned** — extensions cannot replace the loader.

---

## The flow

```mermaid
flowchart LR
    Scan[scan bundled<br/>+ global<br/>+ project] -->|discovered set| Resolve[resolve deps &<br/>layer merge]
    Resolve -->|merged set| Order[order within<br/>categories]
    Order -->|ordered set| Validate[validate shape,<br/>version, config]
    Validate -->|valid set| Register[register descriptors]
    Register -->|selected / first use| Materialize[materialize + activate runtime]
    Materialize -->|summary| Health[health report]
```

Each stage emits diagnostic events. See [Health and Diagnostics](Health-and-Diagnostics), [Validation Pipeline](Validation-Pipeline).

---

## Convention over configuration

Discovery is folder-based. Each layer has a conventional subfolder per extension category:

```
<layer>/
  providers/
  tools/
  hooks/
  ui/
  loggers/
  state-machines/
  commands/
  session-stores/
  context-providers/
```

A category folder may also contain an **ordering manifest**. For the `hooks/` category the ordering manifest is `.stud/ordering.json` at the relevant scope root (bundled, global, or project). The ordering manifest is consulted for ordered categories.

---

## Layer scan order

Layers are scanned in order:

1. **Bundled** — from the package.
2. **Global** — `~/.stud/`.
3. **Project** — `<cwd>/.stud/` (if trusted).

Scanning continues regardless of earlier-layer results — all three are always scanned. Merging happens in the next stage.

---

## Dependency and layer merge

After scan, core has a union of all discovered extensions with their origin layer. Merging applies per [Configuration Scopes](Configuration-Scopes):

- Unordered categories: name-based override, later-layer wins.
- Ordered categories: concatenation + optional ordering manifest rewrite.

Then [Dependency Resolution](Dependency-Resolution) topologically sorts based on declared `dependsOn` / `optionalCapabilities`. Conflicts (`conflictsWith`) block loading.

---

## Ordering manifest

For ordered categories (Hooks), each layer may supply an ordering manifest that rewrites the order of that category's items for that layer. Example:

- Bundled hooks at `pre-TOOL_CALL observer` load in bundled order.
- Global ordering manifest rewrites the order → global's order wins for global-provided hooks.
- Project ordering manifest rewrites the full order — **including hooks from earlier layers** — with a warning event.

A project ordering-manifest rewrite is treated as a control-plane action because it can reposition bundled or global hooks to positions that weaken security (e.g., moving a guard hook to a no-op slot). Trusting the project trusts this. See [Project Trust](Project-Trust) and [Configuration Scopes](Configuration-Scopes).

### Ordering-manifest shape

The ordering manifest for hooks is named **`.stud/ordering.json`** at each scope root (Q-5 resolution).

**On-disk shape:**

```json
{
  "hooks": {
    "<slot>": ["<extId>", ...]
  }
}
```

Where `<slot>` is a canonical hook-slot string (e.g. `"TOOL_CALL/pre"`) and the array value is the desired firing order of extension IDs for that slot.

| Field | Type | Required | Notes |
|---|---|---|---|
| `hooks` | `Record<string, string[]>` | Yes | Top-level key. v1 supports only `hooks` as an ordered subsystem. |
| `hooks["<slot>"]` | `string[]` | — | One entry per slot being rewritten. Slots not listed retain their default order. |

**Full example:**

```json
{
  "hooks": {
    "TOOL_CALL/pre": ["guard-hook", "transform-hook", "observer-hook"],
    "COMPOSE_REQUEST/post": ["context-strip-hook"]
  }
}
```

The manifest is **sparse** — only slots with a configured order need an entry. Slots absent from the manifest retain the default discovery concatenation order.

### Merge semantics

A layer's manifest governs only the **slots it declares**. Slots not declared by the manifest follow the default [per-category merge rule](Configuration-Scopes#per-category-merge-rules) (concatenation in layer order).

| Situation | Effect |
|---|---|
| Manifest at bundled layer | Fixes the bundled default order for each declared slot. |
| Manifest at global layer | Rewrites only slots it declares, across bundled + global hooks. Non-declared slots fall through to bundled defaults. |
| Manifest at project layer | Rewrites any declared slot across bundled + global + project hooks. Emits an `OrderingRewrite` warning event. **Requires project trust.** |
| Name in `order` that no layer loaded | `HookOrderDangling` diagnostic; the name is skipped. |
| Duplicate name in `order` | Shape error; layer refuses the manifest. |

A project manifest that silently reorders global or bundled hooks is the canonical example of why [Project Trust](Project-Trust) covers the project's ordering manifest as a control-plane action.

---

## Validation

Each extension passes through the [Validation Pipeline](Validation-Pipeline):

1. Shape (required fields present; types correct).
2. Contract version compatibility.
3. Core version compatibility.
4. Config schema validation (extension-specific).
5. Register.

Any failing extension is **disabled**; the session continues (Q-3 — `validationSeverity` removed). The TUI startup badge shows `N errors, M warnings` where errors is the count of disabled extensions. A navigable detail view lists each failed extension with its stage, field path, and error code. See [Validation Pipeline](Validation-Pipeline) and [Health and Diagnostics](Health-and-Diagnostics).

---

## Activation

Registration and activation are separate lifecycle steps:

- **Registered** — the startup-safe descriptor is validated and known to core. This phase may expose labels, config schemas, capabilities, discovery rules, and other metadata without constructing the heavyweight runtime implementation.
- **Materialized / Activated** — the executable runtime implementation has been loaded and its `activate()` has returned. It can now be routed to.

Activation respects **active cardinality** rules from [Cardinality and Activation](Cardinality-and-Activation):

- Providers, Tools, Commands, Hooks, Context Providers — all loaded instances activate.
- UI — unlimited subscribers, interactors, and region contributors; roles come from the UI contract.
- State Machine — one **attached** may drive the session; other loaded SMs remain available but unattached.
- Session Store — one active.

Bundled implementations may defer materialization until first use. Examples:

- Provider entries register their metadata at startup; the selected provider contract and protocol adapter materialize lazily.
- Bundled tools register descriptors at startup; heavyweight executors may materialize only when interactive session work first needs the bundled tool set.
- The default TUI's Ink renderer materializes only when an interactive session actually starts.

---

## Enable / disable

Each layer can disable an inherited extension by name (`disable: true`). Disabling happens before validation — disabled extensions are not validated, registered, or activated.

A disabled extension still appears in the session manifest with a `disabled: true` marker and its origin, for auditability.

---

## Extension state slot allocation

Each activated extension may declare a state slot per [Extension State](Extension-State). The slot is allocated during registration; its shape is defined by the extension's contract.

On resume, the allocator uses the persisted manifest to allocate slots with prior state attached where possible. Drift (an extension that declared a slot in the prior session but not in this one) is a session manifest diagnostic — see [Session Manifest](Session-Manifest).

---

## Discovery diagnostics

| Diagnostic | Meaning |
|---|---|
| `DiscoveryFolderMissing` | A category folder does not exist in a layer. Info only; not an error. |
| `DiscoveryFileUnreadable` | Permission / IO issue. Error — the extension fails to load. |
| `ShapeInvalid` | Validation-pipeline error. |
| `OrderingRewrite` | A layer's ordering manifest rewrote an inherited order. Warn. |
| `DependencyMissing` | An extension's `dependsOn` did not resolve. Error or warn per severity. |
| `DependencyCycle` | Topological sort failed. Error; session refuses to start. |

See [Health and Diagnostics](Health-and-Diagnostics).

---

## Reload vs fresh discovery

A `/reload` command re-runs discovery against the current layers (without re-prompting for trust if still valid). See [Extension Reloading](Extension-Reloading). A fresh session start re-runs discovery from scratch and may re-prompt for project trust if the project has changed in security-relevant ways.

---

## Related pages

- [Configuration Scopes](Configuration-Scopes)
- [Project Root](Project-Root)
- [Extension Reloading](Extension-Reloading)
- [Dependency Resolution](Dependency-Resolution)
- [Validation Pipeline](Validation-Pipeline)
- [Cardinality and Activation](Cardinality-and-Activation)
- [Extension Lifecycle](Extension-Lifecycle)
- [Session Manifest](Session-Manifest)
- [Health and Diagnostics](Health-and-Diagnostics)

---

## Changelog

### 1.0.0 — initial

- Discovery flow: scan bundled / global / project, dependency-resolve and merge, order within categories, validate, register, activate.
- Ordering manifest pinned to `.stud/ordering.json` at each scope root, with `{ "hooks": { "<slot>": [...] } }` shape and sparse merge semantics (only declared slots rewrite; non-declared follow default per-category merge). `OrderingRewrite` warning + `HookOrderDangling` diagnostic; lexicographic tie-break.
- Failing extensions are disabled and the session continues; TUI startup badge counter is `N errors, M warnings`.
