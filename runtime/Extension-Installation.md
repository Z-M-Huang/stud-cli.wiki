# Extension Installation

How an extension arrives on disk and becomes discoverable. v1 supports **manual folder install** only — dropping a folder into a [configuration-scope layer](Configuration-Scopes#the-three-layers). There is no package manager, no shareable setup descriptor, no remote registry.

---

## v1 posture

| Mechanism | v1 status |
|---|---|
| Manual folder install (global / project) | **Supported.** |
| Replace-in-place update | **Supported.** |
| Delete-folder uninstall | **Supported.** |
| npm (or other registry) based install | **Future work.** See below. |
| Shareable setup descriptor (e.g., a JSON listing extensions to install) | **Future work.** See below. |

Extensions that ship with core — bundled extensions — are immutable at runtime and are not subject to this page. See [Configuration Scopes § The three layers](Configuration-Scopes#the-three-layers).

---

## Install

The user chooses a target layer and drops the extension's folder into the corresponding category sub-folder under that layer.

```mermaid
flowchart LR
    Src[extension folder<br/>from publisher] --> Pick{target layer?}
    Pick -->|global| G[~/.stud/&lt;category&gt;/&lt;name&gt;/]
    Pick -->|project| P[&lt;cwd&gt;/.stud/&lt;category&gt;/&lt;name&gt;/]
    G --> Discover["next session start:<br/>Extension Discovery"]
    P --> TrustCheck{project trusted?}
    TrustCheck -->|yes| Discover
    TrustCheck -->|no| Prompt[Project Trust prompt]
    Prompt -->|trusted| Discover
    Discover --> Validate[Validation Pipeline]
    Validate --> Active[registered + activated]
```

### Target layer selection

| Layer | Location | Typical use |
|---|---|---|
| Global | `~/.stud/<category>/<name>/` | User-level tools, personal hooks, shared across every project on the machine. |
| Project | `<cwd>/.stud/<category>/<name>/` | Project-specific extensions checked in alongside the repo. Subject to [Project Trust](../security/Project-Trust). |

There is no bundled-layer install path — bundled is immutable at runtime.

### Required folder contents

The wiki does not prescribe on-disk shape. What the discovery pipeline needs is covered in [Extension Discovery § Convention over configuration](Extension-Discovery#convention-over-configuration). The extension's own [contract](../contracts/Contract-Pattern) specifies what its folder must provide.

### Activation

Installing a folder does not activate the extension until the next session start (or `/reload`, for categories whose contract permits mid-session reload). See [Extension Reloading](Extension-Reloading).

---

## Update

To update an extension, **replace the folder** with the new version.

```mermaid
flowchart LR
    Old[&lt;layer&gt;/&lt;category&gt;/&lt;name&gt;/<br/>current version] --> Replace[user replaces folder]
    Replace --> New[&lt;layer&gt;/&lt;category&gt;/&lt;name&gt;/<br/>new version]
    New --> Discover[next session / reload]
    Discover --> Check{contractVersion<br/>compatible?}
    Check -->|yes| Activate[activated]
    Check -->|no| Diag[ContractVersionMismatch]
```

| Concern | Handling |
|---|---|
| In-flight state | The extension's [state slot](../contracts/Extension-State) rides across update if the `slotVersion` is compatible. Drift handling is defined at slot delivery time. |
| Contract version | If the update advances `contractVersion` beyond core's supported range, the [Validation Pipeline](../contracts/Validation-Pipeline) emits `ContractVersionMismatch`. Severity is per-category. |
| Integrity | If checksums / signatures / pins are enabled, see [Extension Integrity](../security/Extension-Integrity). A replaced folder fails checksum unless re-accepted. |
| Ordering manifest | Hooks whose order was rewritten by a manifest keep their declared position; an update does not silently re-order. |

Core does not auto-update. The user is the one who replaces the folder.

---

## Uninstall

To uninstall, **delete the folder**.

```mermaid
flowchart LR
    Loc[&lt;layer&gt;/&lt;category&gt;/&lt;name&gt;/] --> Delete[user deletes folder]
    Delete --> Next[next session / reload]
    Next --> Removed[extension not discovered]
    Removed --> Audit[DiscoveryMissing diagnostic<br/>if referenced elsewhere]
```

| Concern | Handling |
|---|---|
| Session in progress | The running session keeps the loaded extension for the remainder of the session. Removal takes effect at next discovery. |
| State slot payload | The [Session Store](../contracts/Session-Store) keeps the payload until it is GC'd per the store's retention policy; see [Persistence and Recovery](../core/Persistence-and-Recovery). Uninstalling does not erase the stored payload. |
| Pins / integrity entries | A stale pin or checksum entry emits a `PinDangling` / `ChecksumDangling` diagnostic on the next session start. The user may clear them. |
| Cross-references | Hooks that referenced the uninstalled extension's slot by name emit `SlotMissing`. |

An uninstall that leaves a pin or signature entry dangling does not block the session; diagnostics surface the dangling state. The user decides whether to clear the integrity record.

---

## Disable vs uninstall

Disabling (`disable: true` in `settings.json` — see [Extension Discovery § Enable / disable](Extension-Discovery#enable--disable)) and uninstalling look similar from the session's perspective but differ in kind:

| Action | Folder | Config | Reversibility |
|---|---|---|---|
| Disable | Stays on disk. | `settings.json` `<category>.<name>.disable: true`. | Flip the config entry. |
| Uninstall | Deleted. | Entries referencing it may become dangling. | Re-install the folder. |

Prefer `disable` when you want to temporarily remove an extension from the active set. Prefer uninstall when you want it gone.

---

## Trust interactions

| Scenario | Prompt? |
|---|---|
| Drop into `~/.stud/` (global) | No. Global scope is trusted on install-time acceptance; see [Configuration Scopes § The three layers](Configuration-Scopes#the-three-layers). |
| Drop into `<cwd>/.stud/` for the first time in that project | Yes — [Project Trust](../security/Project-Trust) prompt on next session start. |
| Drop into an already-trusted `<cwd>/.stud/` | No. The trust decision covered the project's `.stud/` surface as a whole. See [Project Trust § Re-prompt triggers](../security/Project-Trust#re-prompt-triggers). |
| Drop an executable-launching MCP server into `<cwd>/.stud/mcp.json` of a trusted project | Yes — re-prompts. See [MCP Trust](../security/MCP-Trust). |

---

## Audit

Manual install produces no audit event of its own — the file system records it, and discovery surfaces the result on the next session start. Discovery-side audit fires normally:

- `ExtensionRegistered` / `ExtensionActivated` — on the next session start.
- `ExtensionRemoved` — on the first session after the folder is deleted.
- `IntegrityChecksumMismatch`, `ContractVersionMismatch`, `PinDangling` — as applicable.

See [Audit Trail](../operations/Audit-Trail) and [Extension Discovery § Discovery diagnostics](Extension-Discovery#discovery-diagnostics).

---

## Future work

### Registry-based install

A future release may support `stud-cli install <package>` against a package registry. When it ships, installation becomes an action core itself takes — which means:

- The registry lookup and download are new trust boundaries.
- The registry URL becomes configuration; shadowing by a project-scope config is a supply-chain concern.
- Integrity controls (checksums, signatures) become load-bearing rather than opt-in.

No implementation shape is specified here. See [Extension Integrity](../security/Extension-Integrity) for the controls that will carry the weight.

### Shareable setup descriptor

A future release may support a shareable JSON descriptor that lists a set of extensions and config to install. This is convenient for team standardization; it is also a supply-chain amplifier. A single descriptor pulled from a URL can land many extensions — expanding the blast radius of a single trust decision.

When descriptor-based install ships, it must:

- Run the same [Project Trust](../security/Project-Trust) prompt on the set, not per-extension.
- Respect [Extension Integrity](../security/Extension-Integrity) for every listed extension.
- Refuse to pull any extension that does not pass pin / signature checks when those controls are enabled.

Until those gates exist, setup descriptors are out of v1 scope.

---

## Related pages

- [Configuration Scopes](Configuration-Scopes) — layers and merge rules.
- [Extension Discovery](Extension-Discovery) — how installed folders become active.
- [Extension Reloading](Extension-Reloading) — what changes mid-session vs next-session.
- [Extension Integrity](../security/Extension-Integrity) — checksums, signatures, pins.
- [Project Trust](../security/Project-Trust) — first-entry prompt for a new project.
- [MCP Trust](../security/MCP-Trust) — MCP executable-launch trust.
- [Validation Pipeline](../contracts/Validation-Pipeline) — what fails when a folder is bad.
