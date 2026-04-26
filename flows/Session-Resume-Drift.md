# Session Resume + Drift

> `contractVersion`: **1.0.0**

A resume may encounter extension drift: extensions that were present when the session was persisted may now be missing, replaced, or failing. In v1, the governing rule is simple: **if core conversation continuation still works, resume continues and drifted extensions are silently absent.**

---

## Setup

- Session `S` was previously persisted.
- The user runs `stud-cli --continue`.
- One or more extensions referenced by the previous runtime are now missing, incompatible, or fail on activation.

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    participant CLI as "stud-cli --continue"
    participant Core
    participant Store as Session Store
    participant Ext as drifting extension

    CLI->>Store: load latest persisted session
    Store-->>Core: manifest + messages + state refs
    Core->>Core: restore messages + mode + projectRoot
    Core->>Ext: init / activate / attach
    Ext-->>Core: missing or failure
    Core->>Core: mark extension silently absent
    Core-->>CLI: resume succeeds
```

---

## Normative rule (Q-2)

Missing or failing extensions on resume are silently absent (warn-and-continue). That includes:

- Missing optional tools, hooks, context providers, loggers, or other non-core extensions.
- Extensions that throw during init/activate while replaying a resume.
- The attached SM itself, if it can no longer be found.
- An attached SM that is found but fails during `attach`.

What must still succeed:

- Restoring message history.
- Restoring the persisted mode.
- Restoring the persisted project root.
- Continuing the conversation from the restored state.

### SM `smState` shape drift is the SM author's responsibility

The persisted `smState` slot may carry a shape from an older SM version. **SM backward compatibility across `smState` shape drift is the SM author's responsibility, not core's.** Core delivers the slot to the SM unmodified; the SM decides whether to:

- Migrate the shape forward and continue.
- Reject the slot (fail `attach`) — in which case the SM is silently absent and the conversation continues without it.
- Best-effort reconstruct from a partial slot.

Core does not interpret `smState` shape; a shape mismatch reported by the SM does not abort resume of the conversation — it aborts only the SM's own continuation. The SM author chooses the migration / rejection / partial-reconstruct policy and signals it via the SM's `attach` outcome.

---

## What still fails resume

Resume still fails when the persisted core cannot be trusted or decoded:

- The active Session Store is not the store that wrote the session — `Session.ResumeMismatch` (invariant #4).
- The snapshot or manifest is unreadable/corrupt.
- Required persisted core fields are missing.

Those are persistence failures, not extension-drift failures. Cross-store mismatch is the only hard guard that runs before the manifest load.

---

## Why silence is intentional

The goal of `--continue` is continuity first. A session with missing optional extensions is more useful than a session that refuses to reopen even though its message history is intact. Silence here means no hard stop on the core path; diagnostics may still be recorded for audit or debugging.

---

## Related pages

- [Session Resume](Session-Resume)
- [Session Manifest](../core/Session-Manifest)
- [Persistence and Recovery](../core/Persistence-and-Recovery)
- [Session Lifecycle](../core/Session-Lifecycle)

---

## Changelog

### 1.0.0 — initial

- Drift-handling rule: missing or failing extensions on resume are silently absent; the persisted core (`messages`, `smState`, `mode`, `projectRoot`) must still load.
- SM `smState` shape drift is the SM author's responsibility: core delivers the slot unmodified; SM decides migrate / reject / partial-reconstruct; a shape mismatch aborts only the SM's own continuation, not the conversation.
- Cross-store mismatch (`Session.ResumeMismatch`) is the sole hard guard that runs before manifest load.
- Warn-and-continue for all other extension drift (missing optional extensions, failed init/activate, missing or failing attached SM).
