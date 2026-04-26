# Determinism and Ordering

This page defines which runtime surfaces are deterministic and names the only non-deterministic surfaces that deterministic workflows must isolate.

---

## Deterministic surfaces

Given the same extension set, configuration, session state, and ordered inputs, the following surfaces are deterministic:

| Surface                     | Determinism basis                                                                                                                                                            |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Discovery init order**    | Extension discovery reads scopes in bundled → global → project order, sorts entries by scope/category/id/path, and returns a stable initialization sequence.                 |
| **Hook slot order**         | Hook ordering is the merged `.stud/ordering.json` slot order after bundled, global, and project scope application. The same manifests produce byte-identical slot orderings. |
| **Event delivery order**    | The event bus delivers synchronously, single-threaded per session, to named subscribers in registration order and then to `onAny` subscribers in registration order.         |
| **Command dispatch order**  | Commands submitted through the interactor are serialized FIFO per session; a later command waits for the earlier command to complete.                                        |
| **Cross-stream turn order** | Event and command observations for a session are anchored on monotonic turn timestamps; ordering decisions do not depend on wall-clock time.                                 |
| **Stage order**             | The core message-loop stage sequence is fixed for a turn.                                                                                                                    |
| **Audit shape**             | Audit records keep stable field names and ordering for a given contract version.                                                                                             |

---

## Non-deterministic surfaces

Exactly three runtime surfaces are permitted to differ across two otherwise identical runs:

| Surface      | Why                                                                                                                                               |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sampling`   | Model sampling can vary because model providers may use stochastic decoding or server-side behavior outside the CLI's control.                    |
| `time`       | Wall-clock observations, elapsed-time measurements, and external timeout timing are observational and not used as deterministic ordering anchors. |
| `compaction` | Compaction summaries may be model-generated and can vary with tokenization or summarization behavior.                                             |

No other surface is categorized as non-deterministic by this page. Remote outputs, approvals, reloads, and provider capability changes are external input changes; they create a different run rather than an allowed deterministic-run difference.

---

## Event and command ordering

Within one session, delivery is single-threaded. An event emit snapshots the subscriber list and completes each subscriber before invoking the next subscriber. Commands submitted through the interactor are queued FIFO and do not execute concurrently within the session.

Cross-stream ordering is recorded against monotonic turn timestamps. Wall-clock timestamps may be logged for diagnostics, but they are part of the `time` surface and are not load-bearing ordering inputs.

---

## Resume and reload

Resume starts a fresh event bus and continues from persisted session state. Reload changes the extension set; deterministic comparisons apply only within one extension-set revision.

---

## Related pages

- [Event and Command Ordering](../core/Event-and-Command-Ordering)
- [Extension Discovery](Extension-Discovery)
- [Command Model](../core/Command-Model)
- [Persistence and Recovery](../core/Persistence-and-Recovery)
- [Compaction and Memory](../context/Compaction-and-Memory)
