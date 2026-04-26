# Persistence and Recovery

> `contractVersion`: **1.0.0**

How session state becomes durable, how it survives a crash, and how resume rebuilds a running session from it.

---

## What must persist

| Surface | Responsibility |
|---|---|
| [Session manifest](Session-Manifest) | The slim "what continues this session" record. |
| Message history | User + assistant turns, tool invocations, rendered outputs. |
| Per-extension state slots | State persisted outside the manifest and referenced opaquely. |
| Audit trail | Operational history. |

All four live inside the active [Session Store](../contracts/Session-Store). Exactly one Session Store is active per session; it owns both **write** and **read**.

---

## Snapshot anchors

Snapshots land at **turn boundaries**, not mid-turn. A mid-turn crash loses the current turn; resume restores the pre-turn state.

The snapshot payload is the **slim manifest** (`messages`, `smState`, `mode`, `projectRoot`) plus per-extension state slot payloads referenced by the manifest. Nothing else is captured at the snapshot boundary; no extension set, no config hashes, no capability probes (see [Session Manifest](Session-Manifest) for the deliberately-excluded list).

### Compound-turn parallel-fan-out snapshots

When an SM stage fans out parallel siblings, the compound turn commits a single snapshot at:

- The **last sibling's `Exit`** when no `join` is declared, or
- The **`join` stage's `Exit`** when one is declared.

Sequential-fanout siblings each commit at their own `Exit`. The compound-turn rule is unchanged from v1: parallel siblings inside one compound turn share one persistence boundary; sequential turns each own their own boundary.

What survives a snapshot in v1:

- Session message history.
- Per-extension state slots.
- Audit events.

What does **not** survive a mid-turn crash:

- In-flight tool state.
- Stage-local transient transcript.
- Unacknowledged writes.

---

## Crash consistency

The guarantee: a session's **last acknowledged snapshot** is never lost to a crash. In-flight writes are discarded if not acknowledged.

---

## Resume

Resume is the inverse of snapshot. It runs in this order:

1. Load the most recent committed manifest.
2. Validate that the active Session Store matches the store that wrote the session.
3. Restore message history, mode, project root, and attached-SM reference from the manifest.
4. Re-hydrate extensions.
5. Deliver referenced state slots to their owners when present.
6. Attempt SM re-attach when `smState` is present.
7. Transition the session to `Resumed`, then `Active` on first input.

### Q-2 rule: always-core-works recovery

Recovery is unconditional on the slim manifest's four fields. Missing or failing extensions on resume are **silently absent** when core conversation continuation can still proceed. In particular:

- Missing optional extension: continue.
- Extension activation failure unrelated to core message-history restore: continue without that extension.
- Missing attached SM or SM attach failure: skip the SM and continue the resumed session.

The persisted conversation (`messages`) plus session-fixed fields (`mode`, `projectRoot`) are the non-negotiable core. **Recovery must never fail solely because an extension drifted.** The four manifest fields load unconditionally and the conversation continues regardless of extension state.

The only hard resume stop in v1 is violation of the same-store invariant or an unreadable/corrupt persisted snapshot.

---

## Cross-store resume is not supported

The [Session Store](../contracts/Session-Store) that wrote the session is the only store that can read it. An attempt to resume on a different store fails with a clear diagnostic.

---

## Durability and secrets

Resolved secrets are never written into the manifest. If a provider or other extension needs a secret on resume, it re-resolves it from its configured reference; persistence stores only references, never secret values.

---

## Failure classes

| Class | What it means | Default handling |
|---|---|---|
| Write failure | The store rejected a snapshot. | Abort the turn-boundary transition; keep the session live if possible. |
| Read failure | The store cannot deliver a snapshot. | Resume fails with a diagnostic; session does not start. |
| Drift in optional extension | Prior extension is absent or incompatible. | Warn or silently skip; core resume continues. |
| Corruption | The store detects an unreadable snapshot. | Resume fails; manual intervention may be required. |

---

## Related pages

- [Session Lifecycle](Session-Lifecycle)
- [Session Manifest](Session-Manifest)
- [Session Resume](../flows/Session-Resume)
- [Session Resume + Critical Drift](../flows/Session-Resume-Drift)
- [Session Store](../contracts/Session-Store)

---

## Changelog

### 1.0.0 — initial

- Snapshot model: snapshots at turn boundaries; last-acknowledged-snapshot guarantee; same-store-resume invariant.
- Snapshot payload aligned with the slim manifest (`messages`, `smState`, `mode`, `projectRoot`); no extension-set hashes, no capability probes.
- Recovery is **always-core-works**: the four manifest fields load unconditionally and the conversation continues even when extensions are absent or failing.
- Compound-turn parallel fan-out: last sibling `Exit` (or `join` `Exit` when declared) commits one snapshot; sequential turns each commit their own.
