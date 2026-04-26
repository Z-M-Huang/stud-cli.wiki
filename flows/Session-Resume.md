# Session Resume

> `contractVersion`: **1.0.0**

A prior session is resumed from persistent storage through the startup `--continue` flag. The persisted manifest is validated against the current runtime only for the invariants that must hold for core continuation; extension drift outside that core is tolerated.

---

## Setup

- A session was previously persisted by the active Session Store.
- The user runs `stud-cli --continue`.
- Current runtime may differ from the one that wrote the session — new extension versions, removed tools, absent SM implementations.

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    participant CLI as "stud-cli --continue"
    participant Core
    participant Store as active Session Store
    participant Registry as extension registry (live)

    CLI->>Core: parse argv
    Core->>Store: read latest manifest + history
    Store-->>Core: persisted session payload
    Core->>Core: validate same-store invariant
    Core->>Core: restore messages + mode + projectRoot
    Core->>Registry: init + activate live extensions
    Core->>Core: deliver available state slots
    Core->>Core: attempt SM attach if smState exists
    Core->>Core: silently skip missing/failing extensions
    Core-->>CLI: resumed session ready
```

---

## What resume restores in v1

Resume loads the **slim manifest** unconditionally — the four authoritative fields:

- `messages` — full conversation history.
- `smState` — attached-SM reference and state-slot handle (or `null` when no SM is attached).
- `mode` — session-fixed security mode.
- `projectRoot` — canonical absolute path.

These are the only required manifest-backed fields in the slim v1 shape. The transition only blocks on the four-field parse; nothing else.

SM state slots are delivered to the SM **before the first post-resume turn** when an SM is being re-attached. The slot delivery happens after `init` / `activate` for the attached SM and before the loop transitions from `Resumed` to `Active`.

---

## Drift policy (Q-2)

Resume is intentionally biased toward conversation continuity. The cross-store invariant runs **before** the manifest load; everything else is warn-and-continue.

| Drift | Outcome |
|---|---|
| Active Session Store differs from the writing store | Fail resume with `Session.ResumeMismatch` (invariant #4). |
| Message history unreadable | Fail resume. |
| Optional extension missing | Silently absent; warn-and-continue. |
| Optional extension activate/init failure | Silently absent; warn-and-continue. |
| Attached SM missing | Skip SM; continue. |
| Attached SM attach failure | Skip SM; continue. |

Core resume is therefore defined as: **the slim manifest's four fields load and the conversation can continue**. Missing extension behavior is secondary and must not block that core path. The cross-store mismatch is the only hard guard that runs before the four-field load.

---

## User-visible result

On success, the resumed session is ready for the next turn. If prior extensions are absent, the conversation still continues from the restored message history; those missing extensions simply do not participate going forward.

---

## Related pages

- [Session Manifest](../core/Session-Manifest)
- [Persistence and Recovery](../core/Persistence-and-Recovery)
- [Session Lifecycle](../core/Session-Lifecycle)
- [Session Resume + Critical Drift](Session-Resume-Drift)

---

## Changelog

### 1.0.0 — initial

- Resume flow: validate same-store, load slim manifest (`messages`, `smState`, `mode`, `projectRoot`), restore session-fixed fields, re-hydrate extensions, transition to `Resumed → Active`.
- Cross-store mismatch fails with `Session.ResumeMismatch` (invariant #4) before the manifest load; all other drift is warn-and-continue.
- SM state-slot delivery happens before the first post-resume turn.
