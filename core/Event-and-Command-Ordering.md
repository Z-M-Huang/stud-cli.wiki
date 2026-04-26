# Event and Command Ordering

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

Commands dispatched via the interactor are serialized FIFO per session. If `/a` and `/b` arrive in that order, `/b` does not start until `/a` completes, even when they are submitted in overlapping windows.

Within a command handler, events may be emitted. Those event observations keep their monotonic turn timestamp and are delivered through the same single-threaded event bus. Commands themselves do not interleave with other commands in the same session.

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
- [Determinism and Ordering](../runtime/Determinism-and-Ordering)
