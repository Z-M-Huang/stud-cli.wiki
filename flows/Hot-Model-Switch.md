# Hot Model Switch

A `/model` command issued mid-session. Walk through the success path; the fail-fast path is covered in [Capability-Mismatch-Switch](Capability-Mismatch-Switch).

---

## Setup

- Provider active.
- Current model advertises `streaming: true`, `toolCalling: strict`, `contextWindow: 200_000`.
- User runs `/model <new-model>` where the new model advertises the same or superior capabilities.

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant TUI
    participant Core
    participant Adapter as protocol adapter
    participant Manifest as session manifest
    User->>TUI: "/model {new-model}"
    TUI->>Core: command
    Core->>Core: hold new turns
    Core->>Adapter: "get CapabilitySet for {new-model}"
    Adapter-->>Core: new CapabilitySet
    Core->>Core: check against session contract
    alt contract satisfied
        Core->>Adapter: swap active model
        Core->>Core: bump session-internal revisionId
        Core->>Audit: emit ModelSwitch
        Core-->>TUI: "switched — next turn uses new-model"
    else contract unsatisfied
        Core-->>TUI: fail with diagnostic
    end
```

Turn-unsafe: if a turn is in flight, the command waits for turn end. See [Event and Command Ordering](../core/Event-and-Command-Ordering).

---

## What gets checked

The session's **capability contract** (from extensions) is compared to the new model's **CapabilitySet**. See [Capability Negotiation](../contracts/Capability-Negotiation), [Model Capabilities](../providers/Model-Capabilities).

If all `hard` dependencies are satisfied, the switch proceeds. `preferred` dependencies that drop degrade functionality but do not block.

---

## Revision and audit

The new model and its CapabilitySet are **not persisted** to the [session manifest](../core/Session-Manifest) (the slim manifest does not carry capability probes — see [Session Manifest § What is intentionally absent](../core/Session-Manifest#what-is-intentionally-absent)). The runtime's session-internal `revisionId` counter is bumped so subsequent events thread to the new configuration. The change itself is captured by the `ModelSwitch` audit event.

---

## Audit

- `ModelSwitch` audit record with from/to model IDs and the capability deltas.
- Correlation ID threads the command, the capability check, the `revisionId` bump, and the first request on the new model.

See [Audit Trail](../operations/Audit-Trail).

---

## Related pages

- [Capability-Mismatch-Switch](Capability-Mismatch-Switch)
- [Capability Negotiation](../contracts/Capability-Negotiation)
- [Model Capabilities](../providers/Model-Capabilities)
- [Commands (contract)](../contracts/Commands)
- [Session Manifest](../core/Session-Manifest)
