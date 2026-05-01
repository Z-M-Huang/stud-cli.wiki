# Session Resume

> `contractVersion`: **1.0.1**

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
| Manifest exceeds configured size threshold | `ManifestSizeBudgetExceeded` diagnostic; recommend forced compaction; resume continues per the active Session Store's policy. See [Pre-hydration size check](#pre-hydration-size-check) below. |
| Audit trail records `/params` or `--param` overrides not present in the (re-applied) effective params bag | `RuntimeParamsNotResumed` diagnostic enumerating the affected param paths; resume continues. The user re-issues any overrides they want. See [Provider params not persisted](#provider-params-not-persisted) below. |

Core resume is therefore defined as: **the slim manifest's four fields load and the conversation can continue**. Missing extension behavior is secondary and must not block that core path. The cross-store mismatch is the only hard guard that runs before the four-field load.

---

## Provider params not persisted {#provider-params-not-persisted}

Runtime-mutated [provider params](Provider-Params) (those issued via `--param` at launch or via `/params` mid-session) are **not** persisted to the [session manifest](Session-Manifest). On resume, core re-applies the merged `defaultParams` from the layered `settings.json` only. Pre-crash overrides are gone unless the user re-issues them.

When the prior session's [audit trail](Audit-Trail) contains `Params` class records showing non-persisted overrides, resume emits `RuntimeParamsNotResumed` enumerating the affected param paths (e.g., `["effort"]`, `["thinkingConfig", "thinkingLevel"]`). The diagnostic is informational; resume does not block. The user inspects the diagnostic, decides whether to re-issue the overrides via `/params`, and the conversation continues.

This design choice keeps the manifest slim and avoids leaking secret-shaped values that would otherwise need to round-trip through persistence. See [Provider Params](Provider-Params) for the canonical merge layers and the forbidden-key invariants.

---

## Pre-hydration size check {#pre-hydration-size-check}

The active [Session Store](Session-Store) reads the persisted manifest before the runtime hydrates message history. When the persisted manifest exceeds the configured size threshold (see [Session Manifest § Manifest size threshold](Session-Manifest#manifest-size-threshold)), the store emits `ManifestSizeBudgetExceeded` before the four-field load. The diagnostic carries the actual size, the configured threshold, and a recommendation: typically, run forced compaction (`/compact`) once resume completes to bring the manifest back under the threshold.

Resume itself does not block on size — the slim manifest's four fields are still loaded and the conversation continues. The threshold is a soft cap that surfaces the cost of deep thinking history (common when [Anthropic's `sendReasoning: true`](Anthropic#reasoning-persistence) is in effect) without preventing the user from continuing.

---

## User-visible result

On success, the resumed session is ready for the next turn. If prior extensions are absent, the conversation still continues from the restored message history; those missing extensions simply do not participate going forward.

---

## Related pages

- [Session Manifest](Session-Manifest)
- [Persistence and Recovery](Persistence-and-Recovery)
- [Session Lifecycle](Session-Lifecycle)
- [Session Resume + Critical Drift](Session-Resume-Drift)

---

## Changelog

### 1.0.0 — initial

- Resume flow: validate same-store, load slim manifest (`messages`, `smState`, `mode`, `projectRoot`), restore session-fixed fields, re-hydrate extensions, transition to `Resumed → Active`.
- Cross-store mismatch fails with `Session.ResumeMismatch` (invariant #4) before the manifest load; all other drift is warn-and-continue.
- SM state-slot delivery happens before the first post-resume turn.

### 1.0.1 — runtime params not resumed; pre-hydration size check

- Drift policy table gains two rows: `ManifestSizeBudgetExceeded` (manifest over the configured size threshold; resume continues per store policy) and `RuntimeParamsNotResumed` (audit trail records non-persisted `/params` / `--param` overrides; resume re-applies `defaultParams` only and emits the diagnostic).
- New "Provider params not persisted" subsection documents the design choice: runtime overrides live in session-runtime state only; resume re-applies the merged `defaultParams` from `settings.json` layers; user re-issues any pre-crash overrides via `/params`.
- New "Pre-hydration size check" subsection: the active Session Store reads manifest size before hydration; emits `ManifestSizeBudgetExceeded` when the threshold is exceeded; resume continues but surfaces the cost.
- No removal of pre-existing prose; all changes are additive on top of 1.0.0.
