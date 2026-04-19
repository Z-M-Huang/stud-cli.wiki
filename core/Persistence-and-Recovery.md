# Persistence and Recovery

How session state becomes durable, how it survives a crash, and how resume rebuilds a running session from it.

---

## What must persist

| Surface | Responsibility |
|---|---|
| [Session manifest](Session-Manifest) | The "what was in force" record, revised on reload. |
| Message history | User + assistant turns, tool invocations, rendered outputs. |
| Per-extension state slots | See [Extension State](../contracts/Extension-State). |
| Audit trail | See [Audit Trail](../operations/Audit-Trail). |

All four live inside the active [Session Store](../contracts/Session-Store). Exactly one Session Store is active per session; it owns both **write** and **read**.

---

## Snapshot anchors

```mermaid
flowchart LR
    T0[turn 0 start] --> Body0[turn body]
    Body0 --> End0[turn end]
    End0 --> Snap0[snapshot]
    Snap0 --> T1[turn 1 start]
    T1 --> Body1[turn body]
    Body1 --> End1[turn end]
    End1 --> Snap1[snapshot]
```

Snapshots land at **turn boundaries**, not mid-turn. A mid-turn crash loses the current turn; resume restores the pre-turn state. This is an explicit architectural simplification — finer-grained persistence per tool call would multiply store write cost without a corresponding workflow benefit.

### What counts as a turn boundary

- **Default-chat turn** (no SM attached, or SM not driving this turn): one `RECEIVE_INPUT → … → SessionTurnEnd` cycle. The turn body is whatever the message loop ran.
- **Sequential SM stage execution** (SM attached and driving): each sequential stage execution's `Exit` is a turn boundary. The stage's body, `Act` transcript, and retry attempts all live within a single turn; `Exit` is its snapshot anchor.
- **Parallel SM fan-out group** (SM attached, `Next()` returned `execution: "parallel"`): the sibling set plus the optional `join` runs as **one compound turn**. A single `SessionTurnStart` fires at fan-out spawn and a single `SessionTurnEnd` fires after the last sibling's `Exit` (no join) or the `join` stage's `Exit`. Per-sibling state-slot writes buffer and land atomically at the compound-turn snapshot in a deterministic order: sibling writes in `NextResult.stages[]` index order, then the `join`'s write last (if declared); each write replaces the slot payload, so the final write in the sequence wins. A mid-fan-out crash re-runs the entire group from the scheduler's spawn step — no partial sibling survives.

