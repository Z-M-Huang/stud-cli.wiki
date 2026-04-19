# Session Manifest

The **manifest** is a structured record of what a session is made of: which extensions loaded, from which scope, at which version, under which config. It is written at session start and **revised** on reload.

The manifest is the source of truth for resume, audit, drift detection, and "what was in force when."

---

## Shape

```mermaid
classDiagram
    class SessionManifest {
        manifestVersion : int
        sessionId : UUID
        createdAt : Instant
        coreVersion : SemVer
        activeStore : StoreRef
        revisions : List~Revision~
    }
    class Revision {
        revisionId : int
        createdAt : Instant
        cause : string
        extensions : List~ExtensionEntry~
        attachedSM : ExtId
        currentProvider : ProviderRef
        currentModel : ModelRef
        securityMode : "ask" | "yolo" | "allowlist"
        allowlist : List~ToolName~
        stateSlots : Map~ExtId, SlotMeta~
    }
    class ExtensionEntry {
        extId : ExtId
        kind : Category
        name : string
        origin : "bundled" | "global" | "project"
        version : SemVer
        contractVersion : SemVer
        configHash : string
        disabled : bool
    }
    class SlotMeta {
        extId : ExtId
        slotVersion : SemVer
        reference : OpaqueRef
    }
    SessionManifest --> Revision
    Revision --> ExtensionEntry
    Revision --> SlotMeta
```

---

## What is recorded

### Top-level

