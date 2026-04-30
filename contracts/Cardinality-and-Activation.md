# Cardinality and Activation

Every extension category defines **how many** of its extensions may coexist and **which of them** participate at any time.

Terms come from [Glossary](Glossary): `loaded`, `active`, `attached`.

> `contractVersion`: **1.0.0**

> **Q-9 resolution (2026-04-20):** The `UI` category carries `activeCardinality: 'unlimited'` on both the loaded and active axes. Subscriber, interactor, and region-contributor roles are expressed via the UI contract's `roles` array, not via the cardinality axis. `'one-attached'` is retained exclusively for the `StateMachine` category. `SessionStore` keeps `activeCardinality: 'one'` (exactly one active store per session invariant).

---

## The two axes

```mermaid
classDiagram
    class Cardinality {
        loaded : unlimited | N | one
        active : unlimited | one | one-attached
    }
```

### Loaded

How many extensions of this category may pass validation and be known to core at once.

| Value | Meaning |
|---|---|
| `unlimited` | Any number. The practical case for every category. |
| `N` | A finite cap, e.g., "at most 3 Providers". Not currently used by any category. |
| `one` | Only one may load at a time — mutually exclusive by category. Not used; categories with `activeCardinality: one` still permit many loaded. |

### Active

How many of the loaded extensions participate in session work at once.

| Value | Meaning |
|---|---|
| `unlimited` | Every loaded extension can be active. |
| `one` | Only one is active at any moment. Switching deactivates the previous. |
| `one-attached` | A stronger form of `one` used by State Machines — emphasizes that the attached SM has turn-gating authority and is distinct in category semantics. |

---

## Category matrix

| Category | Loaded | Active | Notes |
|---|---|---|---|
| Providers | unlimited | unlimited | Multiple providers usable in the same session — different protocols, or the same protocol against different backends (e.g., two `openai-compatible` entries keyed `bailian` and `openai-prod`, each with its own `baseURL` and `models[]`). One is "current" for composition. `/model` switches **within** the current provider's `models[]`; `/provider` switches across provider entries (the new entry's first `models[]` value becomes active unless `active.model` is set). |
| Tools | unlimited | unlimited | Every loaded tool is callable; allowlist restricts only which proceed without prompt |
| Hooks | unlimited | unlimited | All hooks attached to a stage participate in ordering-manifest order |
| UI | unlimited | **unlimited** | Subscriber, interactor, and region-contributor roles coexist under the UI category. Role semantics are handled via the UI contract's `roles` array, not via the cardinality axis (Q-9). |
| Loggers | unlimited | unlimited | Fan-out sinks |
| State Machines | unlimited | **one-attached** | See "Attached" below. `'one-attached'` is the sole use of this value in the cardinality model. |
| Commands | unlimited | unlimited | Name collision resolved by scope layering |
| Session Stores | unlimited | **one** | Cross-store resume is not supported |
| Context Providers | unlimited | unlimited | Budgeted by [Context Assembly](Context-Assembly) |

---

## "Attached" vs "active"

For most `active: one` categories the distinction is cosmetic. For State Machines, it is material.

An SM is `active` when it has been **loaded and `activate`d** — it is an available choice the user can attach. An `active` SM that is not currently `attached` does nothing: it does not drive the pipeline, its `Next()` is not called, its stages never run.

An SM is **attached** when `/sm attach <name>` (or config at session start) has selected it as the session's pipeline driver. At most one SM is attached at any time.

An **attached** SM:

