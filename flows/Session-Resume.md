# Session Resume

A prior session is resumed from persistent storage. The session manifest is validated against the **current** runtime and extension set; drift is surfaced fail-fast on critical categories and warn-and-skip on optional ones.

---

## Setup

- A session was previously persisted by the filesystem Session Store.
- The user runs `/resume <session-id>` (or the host invokes resume programmatically).
- Current runtime may differ from the one that wrote the session — new extension versions, new providers, removed tools.

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant TUI
    participant Core
    participant Store as active Session Store
    participant Registry as extension registry (live)

    User->>TUI: "/resume {session-id}"
    TUI->>Core: command
    Core->>Store: read manifest + history
    Store-->>Core: "manifest, history, journal?"
    Core->>Core: "validate manifest drift<br/>(compat + extension set)"
    alt critical drift
        Core-->>TUI: "fail with diagnostic"
    else only optional drift
        Core->>Core: "log warnings — continue"
        Core->>Registry: "init + activate extensions<br/>in dependency-resolved order"
        Core->>Core: "deliver each state slot<br/>to its owning extension"
        Core->>Core: "fire SM attach<br/>(reads already-delivered slot)"
        Core->>Core: "write new manifest revision;<br/>state = Resumed"
        Core-->>TUI: "resumed — awaiting first turn"
        User->>TUI: first input
        TUI->>Core: start turn
        Core->>Core: "Resumed → Active"
    end
```

The sequence mirrors the normative order specified once in [Persistence and Recovery § Resume](../core/Persistence-and-Recovery#resume): init/activate run before state-slot delivery, SM `attach` runs after state-slot delivery, and first post-resume input triggers the `Resumed → Active` transition.

---

## What "same store" means

Resume **must** use the same Session Store that wrote the session. The manifest records the store ID. If the current active Session Store ID does not match, resume fails with `StoreMismatch` and prompts the user to reconfigure.

This invariant repeats: **a session cannot be resumed by a different store**. See [Persistence and Recovery](../core/Persistence-and-Recovery), [Session Store (contract)](../contracts/Session-Store).

---

## Critical drift vs optional drift

The manifest names the extensions (by ID and version) that participated in the prior session.

| Category | If missing or downgraded | Why |
|---|---|---|
| Provider used for the last turn | Critical — fail | LLM-side state (e.g. prompt cache hints) is provider-coupled. |
| Active Session Store | Critical — fail | Only the writing store can decode its own format. |
| Attached SM | Critical — fail | SM owns transitions; missing SM means workflow state is orphaned. |
| MCP servers required by config | Critical — fail | Tools the session relied on would be absent; follow-up requests would fabricate. |
| Context Providers whose contributions are in-session | Warn — continue | Old contributions replay from history; new ones may differ. |
| Loggers | Warn — continue | Observability is defense in depth. |
| Observer hooks | Warn — continue | By contract, they do not change state. |
| Tools not invoked in the last turn | Warn — continue | Absence matters only if the LLM proposes them again. |

See [Validation Pipeline](../contracts/Validation-Pipeline) for the per-category severity rules that mirror this.

---

## Manifest revisions

On successful resume, core writes a **new manifest revision** reflecting the live extension set. The prior revision is retained for audit. Subsequent reloads and hot switches append further revisions. See [Session Manifest](../core/Session-Manifest).

---

## Fail-fast diagnostic

On critical drift, the diagnostic names:

- The missing or mismatched extension(s) by ID and version.
- The prior ID/version vs the current one.
- Whether the cause is **missing** (not installed) or **incompatible** (installed but contract version drifted).
- A next-step hint (reinstall the missing extension, pin the version, or start a fresh session).

The session does not partially activate. Either all critical deps resolve, or resume fails cleanly with no live session.

---

## Recovery after crash

Crash recovery is a special resume. Snapshot boundaries, journal handling, and the rule that a mid-turn crash loses the current turn (no partial LLM output is retained) are specified once in [Persistence and Recovery](../core/Persistence-and-Recovery). This flow uses that machinery unchanged; the drift checks above apply identically on the post-recovery manifest.

---

## Audit

- `SessionResumed` record with manifest revision diff (added / removed / version-changed extensions).
- `SessionResumeRejected` on critical drift.

Correlation ID threads the resume command, the manifest validation, the rebind, and the first turn after resume. See [Audit Trail](../operations/Audit-Trail).

---

## Related pages

- [Session Manifest](../core/Session-Manifest)
- [Persistence and Recovery](../core/Persistence-and-Recovery)
- [Session Store (contract)](../contracts/Session-Store)
- [Validation Pipeline](../contracts/Validation-Pipeline)
- [Filesystem store](../reference-extensions/session-stores/Filesystem)
