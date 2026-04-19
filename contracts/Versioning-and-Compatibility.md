# Versioning and Compatibility

Contracts are versioned. Core is versioned. Extensions declare what they need. This page specifies how the three interact.

---

## Two version axes

| Axis | Scope | Field |
|---|---|---|
| **Core version** | The stud-cli runtime itself | `core.version` |
| **Contract version** | One category's contract | `contractVersion` per category |

An extension declares both its contract version and the range of core versions it supports.

```mermaid
classDiagram
    class Core {
        version : SemVer
        contracts : Map~Category, SemVer~
    }
    class Extension {
        kind : Category
        contractVersion : SemVer
        requiredCoreVersion : SemVerRange
    }
    Core --> Extension : loads
```

---

## Semver rules

Both core and contracts follow strict semver.

| Change | Core version | Contract version |
|---|---|---|
| Add a new event type or new optional field | Minor | Minor |
| Add a new request kind to Interaction Protocol | Minor | Minor |
| Add a new extension category | Major (category was previously impossible) | N/A |
| Rename a contract field | Major | Major |
| Change semantics of an existing field | Major | Major |
| Tighten validation (reject previously-accepted config) | Major | Major |
| Remove an event type / request kind / field | Major | Major |
| Bug fix with no behavioral change | Patch | Patch |

Adding new hook points, new model capabilities, new MCP surface types — all minor.

Removing anything — always major.

---

## Compatibility matrix

An extension loads iff **both** axes agree.

```mermaid
flowchart TD
    Start[load extension] --> CV{contractVersion<br/>compatible with<br/>core's contract for this<br/>category?}
    CV -->|no| Fail1["reject: contract mismatch"]
    CV -->|yes| RCV{core version in<br/>requiredCoreVersion<br/>range?}
    RCV -->|no| Fail2["reject: core-version mismatch"]
    RCV -->|yes| Load[proceed to config validation]
```

Core publishes a **compat matrix** per release:

| Core version | Category | Contract versions accepted |
|---|---|---|
| 1.x | Providers | `^1.0.0` |
| 1.x | Tools | `^1.0.0` |
| ... | ... | ... |

A major-bumped contract is a breaking change. The release notes list which extensions need updates.

---

## Contract version lives per category

Each per-category contract page carries:

- A current `contractVersion` line near the top.
- A `## Changelog` section at the bottom.

Example changelog layout:

```markdown
## Changelog

### 1.2.0 — 2026-03-01
- Added `streaming` capability flag (minor).

### 1.1.0 — 2025-11-15
- Added `remote` executor variant to Tools (minor).

### 1.0.0 — 2025-10-01
- Initial contract.
```

Breaking-change entries append a `### 2.0.0` heading with a migration subsection pointing at [Deprecation Policy](Deprecation-Policy).

---

## Deprecation and migration

See the full [Deprecation Policy](Deprecation-Policy). Short version:

1. A field or kind slated for removal is marked `deprecated` in the contract changelog, ideally **two minor versions before** the major bump.
2. Core emits a load-time diagnostic for any extension still using the deprecated surface.
3. At the major bump, the surface is removed.

The wiki never silently drops a term. A deprecated term stays in the [Glossary](../overview/Glossary) with a "Deprecated in 2.0; use X." line.

---

## Runtime capability compatibility

Contract version compatibility is **load-time**. There is a second axis at **session time**: [capability](../providers/Model-Capabilities) compatibility.

A `/model` or `/provider` switch that would drop a capability the session depends on fails fast — this is enforced by [Capability Negotiation](Capability-Negotiation), not by the version matrix. See [Capability Mismatch Switch flow](../flows/Capability-Mismatch-Switch).

---

## Extension upgrade paths

When an extension major-bumps its own internal version, the **contract version** it speaks may remain the same. Extension versioning is orthogonal to contract versioning:

- Extension `v1.0.0` speaks contract `v1.0`.
- Extension `v1.1.0` still speaks contract `v1.0`.
- Extension `v2.0.0` may speak contract `v1.0` or `v2.0` — the extension decides.

The session manifest records both the extension version and the contract version. A resume sees both and can warn if either drifted.

See [Session Manifest](../core/Session-Manifest) for the exact fields recorded.

---

## When a breaking change is unavoidable

Major bumps are load-bearing events. Before cutting one, the maintainers should be able to point to:

- A concrete problem the minor path could not solve.
- A migration story for existing extensions.
- The affected pages updated in this wiki.
- A release note explaining the break and the fix.

The [Deprecation Policy](Deprecation-Policy) is the full procedure.
