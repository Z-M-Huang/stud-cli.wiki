# Session Manifest

> `contractVersion`: **1.0.2**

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
- **Runtime-mutated [provider params](Provider-Params).** Overrides issued via `--param` at launch or via `/params` mid-session live in session-runtime state only and are never serialized into the manifest. On resume, the merged `defaultParams` from the layered `settings.json` is the authoritative starting state for the params bag; runtime overrides are reconstructible from the [Audit Trail](Audit-Trail)'s `Params` class as redacted deltas and the user re-issues any they want. See [Provider Params](Provider-Params) for the canonical merge layers and forbidden-key invariants.

The four authoritative fields are `messages`, `smState`, `mode`, `projectRoot`. The Session Store framing adds `sessionId`, `storeId`, `createdAt`, `updatedAt` as metadata; nothing else.

### Manifest message shape with reasoning content

When [Anthropic's `defaultParams.sendReasoning: true`](Provider-Params#reasoning-persistence-policy-sendreasoning) is in effect (the v1 default), assistant messages within the `messages` array carry a `content` array shape that includes thinking blocks alongside text and tool-call structure:

```
{ "role": "assistant", "content": [
  { "type": "thinking", "...": "..." },
  { "type": "text", "...": "..." },
  { "type": "tool_use", "...": "..." }
] }
```

Reasoning blocks are durable conversation content. Manifest size scales with thinking depth — a session that runs many turns at high effort can produce a substantially larger manifest than a `sendReasoning: false` session of equivalent visible-text length. Compaction handles reasoning blocks per [Compaction and Memory § Reasoning blocks as a compactable content type](Compaction-and-Memory#reasoning-blocks-as-a-compactable-content-type).

### Manifest size threshold

The manifest is bounded by a configurable size threshold. Two checks apply:

- **Pre-save check** — the active [Session Store](Session-Store) emits `ManifestSizeBudgetExceeded` before persisting a new revision when the serialized manifest exceeds the threshold. The store's policy decides whether to refuse the save, force compaction first, or persist anyway with the warning.
- **Pre-resume check** — see [Session Resume § Pre-hydration size check](Session-Resume#pre-hydration-size-check). Surfaces the diagnostic before the runtime hydrates a large manifest.

The default threshold is store-specific; the bundled filesystem store ships a conservative default. Operators may raise the threshold for high-throughput or long-thinking sessions, accepting the trade-off in resume latency and disk usage.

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

## Child sessions are not persisted

A [subagent session](Subagent-Sessions) opened by the bundled [`delegate` tool](Delegate-Tool) is **ephemeral in v1**. It has its own in-memory transcript, in-flight tool-call state, and session-scoped approval cache, but does not produce a persisted manifest entry through the parent's [Session Store](Session-Store). The parent manifest does not record the running subagent set, and crash-resume of the parent session does not rehydrate any child.

The only durable trace of a subagent run is the [Audit Trail](Audit-Trail) — `SubagentSpawned`, `SubagentCompleted`, `SubagentHalted`, `SubagentAborted` records carry `parentSessionId`, `subagentId`, and `depth`. On resume, an orchestrator session whose audit shows a `SubagentSpawned` without a corresponding terminal record can surface that as `Subagent/Aborted` to the orchestrator's transcript.

Persistent / resumable child sessions are out of scope for v1.

---

## Related pages

- [Session Lifecycle](Session-Lifecycle)
- [Persistence and Recovery](Persistence-and-Recovery)
- [Session Resume](Session-Resume)
- [Session Resume + Critical Drift](Session-Resume-Drift)
- [Session Store](Session-Store)
- [Subagent Sessions](Subagent-Sessions)

---

## Changelog

### 1.0.0 — initial

- Slim manifest with four authoritative fields: `messages`, `smState`, `mode`, `projectRoot`. Plus Session Store framing metadata: `sessionId`, `storeId`, `createdAt`, `updatedAt`.
- Explicit **NOT carried** list: extension set, config hashes, capability probes, resolved secrets, per-extension state-slot payloads.
- Reference, never value: resolved secrets never appear in the manifest, audit events, or any persisted artifact (invariant #6).
- `mode` is recorded at session start and never mutates (invariant #3).

### 1.0.1 — runtime params not persisted; reasoning persistence; size threshold

- "What is intentionally absent" gains a row: runtime-mutated [provider params](Provider-Params) are not serialized into the manifest. `--param` and `/params` overrides live in session-runtime state only; resume re-applies the merged `defaultParams` from `settings.json`.
- New "Manifest message shape with reasoning content" subsection documents the `content` array shape for assistant messages when `sendReasoning: true` (the v1 default for Anthropic): thinking blocks are durable alongside text and tool-call structure.
- New "Manifest size threshold" subsection introduces the `ManifestSizeBudgetExceeded` diagnostic for both pre-save and pre-resume checks. Threshold is store-specific; bundled filesystem store ships a conservative default.
- No removal of pre-existing fields; all changes are additive on top of 1.0.0.

### 1.0.2 — Child sessions are not persisted

- New "Child sessions are not persisted" subsection documents that [subagent sessions](Subagent-Sessions) opened by the bundled [`delegate` tool](Delegate-Tool) are **ephemeral in v1**. The parent manifest does not record running subagents and does not persist any subagent state. The only durable trace is the [Audit Trail](Audit-Trail) `SubagentExecution` records.
- The slim manifest's existing four authoritative fields (`messages`, `smState`, `mode`, `projectRoot`) are unchanged; no new field was added.
- No removal of pre-existing fields; clarification only.
