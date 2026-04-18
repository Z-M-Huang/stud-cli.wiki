# Context Providers

The conceptual overview of the 9th extension category — the sanctioned way for extensions to contribute prompt fragments, system messages, resources, and tool hints into the LLM request. See [Context Providers (contract)](../contracts/Context-Providers) for the normative shape.

---

## What problem this solves

Before Context Providers, extensions needing to add content to the LLM request had two bad options:

- Use a transform hook to splice content into the assembled request — imperative, hard to budget, hard to audit.
- Register a tool that the model might call to fetch content — unreliable, depends on the model's cooperation.

Neither is structured. Context Providers are the structured answer: declare what you want to contribute, when, and within what budget; core does the assembly.

---

## The shape of a contribution

```mermaid
classDiagram
    class Contribution {
        kind : system-message | prompt-fragment | resource-binding | tool-hint
        target : COMPOSE_REQUEST | RENDER
        budget : tokens
        priority : int
        content : ContributionContent
    }
```

Four kinds; two stage targets. See [Context Assembly](Context-Assembly) for what lands where.

---

## How contributions flow

```mermaid
flowchart LR
    CP[Context Provider] --> Contrib[contribution]
    Contrib --> Assembly[context assembly]
    Assembly --> Budget[budget enforcement]
    Budget --> Merge[merge into request]
    Merge --> Hooks[post-COMPOSE_REQUEST hooks]
    Hooks --> Send[send to LLM]
```

A Context Provider's `onAssemble` (or equivalent contract surface) is called during assembly. It returns zero or more contributions; core does the merging.

---

## Context Providers vs Hooks

Two surfaces, two jobs:

| Aspect | Context Provider | Hook |
|---|---|---|
| Job | Structured content contribution. | Imperative interception. |
| Cardinality | Many; each adds. | Ordered by manifest; each transforms in place. |
| Budget | Declared per contribution. | Not budgeted (transforms work on the whole request). |
| Conflict resolution | Priority-based merge. | Sequence matters. |
| Ideal use | "I want to add project metadata to every request." | "I want to redact secrets from tool args before the tool runs." |

When both would work, prefer a Context Provider. It is structured, budgeted, and auditable.

---

## What a Context Provider can declare

| Capability flag | Effect |
|---|---|
| `surfacesEnvValues` | Allowed to surface env values if the session granted `allowSurfacingEnv`. |
| `surfacesSettingsValues` | Allowed to surface `settings.json` internals. |
| `readsLocalFiles` | Reads files the user can read (informational; no runtime gate). |
| `callsNetwork` | May reach the network during contribution (informational). |
| `graceful` | Failing contributions are dropped rather than aborting the turn. |

See [Context Providers (contract)](../contracts/Context-Providers).

Env / settings surfacing is also gated by [LLM Context Isolation](../security/LLM-Context-Isolation) — capability flag + session consent + confirmation.

---

## Who contributes, who reads

```mermaid
flowchart LR
    CPs[Context Providers] --> Reg[registries]
    Reg --> Assembly[context assembly]
    Assembly --> LLM[LLM request]

    CPs --> PromptReg[Prompt Registry]
    CPs --> ResReg[Resource Registry]
    PromptReg -.-> Cmd[Commands]
    ResReg -.-> OtherCPs[other Context Providers]
```

A Context Provider can:

- Contribute content directly (via `onAssemble`).
- Register a prompt in the [Prompt Registry](../core/Prompt-Registry) for Commands or other providers to reference.
- Register a resource in the [Resource Registry](../core/Resource-Registry) for other providers or context assembly to fetch.

This layering lets one provider define stable prompts/resources and another compose them.

---

## Example shapes (illustrative, not normative)

- A **repository-summary provider** that reads the file tree and contributes a system message describing the project's shape. Declares `readsLocalFiles: true`.
- A **workflow provider** tied to an SM; contributes a prompt fragment describing the current workflow state at each turn.
- A **rule provider** that contributes a system-message with project coding conventions. Pure data; no env / network.
- An **MCP-bridging provider** that exposes a remote document corpus as a resource in the Resource Registry, usable via resource-binding contributions from other providers.

These are shapes, not code. The wiki does not prescribe implementation.

---

## What Context Providers are **not**

- **Not hooks.** They cannot intercept arbitrary stages or modify arbitrary parts of the request.
- **Not tools.** They do not execute at the model's request; they contribute regardless of model intent.
- **Not a replacement for the Prompt Registry.** Prompts go in the registry; Context Providers reference them.
- **Not a workflow engine.** SMs are. A Context Provider contributing workflow content is a projection of SM state, not a replacement for SM authority.

---

## Determinism

A deterministic workflow should prefer Context Providers whose contributions are pure functions of session state. A provider that reaches the network on every turn introduces non-determinism; that is a workflow choice, not a core limitation.

See [Determinism and Ordering](../runtime/Determinism-and-Ordering).

---

## Related pages

- [Context Providers (contract)](../contracts/Context-Providers)
- [Context Assembly](Context-Assembly)
- [Compaction and Memory](Compaction-and-Memory)
- [Hooks (contract)](../contracts/Hooks)
- [Prompt Registry](../core/Prompt-Registry)
- [Resource Registry](../core/Resource-Registry)
- [LLM Context Isolation](../security/LLM-Context-Isolation)
- [State Machines](../contracts/State-Machines)
