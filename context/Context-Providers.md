# Context Providers

> `contractVersion`: **1.0.0**

The conceptual overview of the 9th extension category — the sanctioned way for extensions to contribute prompt fragments, system messages, resources, and tool hints into the LLM request. See [Context Providers (contract)](../contracts/Context-Providers) for the normative shape.

---

## What problem this solves

Before Context Providers, extensions needing to add content to the LLM request had two bad options:

- Use a transform hook to splice content into the assembled request — imperative, hard to budget, hard to audit.
- Register a tool that the model might call to fetch content — unreliable, depends on the model's cooperation.

Neither is structured. Context Providers are the structured answer: declare what you want to contribute, within what budget; core does the assembly.

---

## The shape of a contribution

```mermaid
classDiagram
    class ContextFragment {
        kind : system-message | prompt-fragment | resource-binding | tool-hint
        content : string
        tokenBudget : int
        priority : int
    }
```

Four kinds. Each fragment declares its own token budget and priority. See [Context Assembly](Context-Assembly) for ordering and clipping rules.

---

## How contributions flow

```mermaid
flowchart LR
    CP[Context Provider] -->|calls| provide["provide(host)"]
    provide -->|returns| Fragments["ContextFragment[]"]
    Fragments -->|feed into| Assembly[context assembly]
    Assembly -->|enforce| Budget[budget enforcement]
    Budget -->|then| Merge[merge into request]
    Merge -->|then| Hooks[post-COMPOSE_REQUEST hooks]
    Hooks -->|result| Send[send to LLM]
```

A Context Provider's `provide(host)` is called during assembly. It returns zero or more fragments; core validates each fragment's `kind` and `tokenBudget`, then merges into the request by descending priority.

---

## Context Providers vs Hooks

Two surfaces, two jobs:

| Aspect | Context Provider | Hook |
|---|---|---|
| Job | Structured content contribution. | Imperative interception. |
| Cardinality | Many; each adds. | Ordered by manifest; each transforms in place. |
| Budget | Declared per fragment. | Not budgeted (transforms work on the whole request). |
| Conflict resolution | Priority-based merge. | Sequence matters. |
| Ideal use | "I want to add project metadata to every request." | "I want to redact secrets from tool args before the tool runs." |

When both would work, prefer a Context Provider. It is structured, budgeted, and auditable.

---

## Hard ban: env / settings / credentials / secrets (Q-6)

**Context Providers may not include env values, `settings.json` content, provider credentials, or secret material in any fragment.** This is unconditional — no opt-in, no capability flag, no session consent.

There is no env-surfacing flag. There is no `capabilities` array. Any fragment that contains forbidden material is rejected at assembly time with a `Validation/ContextContainsForbiddenSource` typed error.

If an extension needs to reference which account it is targeting, it must do so through user-typed input via the [Interaction Protocol](../core/Interaction-Protocol). See [LLM Context Isolation](../security/LLM-Context-Isolation) for the full enforcement model.

---

## What a Context Provider can do

- Return fragments of any of the four kinds in a single `provide()` call.
- Read from the [Resource Registry](../core/Resource-Registry) via `host.resource.read(id)`.
- Look up prompts from the [Prompt Registry](../core/Prompt-Registry) via `host.prompt.lookup(id)`.
- Maintain a state slot for pre-computed summaries (optional; avoids slow `provide()` calls).
- Register prompts and resources for other providers or Commands to reference.

## What a Context Provider cannot do

- Call `host.env.get(name)` — Context Providers do not have env access (see § [Hard ban](#hard-ban-env--settings--credentials--secrets-q-6)).
- Execute tools.
- Drive the Interaction Protocol directly.
- Mutate the request shape outside its declared fragment kind.

---

## Who contributes, who reads

```mermaid
flowchart LR
    CPs[Context Providers] --> provide["provide() → fragments"]
    provide --> Assembly[context assembly]
    Assembly --> LLM[LLM request]

    CPs --> PromptReg[Prompt Registry]
    CPs --> ResReg[Resource Registry]
    PromptReg -.-> Cmd[Commands]
    ResReg -.-> OtherCPs[other Context Providers]
```

A Context Provider can:

- Contribute content directly (via `provide()`).
- Register a prompt in the [Prompt Registry](../core/Prompt-Registry) for Commands or other providers to reference.
- Register a resource in the [Resource Registry](../core/Resource-Registry) for other providers or context assembly to fetch.

This layering lets one provider define stable prompts/resources and another compose them.

---

## Example shapes (illustrative, not normative)

- A **repository-summary provider** that reads the file tree and contributes a `system-message` fragment describing the project's shape.
- A **workflow provider** tied to an SM; contributes a `prompt-fragment` describing the current workflow state at each turn.
- A **rule provider** that contributes a `system-message` with project coding conventions. Pure data; no env / network.
- An **MCP-bridging provider** that exposes a remote document corpus as a resource in the Resource Registry, usable via `resource-binding` fragments from other providers.

These are shapes, not code. The wiki does not prescribe implementation.

---

## What Context Providers are **not**

- **Not hooks.** They cannot intercept arbitrary stages or modify arbitrary parts of the request.
- **Not tools.** They do not execute at the model's request; they contribute regardless of model intent.
- **Not a replacement for the Prompt Registry.** Prompts go in the registry; Context Providers reference them.
- **Not a workflow engine.** SMs are. A Context Provider contributing workflow content is a projection of SM state, not a replacement for SM authority.
- **Not a channel for env / settings surfacing.** See § [Hard ban](#hard-ban-env--settings--credentials--secrets-q-6).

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

---

## Changelog

### 1.0.0 — initial

- Conceptual overview of the Context Provider category, the four fragment kinds (`system-message`, `prompt-fragment`, `resource-binding`, `tool-hint`), and the `provide(host)` surface.
- Per-fragment `tokenBudget` and `priority`; assembly merges by descending priority and clips to budget.
- Hard ban on env / `settings.json` / credentials / secrets in any fragment — see § [Hard ban](#hard-ban-env--settings--credentials--secrets-q-6).
- `ContextProviderFailed` event with `graceful: true` for missing-provider fallback.
