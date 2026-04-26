# UI

UI extensions **render events and drive interactions**. Every UI is either a **subscriber** (reads events, renders) or the **interactor** (answers typed request/response from core) — or both in one extension.

> `contractVersion`: **1.0.0**

---

## Intent

Core owns the event loop. UI extensions receive events and may optionally respond to [Interaction Protocol](../core/Interaction-Protocol) requests. This split lets stud-cli run with multiple viewers (TUI in a terminal, web UI in a browser, headless logger) while exactly one has authority to answer prompts.

---

## Contract shape

```mermaid
classDiagram
    class UIContract {
        kind : "UI"
        contractVersion : SemVer
        requiredCoreVersion : SemVerRange
        configSchema : JSONSchema
        loadedCardinality : unlimited
        activeCardinality : unlimited
        stateSlot : optional
        discoveryRules : DiscoveryRules
        reloadBehavior : between-turns
        roles : ReadonlyArray~UIRole~
        onEvent : SubscriberHandler?
        onInteraction : InteractorHandler?
    }
```

`roles` is a non-empty array drawn from `{ 'subscriber', 'interactor' }`. Both values may appear in the same `roles` array (a UI is allowed to do both jobs).

| Role | Reads events? | Answers Interaction Protocol? | Handler required |
|---|---|---|---|
| `subscriber` | Yes | No | `onEvent` |
| `interactor` | No | Yes | `onInteraction` |

An extension that wants only to answer prompts (e.g., a headless approval bridge) declares `roles: ['interactor']`. An extension that only renders (e.g., a dashboard) declares `roles: ['subscriber']`. The default TUI declares `roles: ['subscriber', 'interactor']`.

Load-time validation emits `Validation/UIRoleHandlerMissing` when a declared role has no matching handler.

---

## Configuration schema

Every UI's `configSchema` must accept:

| Field | Meaning |
|---|---|
| `enabled` | Whether this UI participates in the session. |

Plus any UI-specific options (theme, pane layout, bindings). There is no priority field — every loaded UI whose `roles` array includes `interactor` is concurrently active and participates in race-to-answer fan-out (see [Interaction Protocol § Multiple interactors](../core/Interaction-Protocol#multiple-interactors)).

---

## Lifecycle

| Phase | UI responsibilities |
|---|---|
| `init` | Validate config; allocate the terminal/window/transport. |
| `activate` | Subscribe to the event bus; if interactor, announce availability. |
| `deactivate` | Drain pending interaction requests (error them if not answerable); unsubscribe. |
| `dispose` | Release the terminal/window/transport. Idempotent. |

A UI that cannot complete `init` fails validation with a clear diagnostic. Headless sessions may run without any UI — see [Headless and Interactor](../runtime/Headless-and-Interactor).

---

## Cardinality

Loaded: **unlimited**.

Active: **unlimited** for both roles (Q-9 resolution).

| Role | Active cardinality | Notes |
|---|---|---|
| `subscriber` | **unlimited** | Every loaded subscriber receives every event. |
| `interactor` | **unlimited** | Core fans out to all active interactors; first-to-respond wins. |

Multiple interactors may be simultaneously active. When core issues an Interaction Protocol request:

1. Core fans out the request to every active interactor concurrently.
2. The first `accepted` or `rejected` response wins.
3. Core immediately emits `InteractionAnswered` on the event bus, carrying the `correlationId` and the winning response.
4. Interactors that have not yet responded should subscribe to `InteractionAnswered` and dismiss their own in-flight dialogs.
5. A response that arrives after the winner has already been recorded rejects with `Session/InteractionAlreadyAnswered`.

See [Cardinality and Activation](Cardinality-and-Activation) and [Interaction Protocol](../core/Interaction-Protocol).

---

## State slot

Optional. Typical uses:

- Saved pane sizes, selected theme, scroll positions.
- Last-seen event watermark so a reattach doesn't re-render the full history.

Some of this may also live in config. Config for defaults; state slot for runtime user choices that persist across resumes. See [Extension State](Extension-State).

---

## Discovery path

UIs live in a `ui/` folder under each [configuration scope](../runtime/Configuration-Scopes) layer:

| Layer | Location |
|---|---|
| Bundled | Ships with the package. |
| Global | `~/.stud/ui/…` |
| Project | `<cwd>/.stud/ui/…` |

---

## Ordering

UIs are an **unordered** category. Event delivery to subscribers is deterministic but the order across subscribers is not a concern of the contract — each subscriber sees the same event stream.

---

## Reload behavior

`reloadBehavior: between-turns`. Reloading a UI mid-turn would drop in-flight rendering and confuse the user. Reloading the **interactor** while an Interaction Protocol request is in flight is forbidden — core waits for the request to complete, then applies the reload.

---

## Interaction with core

A UI reads and writes only through the [Host API](../core/Host-API):

- `host.events` — subscriber role consumes the event stream.
- [Interaction Protocol](../core/Interaction-Protocol) — interactor role handles typed requests (Ask, Approve, Select, Auth.DeviceCode, Auth.Password, Confirm).
- `host.session.stateSlot(extId)` — own slot for user preferences.

A UI never:

- Calls a tool directly.
- Writes to another extension's state slot.
- Reads secret values (the interactor is handed the **question**, not the env slot content).

---

## Event projection, not authority

Events are **projection only**. A UI that uses event timing to drive authoritative decisions (cancel a tool call based on an event arrival) is non-conformant. Authority flows through the Interaction Protocol, state machines, and commands. See [Event Bus](../core/Event-Bus).

---

## Security notes

- **The interactor never receives raw secrets.** An `Auth.Password` request describes the purpose; the answer is captured and handed to the requesting extension without the UI logging it.
- **UI code runs in-process in v1** (see [Extension Isolation](../security/Extension-Isolation)). A third-party UI has the same access surface as any other extension and is gated by the same [Project Trust](../security/Project-Trust) prompt.
- **Autocompletion in the input field is a disclosure channel.** A UI that autocompletes from the env provider's known keys can accidentally leak names to screenshots or paste buffers. UIs should require an explicit action to disclose env values into the input. See [LLM Context Isolation](../security/LLM-Context-Isolation).
- **Interactor handoff matters.** A UI that disappears mid-session (crash, disconnection) must surrender the interactor role cleanly so the next-priority UI can take over.

---

## Related pages

- [Interaction Protocol](../core/Interaction-Protocol)
- [Event Bus](../core/Event-Bus)
- [Headless and Interactor](../runtime/Headless-and-Interactor)
- [Tool Approvals](../security/Tool-Approvals)
- Default TUI reference: [Default-TUI](../reference-extensions/ui/Default-TUI)

---

## Changelog

### 1.0.0 — initial

- UI contract as documented above. `roles: ReadonlyArray<UIRole>` declares which of `subscriber` / `interactor` the extension performs (one or both).
- Both cardinality axes are `unlimited` — multiple subscribers and multiple interactors may be active concurrently.
- First-interactor-wins fan-out for Interaction Protocol requests; `InteractionAnswered` broadcast; late responses reject with `Session/InteractionAlreadyAnswered`.
- Load-time `Validation/UIRoleHandlerMissing` when a declared role has no matching handler.
- No `validationSeverity` field — failed UIs are disabled. The "interactor required" check is enforced by the Headless / Interactor decision logic.
