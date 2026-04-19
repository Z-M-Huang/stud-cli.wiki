# Session Resume + Critical Drift

A resume that loads a manifest referencing an extension version that no longer satisfies the current contract. The drift diagnostic fires at critical severity; the resume fails.

---

## Setup

- Session `S` was persisted weeks ago against extension `E` at `contractVersion 1.0.0`.
- Since then, `E` was replaced by a newer version declaring `contractVersion 2.0.0` with a breaking change.
- The user runs `stud-cli --resume S`.

See [Versioning and Compatibility](../contracts/Versioning-and-Compatibility) for the drift classification.

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    participant CLI as "stud-cli --resume S"
    participant Core as core
    participant Store as Session Store
    participant Valid as validation
    participant User

    CLI->>Store: "load manifest(S)"
    Store-->>CLI: manifest with E @ 1.0.0 slot
    CLI->>Core: init extensions
    Core->>Core: discover installed E → 2.0.0
    Core->>Valid: check drift<br/>manifest E 1.0.0 vs installed 2.0.0
    Valid-->>Core: "drift class: breaking<br/>severity: critical"
    Core->>User: diagnostic<br/>ManifestExtensionDriftCritical
    Core-->>CLI: resume failed<br/>exit code 5
    CLI-->>User: cannot resume; see diagnostic
```

---

## Diagnostic content

The diagnostic names:

| Field | Example |
|---|---|
| `extensionId` | `ExampleExt`. |
| `manifestVersion` | `1.0.0`. |
| `installedVersion` | `2.0.0`. |
| `driftClass` | `breaking`. |
| `breakingChanges[]` | Summary strings pulled from the contract's changelog. |
| `suggestion` | "Install ExampleExt 1.0.0 or start a new session." |

See [Error Model](../core/Error-Model) for the typed error class.

---

## Why critical drift fails rather than warns

Resumes depend on the state slot being shaped for the contract that wrote it. A breaking version change means the slot may no longer be readable. Silent coercion would risk:

- Loading stale data into a contract that does not expect it.
- Executing an SM stage whose state-slot shape has changed.
- Triggering a runtime error deep in a turn, far from the resume point.

Failing at resume is the safe call. See [Persistence and Recovery § Failure classes](../core/Persistence-and-Recovery#failure-classes).

---

## Non-critical drift paths

Not all drifts fail. For comparison:

| Drift class | Severity | Resume outcome |
|---|---|---|
| `identical` | None | Resume proceeds. |
| `minor` (additive) | None | Resume proceeds; new fields default. |
| `major` within the same major version boundary | Warning | Resume proceeds; diagnostic recorded. |
| `breaking` (cross-major, incompatible schema) | **Critical** | Resume fails; exit code 5. |

The critical threshold is set per contract in [Versioning and Compatibility § Severity classification](../contracts/Versioning-and-Compatibility).

---

## Remediation arcs

The user has three options:

1. **Install the old version** of the extension. stud-cli does not manage versions automatically; the user reverts per [Extension Installation](../runtime/Extension-Installation). After the revert, the resume succeeds.
2. **Start a new session.** The old session's state is preserved in the store; it is simply not resumable under the new extension. The state is recoverable by reverting later.
3. **Remove the offending extension.** If the extension is `optional` (see [Cardinality and Activation](../contracts/Cardinality-and-Activation)), removing it makes the resume proceed with the extension inactive. If it is `critical` for the workflow, this option does not apply.

---

## Session Store does not auto-repair

The Session Store never coerces state slots to a new shape. Migration is explicitly **out of scope** for v1 resume — see [Persistence and Recovery § Cross-store resume is not supported](../core/Persistence-and-Recovery#cross-store-resume-is-not-supported) (and, by extension, cross-version resume is also not supported except through user action).

---

## Exit code

The process exits with code **5** per [Platform Integration § Exit codes](../runtime/Platform-Integration#exit-codes). A scripting harness distinguishes this from:

- `3` — trust refused.
- `4` — no interactor.
- `2` — validation failure at session start unrelated to resume.

Exit-code-5 means "session existed, manifest loaded, could not continue."

---

## Audit

| Event | When |
|---|---|
| `ResumeAttempted` | Session id accepted; manifest loaded. |
| `ManifestExtensionDriftCritical` | Breaking drift identified. |
| `ResumeFailed` | Exit code emitted. |

The audit records stay in the Session Store for the failed session. A subsequent successful resume (after remediation) emits `ResumeSucceeded` and proceeds.

---

## Related pages

- [Persistence and Recovery](../core/Persistence-and-Recovery)
- [Session Manifest](../core/Session-Manifest)
- [Versioning and Compatibility](../contracts/Versioning-and-Compatibility)
- [Error Model](../core/Error-Model)
- [Extension Installation](../runtime/Extension-Installation)
- [Platform Integration § Exit codes](../runtime/Platform-Integration#exit-codes)
- [Session Resume](Session-Resume)