| Field | Type | Required | Default | Purpose |
|---|---|---|---|---|
| `manifestVersion` | int | Yes | `1` | Schema version; gates forward/backward compat. See [Forward and backward compatibility](#forward-and-backward-compatibility). |
| `sessionId` | UUID | Yes | — | Globally unique; used by the Session Store and audit. |
| `createdAt` | ISO 8601 timestamp | Yes | — | First revision's wall-clock time. |
| `coreVersion` | SemVer string | Yes | — | The core version that wrote the manifest. Resume compares against current. |
| `activeStore` | `StoreRef` | Yes | — | The Session Store that owns this session. Cross-store resume is not supported. |
| `revisions` | `Revision[]` | Yes | `[]` | Append-only list. Initial `revisionId = 0`. |

### `Revision`

| Field | Type | Required | Default | Purpose |
|---|---|---|---|---|
| `revisionId` | int | Yes | — | Monotonic; starts at 0 on session start, increments on reload. |
| `createdAt` | ISO 8601 timestamp | Yes | — | Time the revision was written. |
| `cause` | string | Yes | `""` | Free text: `"session start"`, `"reload at 2026-04-17T12:04"`, `"/sm attach ralph"`. |
| `extensions` | `ExtensionEntry[]` | Yes | `[]` | Per-revision extension set. |
| `attachedSM` | `ExtId \| null` | Yes | `null` | Which SM is attached, or none. |
| `currentProvider` | `ProviderRef` | Yes | — | The current provider for composing requests. |
| `currentModel` | `ModelRef` | Yes | — | The current model choice. |
| `securityMode` | `"ask" \| "yolo" \| "allowlist"` | Yes | — | **Fixed for the session lifetime.** A revision that would change the mode is rejected. |
| `allowlist` | `ToolName[]` | When `securityMode: "allowlist"` | `[]` | Scoped to tool flat-names. |
| `stateSlots` | `map<ExtId, SlotMeta>` | Yes | `{}` | Per-extension slot metadata. **References only; never resolved content.** |

### `ExtensionEntry`

| Field | Type | Required | Default | Purpose |
|---|---|---|---|---|
| `extId` | `ExtId` | Yes | — | Stable identifier in this session. |
| `kind` | extension category | Yes | — | One of the nine [extension categories](../overview/Extensibility-Boundary). |
| `name` | string | Yes | — | Category-scoped extension name. |
| `origin` | `"bundled" \| "global" \| "project"` | Yes | — | Layer the extension was discovered in. |
| `version` | SemVer string | Yes | — | The extension's own version. |
| `contractVersion` | SemVer string | Yes | — | The contract version the extension targets. |
| `configHash` | string | Yes | — | Hash of the effective merged config. Drift detection compares against this. |
| `disabled` | bool | No | `false` | True when a layer set `disable: true`. The entry still appears for auditability; see [Extension Discovery § Enable / disable](../runtime/Extension-Discovery#enable--disable). |

### `SlotMeta`

| Field | Type | Required | Default | Purpose |
|---|---|---|---|---|
| `extId` | `ExtId` | Yes | — | Owning extension. |
| `slotVersion` | SemVer string | Yes | — | The slot's shape version. Drift is handled at state-slot delivery time. |
| `reference` | `OpaqueRef` | Yes | — | Opaque handle the Session Store uses to locate the payload. **Never a secret.** |

---

## Revisions, not mutation

Every reload appends a new revision. The previous revision's record is **preserved**. This is how audit reconstructs "what was in force for turn N" — each turn references the revision it ran under.

```mermaid
flowchart LR
    R0[revision 0<br/>session start] --> R1[revision 1<br/>reload at T1]
    R1 --> R2[revision 2<br/>/sm attach at T2]
    R2 --> R3[revision 3<br/>reload at T3]
```

A turn or event records the `revisionId` it ran under. Tool invocations and SM decisions reference the same revision. Audit queries that ask "which extension produced this output" resolve against the correct revision even after many reloads.

---

## Origin layer tracking

Every extension's record includes its **origin layer** (`bundled`, `global`, `project`). Layering decisions are reproducible from the manifest alone:

- `/tools` shows each tool with its origin.
- Audit events reference origin when a bundled tool was shadowed by a project tool.
- Resume drift checks against origin.

See [Configuration Scopes](../runtime/Configuration-Scopes) and the `Scope-Layering` flow.

---

## Safety-critical invariants

These repeat across the wiki because a reader may land on this page cold:

- **Session manifest never stores resolved secrets.** Only references (e.g., `${env.OPENAI_API_KEY}`). Resolution happens through the [Env Provider](Env-Provider) at use time, not at snapshot time. See [Secrets Hygiene](../security/Secrets-Hygiene) and [LLM Context Isolation](../security/LLM-Context-Isolation).
- **Single active Session Store per session.** Resume uses the same store that wrote the session. Cross-store resume is not supported. See [Session Store](../contracts/Session-Store).
- **Security mode is session-fixed.** The manifest records the mode at session start. A reload that would change the mode is rejected; the mode is reread on full session restart only.

---

## Forward and backward compatibility

Session manifests outlive single core releases: a user who pauses a session on core 1.4 and resumes on core 1.5 must not lose their work. The rules:

| Direction | Rule |
|---|---|
| **Forward** (older manifest read by newer core) | Tolerated. Unknown fields are ignored; missing optional fields take their documented default. A missing required field is a resume failure. |
| **Backward** (newer manifest read by older core) | **Best-effort.** An older core ignores unknown fields it does not understand. If the newer manifest relies on a field that older core would need to enforce an invariant on, that's why `manifestVersion` exists — older core refuses a manifest whose `manifestVersion` exceeds what it understands. |

### Additive-only schema changes

Schema changes within a major `manifestVersion` are **additive only**:

- New optional fields — permitted. Older core ignores; newer core populates.
- Widened enums (new allowed value) — permitted only if a fallback exists on older core. Otherwise bump `manifestVersion`.
- Removed fields — **prohibited** within a major version. Bump `manifestVersion` instead.
- Renamed fields — **prohibited** within a major version. Bump `manifestVersion`.
- Tightened types or constraints — **prohibited** within a major version.

### `manifestVersion` bumps

A `manifestVersion` bump is a deliberate, user-visible event. On encountering a manifest whose `manifestVersion` exceeds the reading core's support:

- Resume refuses with a `ManifestVersionUnsupported` error naming both the manifest's version and the core's highest supported version.
- The user is advised to upgrade core, or to continue on the original session's core version.
- No silent migration of newer manifests to older cores.

On encountering a manifest whose `manifestVersion` is older than current:

- Resume proceeds; the manifest is read with the older schema in mind.
- The first written revision after resume **upgrades** the manifest in place to the current `manifestVersion` — writing the new shape, populating new fields with their documented defaults.
- The previous revision remains preserved in the `revisions` list; upgrade is not a rewrite of prior revisions.

### Unknown-field handling

Unknown fields on **read**: ignored. Core logs a `ManifestUnknownField` diagnostic with the field name and layer (top-level, per-revision, per-extension-entry). Diagnostics are informational; resume still proceeds.

Unknown fields on **write**: never. Core writes only the shape documented for its current `manifestVersion`.

---

## Resume and the manifest

The full resume order — including `init`/`activate` hydration, state-slot delivery, SM `attach`, and the `Resumed → Active` transition — is specified once in [Persistence and Recovery § Resume](Persistence-and-Recovery#resume). See also [Session Resume flow](../flows/Session-Resume).

The manifest's contribution to resume is the compatibility-and-drift check that runs before hydration:

1. Load the most recent committed revision.
2. Compare `coreVersion` — refuse on major mismatch; warn on minor mismatch.
3. Compare `activeStore` — refuse if it does not match the store reading the manifest.
4. Compare the extension set:
   - Missing critical extension → fail resume.
   - Missing optional extension → warn; continue.
   - New extension present → record as a new revision after resume.
   - `contractVersion` drift → delegate compatibility check to the [Validation Pipeline](../contracts/Validation-Pipeline) (per-category severity).
   - `slotVersion` drift → delegate slot migration to [Extension State](../contracts/Extension-State) drift handling (runs at state-slot delivery time).

Only after these checks pass does core hydrate extensions, deliver state slots, fire SM `attach`, and transition the session to `Resumed`.

---

## Audit uses the manifest

Every audit record references a `(sessionId, revisionId)` pair. Operators querying "who shadowed the `bash` tool during turn 42 of session X" get a deterministic answer by:

1. Finding turn 42's `revisionId`.
2. Reading the extension list for that revision.
3. Inspecting the origin layer of the `bash` tool.

See [Audit Trail](../operations/Audit-Trail).

---

## Not in the manifest

- **Resolved secrets.** Never.
- **Message content.** Message history is a separate persistence surface owned by the active Session Store, indexed by session ID.
- **Per-extension state slot payloads.** Payloads live in their own persistence surface; the manifest records only metadata (slot version, reference).
- **LLM sampling results or tokens.** Those are outputs, not manifest.
- **SM stage executions.** A [stage execution](Stage-Executions) runs inside the orchestrator session under the current manifest revision; it produces no manifest entry of its own. What survives a crash is whatever the attached SM wrote to its state slot during `Exit`.

---

## Related pages

- [Session Lifecycle](Session-Lifecycle)
- [Persistence and Recovery](Persistence-and-Recovery)
- [Session Store](../contracts/Session-Store)
- [Extension State](../contracts/Extension-State)
- [Configuration Scopes](../runtime/Configuration-Scopes)
- [Audit Trail](../operations/Audit-Trail)
- [Secrets Hygiene](../security/Secrets-Hygiene)
- [Session Resume flow](../flows/Session-Resume)
