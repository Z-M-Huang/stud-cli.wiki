# Extension Reloading

How `/reload` (and equivalent triggers) refreshes the live extension set without ending the session. Reload is a **controlled control-plane event** with its own correlation ID and audit footprint.

---

## What reload does

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Core
    participant Active as active extensions
    participant Disc as discovery
    participant Val as validation
    User->>Core: /reload
    Core->>Core: hold new inputs<br/>(block command bus)
    Core->>Disc: re-scan layers
    Disc-->>Core: discovered set
    Core->>Val: validate set
    Val-->>Core: pass / diagnostics
    Core->>Active: deactivate removed / changed
    Core->>Core: activate new / changed
    Core->>Core: bump session-internal revisionId
    Core->>Audit: emit ExtensionsReloaded
    Core-->>User: reload completed
```

Reload is not a session restart. Session state (conversation history, state slots where possible, active turn if the reload is deferred) is preserved.

---

## What reload does **not** do

- **Does not re-prompt for project trust unless the project changed materially.** A trusted project remains trusted across reloads. See [Project Trust](../security/Project-Trust).
- **Does not re-run compaction or rewrite session history.**
- **Does not break correlation IDs of ongoing operations.**

---

## Per-category reload behavior

From the contract pages:

| Category | Reload behavior |
|---|---|
| Providers | Between turns. A provider cannot reload mid-turn (capability drift risk). |
| Tools | Between turns. In-flight tool calls complete before reload takes effect. |
| Hooks | Between turns. |
| UI | Subscribers can reload in-turn; interactor reload deferred to between turns. |
| Loggers | Any time. |
| State Machines | Between turns only. Never mid-turn. |
| Commands | Any time. |
| Session Store | Never. Session Store changes require a fresh session. |
| Context Providers | Between turns. |

The controlling field is `reloadBehavior` on the contract. See each contract page for specifics.

---

## Reload with in-flight work

```mermaid
flowchart TD
    Reload[reload triggered] --> Check{in-flight work?}
    Check -->|no| Apply[apply reload]
    Check -->|tool call| Wait[hold reload;<br/>wait for tool]
    Check -->|provider stream| Wait
    Check -->|UI interaction| Wait
    Wait --> Apply
```

Core holds the reload until any in-flight stage completes. If the reload is user-driven and the wait exceeds a threshold, the user can cancel and retry later.

Mid-turn reload is not allowed for Providers, Hooks, SM, or Context Providers. The reload waits for the turn to complete.

---

## Session Store is never reloaded

The active Session Store cannot change during a session. A `/reload` that includes a Session Store change produces a diagnostic:

- `SessionStoreChangeRequiresFreshSession`.

The user must close and re-open the session with the new store config. Pre-existing sessions cannot migrate stores on the fly because state shape is store-specific.

---

## Manifest revisions

Every reload appends a **revision** to the [Session Manifest](../core/Session-Manifest):

- Previous revision is preserved for history.
- New revision records the active extension set, origin layers, and timestamp.
- Correlation ID for the reload ties all diagnostic / lifecycle events to the revision.

Subscribers that need revision-aware behavior (e.g., a UI that highlights newly active extensions) subscribe to `ManifestRevised` on the event bus. See [Event Bus](../core/Event-Bus).

---

## Validation on reload

Reload runs the full [Validation Pipeline](../contracts/Validation-Pipeline). The same severity rules apply:

- Critical-category validation failures → reload aborts; previous active set remains.
- Warn-and-skip failures → affected extensions skip; other changes apply.
- Dependency cycles in the new set → reload aborts.

A reload **never partially applies critical changes**. If any critical-category extension fails validation, the whole reload is rolled back.

---

## Removed extensions and cleanup

When reload removes an extension:

1. `deactivate()` called; extension gets a chance to quiesce (flush logs, detach UI, drain store queue, etc.).
2. State slot preserved in the manifest for the removed extension (in case it returns on a subsequent reload).
3. References to the extension in dependent extensions are unresolved — diagnostics emit for each dangling reference.

Extensions explicitly unloaded (via a `/reload --drop NAME` form) have their state slots dropped per the extension's `slotLifetime`. See [Extension State](../contracts/Extension-State).

---

## Added extensions

New extensions in the reloaded set go through the full lifecycle:

1. `init()`.
2. `activate()`.
3. First `HealthReady` event.
4. Ready to route.

Dependent extensions (those with `dependsOn` or `optionalCapabilities` pointing at the new one) re-evaluate their capabilities. Capability changes may trigger [Capability Negotiation](../contracts/Capability-Negotiation) re-negotiation.

---

## Ordering-manifest changes

A reload may include an ordering-manifest rewrite (new hook order for a stage × position). The change applies starting the next turn. Mid-turn hooks already firing are not reordered in place.

An ordering-manifest rewrite from the project layer still emits the `OrderingRewrite` warning on reload, identical to a fresh session start.

---

## Reload UX

User-driven:

```
/reload
```

Prints:

- Extensions added, removed, replaced.
- Validation results.
- Diagnostics (severity-sorted).
- New session-internal `revisionId`.

Scripted reloads go through the same path — `/reload` is UI-agnostic per the [Commands](../contracts/Commands) contract.

---

## Reload vs resume

| Aspect | Reload | Resume |
|---|---|---|
| Session lifecycle | Same session, new revision. | New session instance loaded from store. |
| Event bus | Continues. | Fresh. |
| In-flight turn | Held / completed first. | N/A (no session was live). |
| Trust prompt | Only if project changed materially. | Per [Project Trust](../security/Project-Trust). |

See [Session Lifecycle](../core/Session-Lifecycle), [Persistence and Recovery](../core/Persistence-and-Recovery).

---

## Related pages

- [Extension Discovery](Extension-Discovery)
- [Configuration Scopes](Configuration-Scopes)
- [Extension Lifecycle](../core/Extension-Lifecycle)
- [Session Manifest](../core/Session-Manifest)
- [Event Bus](../core/Event-Bus)
- [Validation Pipeline](../contracts/Validation-Pipeline)
- [Dependency Resolution](../contracts/Dependency-Resolution)
- [Capability Negotiation](../contracts/Capability-Negotiation)
- [Extension State](../contracts/Extension-State)
- [Audit Trail](../operations/Audit-Trail)
