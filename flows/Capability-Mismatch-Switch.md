# Capability Mismatch Switch

The failure counterpart to [Hot-Model-Switch](Hot-Model-Switch). A `/model` or `/provider` command is issued mid-session and the target **lacks a capability the session depends on**. The switch fails fast. Nothing changes. The user sees what was missing and picks another target.

---

## Setup

- Session has a capability contract formed at start, possibly extended by attached extensions.
- Current model advertises `streaming: true`, `toolCalling: strict`, `structuredOutput: true`, `contextWindow: 200_000`.
- User runs `/model <new-model>` where the new model advertises `toolCalling: none`.
- An attached SM in the session has declared a `hard` dependency on `toolCalling`.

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
    Adapter-->>Core: "{ toolCalling: none, ... }"
    Core->>Core: check against session contract
    Note over Core: hard dep toolCalling unsatisfied
    Core-->>TUI: fail with diagnostic
    Core->>Manifest: no change
    Core->>Core: release turns
```

No adapter swap. No manifest revision. The current model remains active.

---

## Diagnostic shape

The failure is surfaced via the Interaction Protocol as a structured error with:

- `code: CapabilityMismatch`
- `from`: current model ID and its relevant capabilities.
- `to`: requested model ID and its CapabilitySet.
- `missing`: the list of `hard` dependencies the target did not satisfy.
- `degraded`: the list of `preferred` dependencies that would drop (informational; does not itself cause failure).
- `suggestion`: short human-readable hint ("pick a model that supports tool calling, or detach the SM first").

The TUI renders this as a diagnostic pane; non-interactive runs print the same structured payload to stderr. See [Error Model](../core/Error-Model).

---

## Why fail fast

The alternative — switch anyway and degrade — is rejected by the Capability Negotiation contract. Degraded silently breaks attached SMs, hooks, and extensions mid-session without their consent. See [Capability Negotiation](../contracts/Capability-Negotiation).

`preferred` capabilities may drop without blocking the switch. `hard` capabilities may not. The asymmetry is deliberate: **hard dependencies are load-bearing**, and silently removing them is indistinguishable from data corruption to the dependent extensions.

---

## What the user can do

- Pick a different target that advertises the required capability.
- Detach the extension whose `hard` dependency is blocking (e.g. `/sm detach` if an SM added the dependency). Then retry.
- Start a fresh session against the new model; the new session's contract is whatever that session's extensions require.

---

## Provider switches

`/provider` follows the same shape. Provider switch triggers a capability check of the **active model on the new provider** (or the new provider's default model, if the current model ID is not recognized there). Failure modes:

- Provider does not recognize the model ID → `UnknownModel`.
- Provider recognizes the model but the CapabilitySet is narrower → `CapabilityMismatch`.

See [Providers (contract)](../contracts/Providers), [Protocol Adapters](../providers/Protocol-Adapters).

---

## Audit

- `ModelSwitchRejected` or `ProviderSwitchRejected` audit record with the missing capabilities enumerated.
- Correlation ID threads the command and the rejection diagnostic.

See [Audit Trail](../operations/Audit-Trail).

---

## Related pages

- [Hot-Model-Switch](Hot-Model-Switch)
- [Capability Negotiation](../contracts/Capability-Negotiation)
- [Model Capabilities](../providers/Model-Capabilities)
- [Commands (contract)](../contracts/Commands)
- [Error Model](../core/Error-Model)
