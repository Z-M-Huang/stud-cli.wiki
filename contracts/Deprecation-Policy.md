# Deprecation Policy

How a contract surface is deprecated and removed. The policy applies uniformly to core and to per-category contracts.

> `contractVersion`: **1.0.0**

---

## Principles

- **No silent removals.** Every removed surface is announced before it disappears.
- **Support horizon.** A deprecated surface remains functional for at least **two minor versions** of its contract before a major bump removes it.
- **Loud when used.** Core emits a load-time diagnostic for any extension that still uses a deprecated surface.
- **The Glossary preserves history.** A deprecated term stays in [Glossary](../overview/Glossary) with a "Deprecated in X.Y; use Z." line — the wiki never silently drops a term.

---

## The three stages

```mermaid
flowchart LR
    Live[live] --> Dep[deprecated]
    Dep --> Rem[removed]
    Dep -.-> Live
```

### Stage 1 — Live
Ordinary contract surface. No warnings.

### Stage 2 — Deprecated
The surface works and is functionally equivalent to its live behavior, **plus**:

- The contract's changelog marks it `deprecated in M.N`, with a target removal version.
- Load-time validation emits a `DeprecationWarning` diagnostic for extensions that declare or use the surface.
- Documentation flags the field or kind with a deprecation callout and a link to the replacement.
- The [Glossary](../overview/Glossary) records the deprecation.

Once live, a surface never returns from deprecation silently. A reversal must be announced as explicitly as the deprecation.

### Stage 3 — Removed
The next **major** version of the contract removes the surface. Removal is atomic — extensions speaking the old contract version still see the old surface; extensions speaking the new contract version do not.

---

## Support horizon

A surface's minimum time in "deprecated" is **two minor versions** of its contract.

| Example timeline | Contract version |
|---|---|
| Live | 1.0.0 |
| Deprecated | 1.1.0 |
| Deprecated (still functional) | 1.2.0 |
| Removed | 2.0.0 |

Shorter horizons require explicit justification in the release notes. Safety-critical bugs may remove a surface faster; drafting discomfort is not a safety-critical bug.

---

## Diagnostic shape

A load-time deprecation diagnostic carries:

| Field | Meaning |
|---|---|
| Extension identifier | `kind` + name + origin layer. |
| Surface | Field name or kind being deprecated. |
| Deprecated since | Contract version at which deprecation landed. |
| Removal target | Contract version at which removal is planned. |
| Replacement | Link to the replacement surface, if any. |

Diagnostics emit on the [event bus](../core/Event-Bus) and as `ExtensionDeprecation` records in the [Audit Trail](../operations/Audit-Trail).

---

## How a deprecation reaches the wiki

1. The contract's **changelog** appends the deprecation entry, with a replacement link.
2. The contract's affected section carries a short callout (e.g., `> Deprecated in 1.2; use `newField`.`).
3. The [Glossary](../overview/Glossary) records any renamed term.
4. Relevant flows and reference pages are updated to use the replacement, with a note pointing at the deprecation.

A deprecation that lands in code but not in the wiki is a wiki bug. The wiki is the spec — see [CLAUDE.md](../CLAUDE) rule 8.

---

## Core vs contract deprecations

| Scope | Who decides |
|---|---|
| Core version | A core surface change goes through a core-version bump per [Versioning and Compatibility](Versioning-and-Compatibility). |
| Contract version | Each per-category contract bumps independently. |

A core deprecation may coincide with a contract deprecation if the contract exposes the core surface. The policy applies to both; the versioning is independent.

---

## Migration guidance

Every deprecation ships with migration guidance on the relevant contract page: a short paragraph plus, where helpful, a before/after table comparing the deprecated and replacement usage. Migration guidance is normative — reference-extension pages link to it; they do not duplicate it.

---

## Reversing a deprecation

Rare, but possible. A surface restored from deprecation:

1. Appends a reversal entry to the contract's changelog.
2. Removes the deprecation callout.
3. Emits a `DeprecationReversed` audit record once at core start.

An extension author who cached a deprecation diagnostic and disabled a capability may need to re-enable it; the reversal is announced loudly enough to catch that.

---

## Related pages

- [Versioning and Compatibility](Versioning-and-Compatibility)
- [Validation Pipeline](Validation-Pipeline)
- [Audit Trail](../operations/Audit-Trail)
- [Glossary](../overview/Glossary)

---

## Changelog

### 1.0.0 — initial
- Deprecation Policy spec as documented above. Three-stage lifecycle (live → deprecated → removed); two-minor-version support horizon; Glossary-preserves-history rule.
