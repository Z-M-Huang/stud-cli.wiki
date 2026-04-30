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
    Core->>Core: release turns
```

No adapter swap. No `revisionId` bump. The current model remains active.

---

## Diagnostic shape

The failure is surfaced via the Interaction Protocol as a structured error with:

- `code: CapabilityMismatch`
- `from`: current model ID and its relevant capabilities.
- `to`: requested model ID and its CapabilitySet.
- `missing`: the list of `hard` dependencies the target did not satisfy.
- `degraded`: the list of `preferred` dependencies that would drop (informational; does not itself cause failure).
- `suggestion`: short human-readable hint ("pick a model that supports tool calling, or detach the SM first").

The TUI renders this as a diagnostic pane; non-interactive runs print the same structured payload to stderr. See [Error Model](Error-Model).

---

## Why fail fast

The alternative — switch anyway and degrade — is rejected by the Capability Negotiation contract. Degraded silently breaks attached SMs, hooks, and extensions mid-session without their consent. See [Capability Negotiation](Capability-Negotiation).

`preferred` capabilities may drop without blocking the switch. `hard` capabilities may not. The asymmetry is deliberate: **hard dependencies are load-bearing**, and silently removing them is indistinguishable from data corruption to the dependent extensions.

---

## What the user can do

- Pick a different target that advertises the required capability.
- Detach the extension whose `hard` dependency is blocking (e.g. `/sm detach` if an SM added the dependency). Then retry.
- Start a fresh session against the new model; the new session's contract is whatever that session's extensions require.

---

## Provider switches

`/provider` follows the same shape. The new provider's active model is determined deterministically: it is the **first entry of the new provider's `models[]`**, unless the user pre-set `active.model` in [Settings-Shape](Settings-Shape#active). Carrying the previously-active model name across providers is **not** the rule — different providers expose different model name spaces, and silent name reuse would be ambiguous. Capability check is then run against that resolved `(newProviderId, newModelId)` pair. Failure modes:

- New provider entry is missing or `models[]` is empty → `UnknownProvider` / `EmptyModels`.
- The resolved model's CapabilitySet is narrower than the session's `hard` dependencies → `CapabilityMismatch`.

See [Providers (contract)](Providers), [Protocol Adapters](Protocol-Adapters), [Settings Shape § active](Settings-Shape#active).

---

## Audit

- `ModelSwitchRejected` or `ProviderSwitchRejected` audit record with the missing capabilities enumerated.
- Correlation ID threads the command and the rejection diagnostic.

See [Audit Trail](Audit-Trail).

---

## Related pages

- [Hot-Model-Switch](Hot-Model-Switch)
- [Capability Negotiation](Capability-Negotiation)
- [Model Capabilities](Model-Capabilities)
- [Commands (contract)](Commands)
- [Error Model](Error-Model)