A sequential workflow of N stages produces N snapshots, one per successful `Exit`. A parallel fan-out group produces exactly one snapshot at compound-turn end, regardless of the number of siblings. See [Stage Executions — Turn boundary and persistence](Stage-Executions#turn-boundary-and-persistence).

### What survives a snapshot, and what does not

| Surface | Snapshot anchor | Persists? |
|---|---|---|
| Session message history (user turns, final assistant output, cross-turn prompts) | Turn end / stage `Exit` | Yes. |
| Per-extension state slots (including the SM's state slot) | Turn end / stage `Exit` | Yes. |
| Stage-local transcript (the `Act` messages inside one stage execution) | — | **No.** Stage-local, not written to session message history. |
| `ctx.attempts[]`, in-flight tool-call state, active `grantStageTool` tokens | — | **No.** In-memory only. |
| Audit events | Per-event (append-only) | Yes. |

A mid-`Act` crash loses the current stage's transcript and `ctx.attempts[]`; the previous stage's `Exit` snapshot is the restoration point. Crash resume re-runs the incomplete stage from `Setup`. Completed prior stages are not re-run because their outputs are in the SM's state slot. See [State Machines](../contracts/State-Machines#state-slot).

---

## Journal plus snapshot

A store may implement either:

- **Snapshot-only.** Every turn end writes a complete snapshot. Simple; costs scale with snapshot size.
- **Journal-plus-snapshot.** Events accumulate in a journal between turns; periodic snapshots compact them. Recovery replays the journal tail onto the last snapshot.

The filesystem store uses journal-plus-snapshot. Remote stores may rely on their backend's guarantees. The contract is durability at turn boundary; the mechanism is a store's choice. See [Session Store](../contracts/Session-Store).

---

## Crash consistency

```mermaid
flowchart TD
    Start[process crashes] --> Q{was last<br/>snapshot<br/>acknowledged?}
    Q -->|yes| Intact[snapshot intact]
    Q -->|no| Prev[previous snapshot in force]
    Intact --> Resume["resume: replay journal tail if any"]
    Prev --> Resume
    Resume --> Valid{manifest validates?}
    Valid -->|yes| Active[session Active]
    Valid -->|no| FailWarn[drift diagnostic;<br/>fail or warn per severity]
```

The guarantee: a session's **last acknowledged snapshot** is never lost to a crash. In-flight writes are discarded if not acknowledged.

---

## Write ordering

A snapshot writes, in order:

1. **The Session Store's own slot first.** Stores are self-referential — the store uses its slot as a bookkeeping index. Writing it first makes the rest of the snapshot discoverable on recovery.
2. **Each other extension's state slot**, in dependency-resolved order (dependents before their dependencies? reverse — **dependencies before dependents** so that on recovery, a dependent's slot references a dependency that is already present).
3. **The manifest revision**, last. The revision is the "commit" — once it lands, the snapshot is the current snapshot.

A crash between step 2 and step 3 leaves the previous revision in force; the partial state-slot writes are orphaned and ignored. A conforming store detects and cleans them.

---

## Resume

Resume is the inverse of snapshot. It runs in this order:

1. Loads the most recent committed manifest revision.
2. Checks cross-version compatibility: `coreVersion`, `activeStore`, per-extension `contractVersion`.
3. Hydrates extensions through their [Extension Lifecycle](Extension-Lifecycle) `init` → `activate` phases in dependency-resolved order. No state slots have been delivered yet; extensions that need their slot during `init`/`activate` must defer that work to the slot-delivery step.
4. Delivers each state slot to its owning extension with [Extension State](../contracts/Extension-State) drift handling.
5. Fires SM `attach` on the attached SM, if any. `attach` restores state from its now-delivered state slot; it is therefore ordered after step 4. See [State Machines § Lifecycle](../contracts/State-Machines#lifecycle).
6. Transitions the session to `Resumed`, then `Active` on first input.

See [Session Resume flow](../flows/Session-Resume) for the full sequence including drift outcomes.

---

## Retention and garbage collection

Core does **not** garbage-collect sessions. There is no automatic expiry, no background sweeper, no "sessions older than N days" policy in core.

| Concern | Owned by |
|---|---|
| When a session is removed from durable storage | The active [Session Store](../contracts/Session-Store)'s own retention policy. |
| What "removed" means (hard delete, archive, mark-as-expired) | The Session Store. |
| User-initiated cleanup | A command that calls through the Session Store's host API; the store implements it. |

A session persists **until** the user or the Session Store implementation acts on it. Saying "persists forever" would overstate the guarantee — a filesystem store eventually faces disk pressure; a remote store may implement tiering or expiry. The core promise is:

- **Durability at the turn boundary** — an acknowledged snapshot is readable until the store removes it.
- **No silent loss** — a store that removes a session emits an audit record (`SessionRemoved`) so operators can reconcile.
- **Predictable deletion surface** — every Session Store documents its retention policy on its own contract page. See [Session Store § Retention](../contracts/Session-Store) and the bundled [Filesystem session store reference](../reference-extensions/session-stores/Filesystem).

The reference filesystem store keeps every session on disk until the user removes it. Other stores (future) may choose differently; they declare the policy in their configuration.

---

## Cross-store resume is not supported

The [Session Store](../contracts/Session-Store) that wrote the session is the only store that can read it. An attempt to resume on a different store fails with a clear diagnostic. Exporting a session from one store to another is a **migration** that requires a session end and a new session — it is out of scope for v1.

Rationale: stores may implement different snapshot formats, journal formats, and state-slot serialization details. The contract promises durability, not portability.

---

## Durability and the Interaction Protocol

A user answer (approval, auth response, password) is a first-class part of the session state. Answers are:

- Emitted as audit records.
- Reflected in the session's message history where applicable.
- Never persisted as raw secrets in the manifest — a password answer lands in the env provider's scope or is used ephemerally; the manifest holds only the reference.

See [Interaction Protocol](Interaction-Protocol) and [Secrets Hygiene](../security/Secrets-Hygiene).

---

## Failure classes

| Class | What it means | Default handling |
|---|---|---|
| Write failure | The store rejected a snapshot. | Abort the turn-boundary transition; keep the session in `Active` and retry; notify the user if repeated. |
| Read failure | The store cannot deliver a snapshot. | Resume fails with a diagnostic; session does not start. |
| Drift failure | The manifest does not validate against current core/extensions. | Per severity — critical fails; optional warns. |
| Corruption | The store detects a checksum mismatch. | Resume fails; the previous snapshot (if any) may be tried; manual intervention documented. |

See [Error Model](Error-Model).

---

## Related pages

- [Session Lifecycle](Session-Lifecycle)
- [Session Manifest](Session-Manifest)
- [Session Store](../contracts/Session-Store)
- [Extension State](../contracts/Extension-State)
- [Error Model](Error-Model)
- [Audit Trail](../operations/Audit-Trail)
- [Session Resume flow](../flows/Session-Resume)
