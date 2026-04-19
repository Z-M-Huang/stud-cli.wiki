# Session Lifecycle

A session is the unit of stud-cli's work. It has a well-defined sequence of states from start to close, persisted by the active [Session Store](../contracts/Session-Store).

---

## States

```mermaid
stateDiagram-v2
    [*] --> Idle : launched
    Idle --> Active : first turn
    Active --> Active : next turn
    Active --> Persisted : snapshot written
    Persisted --> Active : next turn
    Persisted --> Closed : explicit close
    Persisted --> Resumed : /resume
    Resumed --> Active : first post-resume turn
    Active --> Closed : crash / explicit close
    Closed --> [*]
```

| State | Meaning |
|---|---|
| `Idle` | The session is loaded — extensions are active, manifest is recorded, but no turn has started yet. |
| `Active` | A turn is in progress. |
| `Persisted` | The session is durable at the last snapshot. Safe to close or walk away. |
| `Resumed` | The session was reloaded from a snapshot and is re-hydrating before first turn. |
| `Closed` | The session is done. Extensions have been disposed. |

---

## Transitions

| Transition | Triggered by | Work |
|---|---|---|
| `Idle → Active` | First `RECEIVE_INPUT`, or — for an SM-driven session — the scheduler entering the entry stage's `Setup`. (The entry is a single stage; parallel fan-out never occurs at entry.) | Emit `SessionTurnStart`. |
| `Active → Active` | Next user input, or — for an SM-driven session — the scheduler entering the next sequential stage execution or the next parallel fan-out group's spawn after the previous turn's snapshot commits. | Complete the previous turn; snapshot; emit `SessionTurnStart`. |
| `Active → Persisted` | Turn completion → snapshot acknowledged by the active Session Store. **When an SM is attached, a sequential stage execution's `Exit` is a turn completion; a parallel fan-out group (siblings + optional `join`) runs as one compound turn and completes only at the last sibling's `Exit` (no join) or the `join`'s `Exit` (join declared)** — see [Stage Executions — Turn boundary and persistence](../core/Stage-Executions#turn-boundary-and-persistence). | Write state slots; emit `SessionPersisted`. |
| `Persisted → Active` | Next input (user turn, or SM-driven next stage from `Next()`). | — |
| `Persisted → Closed` | `/save-and-close`, explicit shutdown, or SIGTERM after drain. | Dispose extensions in reverse topological order. |
| `Persisted → Resumed` | `/resume <id>` or startup with a resume flag. | Load snapshot; re-hydrate extensions; validate drift. |
| `Resumed → Active` | First turn after resume. | Same as `Idle → Active` post-hydration. |
| `Active → Closed` | Crash or explicit close during a turn. | Turn is abandoned — the snapshot reflects the pre-turn state. |

---

## Idle: what has already happened

Reaching `Idle` requires:

1. [Project Root](../runtime/Project-Root) is resolved (always `<cwd>/.stud/`).
2. [Project Trust](../security/Project-Trust) is granted (prompted on first entry).
3. [Extension Discovery](../runtime/Extension-Discovery) has scanned all layers.
4. [Validation Pipeline](../contracts/Validation-Pipeline) has accepted the extension set.
5. [Dependency Resolution](../contracts/Dependency-Resolution) has produced an init order.
6. The [Extension Lifecycle](Extension-Lifecycle) manager has `init`ed and `activate`d each extension.
7. The [Session Manifest](Session-Manifest) has been recorded.
8. The active [Session Store](../contracts/Session-Store) has opened and accepted the manifest.

If any of the above fails with critical severity, the session never reaches `Idle`.

---

## Active: what bounds a turn

A turn runs the stages documented in [Message Loop](Message-Loop). Turn boundaries are the snapshot anchors, and crash recovery is specified once in [Persistence and Recovery](Persistence-and-Recovery).

When an SM is attached, stage executions map onto session turns under two cases:

- **Sequential stage execution** — each execution's `Setup → Init → CheckGate → Act → Assert → Exit` cycle is its own turn; `Exit` is the snapshot anchor.
- **Parallel fan-out group** — the siblings plus the optional `join` run as one **compound turn**: a single `SessionTurnStart` at fan-out spawn, a single `SessionTurnEnd` at the last sibling's `Exit` (no join) or at the `join` stage's `Exit` (join declared). Per-sibling `Exit` events do not fire session turn boundaries.

A sequential workflow of N stages therefore produces N turn boundaries; a fan-out of N siblings produces one. See [Stage Executions — Turn boundary and persistence](Stage-Executions#turn-boundary-and-persistence).

---

## Persisted: safe to walk away

A session in `Persisted` is the canonical durable state. The filesystem store flushes; remote stores acknowledge. `/resume` from a `Persisted` session is deterministic up to non-deterministic surfaces (sampling, time, compaction).

---

## Resumed: drift handling

Resume reads the manifest and state slots, then runs in this order:

1. Validates manifest drift (new extension set vs. recorded set). See [Session Resume flow](../flows/Session-Resume).
2. Hydrates extensions through their [Extension Lifecycle](Extension-Lifecycle) — `init` then `activate` — in dependency-resolved order. No state slot has been delivered yet.
3. Delivers each state slot to its owning extension (or records it as orphaned if the owner is absent).
4. Fires `attach` on the attached SM, if any. `attach` reads the SM's already-delivered state slot; it is therefore ordered after step 3. Other SM-category lifecycle phases (`init`, `activate`) still run in step 2.
5. Transitions to `Active` at first input.

Critical drift (missing attached SM, active Session Store mismatch) fails the resume. Optional drift (missing optional logger) warns and continues.

---

## Closed: shutdown order

```mermaid
flowchart LR
    Cl[close requested] --> Drain["drain in-flight<br/>work: turns,<br/>tool calls,<br/>interactions"]
    Drain --> Snap[final snapshot]
    Snap --> Deact[deactivate extensions<br/>in reverse dep order]
    Deact --> Disp[dispose extensions]
    Disp --> StoreClose[session store close]
    StoreClose --> Done[session closed]
```

A crash skips `drain` and `final snapshot`; the last acknowledged snapshot is the authoritative state. The deactivation order is the reverse of the dependency-resolved init order so dependents shut down before their dependencies. See [Extension Lifecycle](Extension-Lifecycle).

---

## Events emitted per state

| Event | When |
|---|---|
| `SessionStarted` | On reaching `Idle`. |
| `SessionTurnStart` | On entering `Active` for a turn. |
| `SessionTurnEnd` | On completing a turn before snapshot. |
| `SessionPersisted` | On `Active → Persisted`. |
| `SessionResumeStarted` | On beginning `Resumed`. |
| `SessionResumed` | On `Resumed → Active` (first post-resume turn). |
| `SessionClosed` | On reaching `Closed`. |

Events are projection only — see [Event Bus](Event-Bus).

---

## Related pages

- [Message Loop](Message-Loop)
- [Session Manifest](Session-Manifest)
- [Persistence and Recovery](Persistence-and-Recovery)
- [Session Store](../contracts/Session-Store)
- [Extension Lifecycle](Extension-Lifecycle)
- [Session Resume flow](../flows/Session-Resume)