- Drives the session's [stage pipeline](Stage-Executions). An attached SM's stage executions advance the pipeline per `Next()`; see [Stage Executions § Turn boundary and persistence](Stage-Executions#turn-boundary-and-persistence) for how stage executions map to turns.
- Declares stages whose `allowedTools` and [one-shot grants](Interaction-Protocol#grantstagetool) gate tool calls during the stage's `Act`.
- Has state that persists across turns through its [state slot](Extension-State).

**Attachment-handover is an SM-specific lifecycle event.** `/sm attach <name>` fires `detach` on the previous attached SM (which drains the prior SM's state slot) and then `attach` on the new one. Both SMs remain `active` throughout — `activate`/`deactivate` are reserved for load-time enable/disable and hot-reload, not for attachment swaps. Attachment cannot happen mid-workflow (see [Extension Reloading](Extension-Reloading)) and the complete phase ordering lives in [State Machines § Lifecycle](State-Machines#lifecycle).

Other loaded SMs are `active` but unattached — in memory, but not driving the pipeline. They are swappable on demand: the user can `/sm attach <name>` between turns and the prev-attached SM's `detach` runs without cycling the `active` state.

---

## Switching the active/attached one

The switch flow applies only to categories with a single selected or attached member. UI is intentionally absent from this flow: every enabled UI extension whose `roles` array includes `interactor` is active as an interactor, and every enabled UI whose `roles` array includes `subscriber` receives events.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Core
    participant PrevExt as Previous
    participant NewExt as New

    User->>Core: /sm attach quality-gate
    Core->>Core: validate switch (boundary, compatibility)
    Core->>PrevExt: detach (drain state slot)
    Core->>NewExt: attach (restore or init entry state)
    Core->>Core: revise session manifest
```

| Category | Switch trigger | Lifecycle events fired | Constraint |
|---|---|---|---|
| Session Store | Not switchable mid-session | — | Would require migrating the session |
| State Machines | `/sm attach <name>` | `detach` → `attach` on the SMs (both stay `active`); `deactivate` is **not** fired on the prev-attached SM | Must be between turns; previous SM's state slot drains on `detach` |

UI participation changes by enabling/disabling UI extensions in config and applying `/reload` at a safe boundary. A reload may add or remove interactor-capable UIs, but it does not perform a one-active handoff.

`/model` and `/provider` are **not** cardinality switches — multiple providers/models are active simultaneously. They switch the **current choice** for `COMPOSE_REQUEST`. See [Capability Negotiation](Capability-Negotiation) for the compatibility check.

---

## Interaction with config scopes

Single-selected, attached, and current-choice selections can come from:

1. Project-scope config (`cwd/.stud/settings.json`) — highest priority.
2. Global-scope config (`~/.stud/settings.json`).
3. Bundled defaults — lowest priority.
4. A CLI flag at launch — overrides all of the above for the session.
5. User action at runtime (`/sm attach`, `/model`, `/provider`, …) — overrides for the remainder of the session where that category supports runtime switching.

The [session manifest](Session-Manifest) records selected one-active / attached extensions plus the source of the selection ("from project config", "from CLI flag `--sm foo`", "user attach at turn 5"). For UI, it records the active enabled UI set and roles rather than a single selected interactor.

---

## "Loaded" cardinality at zero

Some categories accept an empty loaded set in v1:

- Loggers — session runs without logging (though audit still lives in the session store).
- Commands — unusual; the user is limited to turn input.
- State Machines — common; no SM is the default.
- Context Providers — allowed; the session assembles requests from history alone.
- UI subscribers — zero means headless output-only (programmatic consumer).

Other categories **require at least one loaded**:

- Providers — a session without a provider cannot send requests.
- Session Store — exactly one is active per session. The filesystem store is the bundled default; a global or project layer may override by name, but the active cardinality stays at one. See [Persistence and Recovery](Persistence-and-Recovery).
- At least one active UI with the `interactor` role — **conditionally required** per [Headless and Interactor](Headless-and-Interactor).

---

## Interplay with the validation pipeline

Per Q-3, there is no per-extension validation severity. `loaded = 0` for a required-by-shape category (Providers, Session Store) is a hard validation failure with a clear diagnostic; the session does not start. `loaded = 0` for any other category is fine and the session continues. See [Validation Pipeline](Validation-Pipeline).

---

## Changelog

### 1.0.0 — initial

- Two-axis cardinality model (`loadedCardinality` / `activeCardinality`); selection sources and precedence; "zero loaded" rules per category.
- `UI` category: both axes `unlimited` — multiple subscribers, interactors, and region contributors may be active concurrently. UI role distinctions live on the UI contract's `roles` array, not on the cardinality axis.
- `'one-attached'` reserved exclusively for the `StateMachine` category.
- `SessionStore`: loaded `unlimited`, active `one` (exactly one active store per session invariant).
- No per-extension `validationSeverity` field. Required-by-shape categories (Providers, SessionStore) hard-fail at zero loaded; everything else continues silently with the failed extension disabled.
