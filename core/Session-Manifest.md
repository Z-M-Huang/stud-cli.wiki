# Session Manifest

> `contractVersion`: **1.0.0**

The **manifest** is a structured record of what a session is made of. In v1, the persisted manifest is intentionally slim: it stores only the core fields needed to continue a conversation and restore attached SM state. It is the source of truth for resume and audit of session-fixed state.

---

## Slim manifest shape (Q-2 resolution — authoritative for v1)

> **Authoritative for the current implementation.**
>
> The longer revision-oriented shape documented in older drafts is not the persisted v1 contract. The session manifest currently stores **only** the fields below.

### Slim manifest fields

| Field | Type | Required | Purpose |
|---|---|---|---|
| `sessionId` | string | Yes | Globally unique; opaque to callers. |
| `projectRoot` | string | Yes | Absolute path to the session project root. |
| `mode` | `"ask" \| "yolo" \| "allowlist"` | Yes | Security mode; fixed for the session lifetime. |
| `messages` | `object[]` | Yes | Full message history; each item is an opaque object. |
| `smState` | `{ smExtId, stateSlotRef }` | No | Attached SM identity + opaque state-slot reference. Absent when no SM is active. |
| `storeId` | string | Yes | Identity of the store that wrote this manifest. Used to detect cross-store resume. |
| `createdAt` | number | Yes | Unix epoch milliseconds; first write time. |
| `updatedAt` | number | Yes | Unix epoch milliseconds; last successful write time. |

### What is intentionally absent from the slim manifest

The manifest does **NOT** carry any of the following — they are deliberately excluded from the persisted shape:

- **Extension set.** The list of extensions loaded at session start is not stored. Resume uses whatever extensions the live runtime discovers; missing ones are silently absent (Q-2 always-core-works).
- **Config hashes.** No per-extension config-hash field. Drift detection across extension config changes is intentionally absent in v1.
- **Capability probes.** Provider capability negotiation runs at session start every time; the result is not persisted.
- **Resolved secrets.** Never — only **references** (for example, `apiKeyRef: { kind: "env", name: "ANTHROPIC_API_KEY" }`). Reference, never value (invariant #6).
- **Per-extension state slot payloads.** Persisted separately by the active Session Store; referenced by opaque state-slot handles only.

The four authoritative fields are `messages`, `smState`, `mode`, `projectRoot`. The Session Store framing adds `sessionId`, `storeId`, `createdAt`, `updatedAt` as metadata; nothing else.

---

## Resume behaviour

On resume (`stud --continue`):

1. The store checks that the manifest's `storeId` matches its own `storeId`. A mismatch yields a resume failure.
2. Core restores message history, attached-SM state (if present), mode, and project root from the manifest.
3. Missing or failing extensions are silently absent. Core resume — conversation continuation plus restored messages — must never fail because an optional extension drifted or disappeared.
4. If the attached SM is missing or fails to re-attach, the SM is skipped silently and recorded as absent; core resume still succeeds.
5. SM backward compatibility remains the SM author's responsibility.

---

## Safety-critical invariants

- **Session manifest never stores resolved secrets.** Only references are persisted.
- **Single active Session Store per session.** Resume uses the same store that wrote the session.
- **Security mode is session-fixed.** The manifest records the mode at session start; resume restores it instead of re-resolving from argv.
- **Project root is persisted exactly.** The launch default is `join(cwd(), '.stud')`; there is no ancestor walk.

---

## What the manifest is for in v1

The slim manifest exists to let the runtime:

- Continue the same conversation with restored message history.
- Restore or skip the attached SM state without breaking core resume.
- Reconstruct the persisted session-fixed values (`mode`, `projectRoot`).
- Enforce the same-store invariant.

Anything beyond that richer v2/vNext architecture is non-authoritative for the current implementation.

---

## Related pages

- [Session Lifecycle](Session-Lifecycle)
- [Persistence and Recovery](Persistence-and-Recovery)
- [Session Resume](../flows/Session-Resume)
- [Session Resume + Critical Drift](../flows/Session-Resume-Drift)
- [Session Store](../contracts/Session-Store)

---

## Changelog

### 1.0.0 — initial

- Slim manifest with four authoritative fields: `messages`, `smState`, `mode`, `projectRoot`. Plus Session Store framing metadata: `sessionId`, `storeId`, `createdAt`, `updatedAt`.
- Explicit **NOT carried** list: extension set, config hashes, capability probes, resolved secrets, per-extension state-slot payloads.
- Reference, never value: resolved secrets never appear in the manifest, audit events, or any persisted artifact (invariant #6).
- `mode` is recorded at session start and never mutates (invariant #3).
