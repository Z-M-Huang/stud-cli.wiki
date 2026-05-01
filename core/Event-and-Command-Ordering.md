# Event and Command Ordering

> `contractVersion`: **1.0.1**

How the event bus and command dispatcher preserve deterministic ordering inside a single session.

---

## Two surfaces, distinct jobs

| Surface                        | Direction                       | Job                                            |
| ------------------------------ | ------------------------------- | ---------------------------------------------- |
| [Event Bus](Event-Bus)         | Core → subscribers              | Projection: subscribers observe what happened. |
| [Command Model](Command-Model) | UI / script / interactor → core | Control: commands request stateful action.     |

Events describe; commands decide. Event subscribers are not an authority path for control decisions.

---

## Event delivery guarantees

**Single-threaded per session.** One `emit` delivers synchronously on the session's event bus. The bus does not start the next subscriber until the current subscriber returns.

**Registration order.** Named subscribers receive an event in the order they were registered. `onAny` subscribers are delivered after named subscribers, also in registration order.

**Snapshot before delivery.** The subscriber arrays are snapshotted at the start of an emit. Unsubscribing during delivery does not skip a later subscriber for the in-flight event.

**Suppressed handler failures.** A throwing subscriber produces a `SuppressedError` observation and delivery continues to the remaining subscribers. Subscriber failure does not reorder the event stream.

**Monotonic turn anchor.** Cross-stream observations are anchored to monotonic turn timestamps. Wall-clock time can be recorded for diagnostics but is not an ordering input.

---

## Command ordering guarantees

Commands dispatched via any UI are serialized FIFO per session. If `/a` and `/b` arrive in that order, `/b` does not start until `/a` completes, even when they are submitted in overlapping windows.

Within a command handler, events may be emitted. Those event observations keep their monotonic turn timestamp and are delivered through the same single-threaded event bus. Commands themselves do not interleave with other commands in the same session.

### `/params` turn-safety

`/params` mutates the session-runtime params bag without bumping the per-turn `revisionId`. It is **`turn-safe`** with one exception:

- **Refused while an SM stage is mid-`Act`.** The dispatcher rejects `/params` with a `CommandRefused` outcome (and a `StageActive` reason code) when an attached State Machine has a stage in its `Act` step. The override would otherwise change the request shape mid-stage, which would fight the stage's declared `allowedTools` / `completionSchema` boundaries.
- Allowed at the orchestrator session level (between turns) and between stages (after a stage's `Exit` and before the next stage's `Setup`).

The mutation lands in session-runtime state and is visible to the next turn's request. It is not persisted to the [session manifest](Session-Manifest); resume re-applies `defaultParams` only. See [contracts/Commands § /params mutation profile](Commands#params-mutation-profile) and [Provider Params](Provider-Params).

---

## Non-guarantees

- No ordering guarantee exists across different sessions; sessions have independent buses and dispatchers.
- Event timing is not authoritative control flow. Extensions must use commands, the interaction protocol, state-machine steps, or guard hooks for decisions.
- Wall-clock timestamps are not deterministic ordering anchors.

---

## Related pages

- [Event Bus](Event-Bus)
- [Command Model](Command-Model)
- [Interaction Protocol](Interaction-Protocol)
- [Execution Model](Execution-Model)
- [Determinism and Ordering](Determinism-and-Ordering)
- [Provider Params](Provider-Params) — `/params` and `--param` audit shape.

---

## Changelog

### 1.0.0 — initial

- Two surfaces, distinct jobs: event bus (projection, lossy, single-threaded per session); command dispatcher (control, FIFO per session).
- Event delivery: registration order; snapshot before delivery; suppressed handler failures via `SuppressedError`; monotonic turn anchor.
- Command ordering: serialized FIFO per session; commands do not interleave; events emitted within a command handler keep monotonic turn timestamps.
- Non-guarantees: no cross-session ordering; event timing is not authoritative; wall-clock timestamps are not deterministic ordering anchors.

### 1.0.1 — `/params` turn-safety

- New "`/params` turn-safety" subsection: `/params` is `turn-safe` and does not bump the per-turn `revisionId`, but is **refused while an SM stage is mid-`Act`** with a `CommandRefused` outcome (reason code `StageActive`).
- Allowed at the orchestrator session level (between turns) and between stages (after a stage's `Exit` and before the next stage's `Setup`).
- Mutations land in session-runtime state and are visible to the next turn's request; not persisted to the manifest. See [contracts/Commands § /params mutation profile](Commands#params-mutation-profile).
