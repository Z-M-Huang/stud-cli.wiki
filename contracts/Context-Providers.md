# Context Providers

Context Provider extensions **contribute content** to the LLM request: prompt fragments, system messages, context snippets, resource references. They are the sanctioned inputs to core-owned [Context Assembly](../context/Context-Assembly).

> `contractVersion`: **1.0.0**

---

## Intent

Every turn assembles a prompt from several sources: system prompt, message history, tool schemas, user-contributed context (open file, repo tree, selected text), cached summaries. The set is open — different projects want different things in the request — but assembly is a core concern. Fanning that out to arbitrary extensions would destabilize prompt shape.

Context Providers are the reconciliation: structured, capability-declared contributors that core composes into the final request. Extensions that want to shape the prompt **must** go through this contract, not through a generic request-mutation hook.

---

## Context Providers vs Hooks

Both Context Providers and [Hooks](Hooks) can land content in the LLM request. They are complementary surfaces, not alternatives — the distinction is the **guarantee** each carries.

A `COMPOSE_REQUEST` transform hook **may** introduce new request content: that is what a transform hook does ([Message Loop § COMPOSE_REQUEST](../core/Message-Loop#compose_request), [Hooks contract](Hooks)). A Context Provider contributes through the core [context assembly](../context/Context-Assembly) pipeline, which enforces token budget, priority, contribution-kind typing, and capability flags (including whether the contribution may surface env or settings values).

| If the extension wants to… | Use… | Why |
|---|---|---|
| Contribute content that must be budget-bounded, priority-ranked, capability-declared, and audited as a named source (prompt fragments, context snippets, system messages, resource bindings, tool hints) | **Context Provider** | The contract's `budget`, `priority`, `contribution`, and `capabilities` fields are what core reads during assembly. Env/settings surfacing is gated here; the user's `allowSurfacingEnv` session opt-in applies only to Context Providers. |
| Observe, audit, or enforce policy around the request without changing its content | **Hook** (observer or guard) | Hooks at `COMPOSE_REQUEST` see the composed request without having to author content. |
| Transform stage data that is not the LLM request (e.g., normalize an input payload in `RECEIVE_INPUT`, mask a render payload in `RENDER`) | **Hook** (transform, on a non-request stage) | The transform surface is category-general, not Context-Provider-shaped. |
| Rewrite the composed request imperatively — reshape, append, or remove — **without** budget, priority, contribution-kind, or capability accounting | **Hook** (transform, on `COMPOSE_REQUEST`) | Hooks run on the already-assembled request. They bypass Context Provider budget and capability audits. |

Transform hooks on `COMPOSE_REQUEST` are powerful and explicitly permitted: they see the final composed request and may rewrite any part of it, including adding new content. They are **not** subject to the Context Provider budget/priority/capability pipeline — and that is the load-bearing trade-off. A hook that injects env values into the request is **not** audited as a `surfacesEnvValues` provider; a reviewer sees only that a transform hook ran.

Prefer a Context Provider whenever the content is structured (fits one of the four [contribution kinds](#contribution-kinds)), budget-bounded, or sourced from a surface the user should be able to see declared (env, settings, network, filesystem). Reach for a `COMPOSE_REQUEST` transform hook only for imperative, request-shape-level rewrites where the Context Provider guarantees are not needed or do not fit.

---

## Contract shape

```mermaid
classDiagram
    class ContextProviderContract {
        kind : "ContextProvider"
        contractVersion : SemVer
        requiredCoreVersion : SemVerRange
        configSchema : JSONSchema
        loadedCardinality : unlimited
        activeCardinality : unlimited
        stateSlot : optional
        validationSeverity : conditional
        discoveryRules : DiscoveryRules
        reloadBehavior : between-turns
        targetStage : StageTarget
        contribution : ContributionKind
        budget : Budget
        capabilities : ContextCapabilities
    }
    class ContributionKind {
        kind : prompt-fragment | system-message | resource-binding | tool-hint
    }
    class Budget {
        maxTokens : int
        priority : int
    }
    class ContextCapabilities {
        surfacesEnvValues : bool
        surfacesSettingsValues : bool
        readsLocalFiles : bool
        callsNetwork : bool
    }
    ContextProviderContract --> ContributionKind
    ContextProviderContract --> Budget
    ContextProviderContract --> ContextCapabilities
```

---

## Contribution kinds

| Kind | Meaning |
|---|---|
| `prompt-fragment` | A chunk added to the message history or user-context section. |
| `system-message` | A string injected into the system-prompt layer. |
| `resource-binding` | A pointer to an entry in the [Resource Registry](../core/Resource-Registry); core assembles its content. |
| `tool-hint` | A structured hint about tool availability or expected usage. |

A single Context Provider may declare one kind. An extension that wants to contribute multiple kinds declares multiple Context Providers.

---

## Budget

Every contribution declares a **token budget** and a **priority**:

- `maxTokens` — upper bound on the contribution's size after assembly. Core truncates contributions that exceed their declared budget.
- `priority` — tiebreaker when the overall context window is tight. Higher priority wins; ties drop in provider-id order.

Core does not give any provider an unbounded share of the context window. See [Context Assembly](../context/Context-Assembly) and [Compaction and Memory](../context/Compaction-and-Memory).

---

## Capability flags (load-bearing)

The `capabilities` flags are load-bearing for security:

| Flag | Meaning |
|---|---|
| `surfacesEnvValues` | The provider resolves environment values and may include them in its contribution. |
| `surfacesSettingsValues` | The provider may include values from `settings.json`. |
| `readsLocalFiles` | The provider reads project or global files. |
| `callsNetwork` | The provider reaches the network. |

A provider that did not declare `surfacesEnvValues` is **forbidden** from calling `host.env.get(name)` during contribution assembly. Validation rejects a declared capability the provider does not use; runtime audits any actual use against the declaration.

**If `surfacesEnvValues` or `surfacesSettingsValues` is true**, the contribution is subject to additional user confirmation at the session boundary — the user must explicitly allow this provider to surface those values to the LLM. See [LLM Context Isolation](../security/LLM-Context-Isolation).

---

## Configuration schema

Every Context Provider's `configSchema` must accept:

| Field | Meaning |
|---|---|
| `enabled` | Whether the provider participates. |
| `maxTokens` | Override the contract's declared budget (within the contract's ceiling). |
| `priority` | Override the contract's declared priority. |
| `allowSurfacingEnv` | User-side opt-in for providers that declare `surfacesEnvValues`. Required true at the session level to permit surfacing. |

Plus provider-specific options.

---

## Target stage

A Context Provider declares the **stage** at which it contributes. v1 supports:

| Stage | What the provider contributes into |
|---|---|
| `COMPOSE_REQUEST` | System prompt and message history sections. |
| `RENDER` | User-visible context panels (not sent to the LLM). |

`RENDER` contributions are displayed to the user but do not enter the LLM request. They are the right place for "here is what stud-cli thinks the repo tree looks like" without spending tokens.

---

## Lifecycle

| Phase | Provider responsibilities |
|---|---|
| `init` | Validate config; claim resources needed to produce contributions. |
| `activate` | Register with the context assembly surface. |
| `deactivate` | Finish in-flight contribution preparations; refuse new calls. |
| `dispose` | Release resources. Idempotent. |

Contribution assembly is synchronous with the stage it targets. A slow provider blocks assembly. Heavy work belongs in a state slot (pre-computed summaries) rather than in the synchronous path.

---

## Cardinality

Loaded: **unlimited**.

Active: **unlimited**. Every loaded provider contributes per turn, subject to budget.

---

## State slot

Optional. Typical uses:

- Cached summaries of expensive-to-recompute content (repo tree, issue list).
- Last-computed signatures so a provider can short-circuit identical work on repeat turns.

See [Extension State](Extension-State). A Context Provider's state slot is subject to the same no-secrets rule as every slot — cached env values belong nowhere.

---

## Validation severity

**Conditional:**

| Situation | Severity |
|---|---|
| Provider declared as feeding a critical stage | **critical** |
| Provider feeds a non-critical stage | **optional** |

A "critical stage" is declared at the session level (e.g., a workflow that requires the repo-tree provider to function). Config escalates as needed.

---

## Discovery path

Context Providers live in a `context-providers/` folder under each [configuration scope](../runtime/Configuration-Scopes) layer:

| Layer | Location |
|---|---|
| Bundled | Ships with the package. |
| Global | `~/.stud/context-providers/…` |
| Project | `<cwd>/.stud/context-providers/…` |

---

## Ordering

Context Providers are **unordered** at the contract level. Budget and priority determine which contributions survive when the window is tight; order within a contribution section is assembly-time (see [Context Assembly](../context/Context-Assembly)).

---

## Reload behavior

`reloadBehavior: between-turns`. Reloading a Context Provider mid-turn would change the composed request after the LLM has started responding.

---

## Interaction with core

A Context Provider reads and writes only through the [Host API](../core/Host-API):

- `host.context.contribute(…)` — the contribution surface on the assembly path.
- `host.env.get(name)` — only when the contract declares `surfacesEnvValues`.
- `host.resource.read(id)` — fetch resource surfaces from the [Resource Registry](../core/Resource-Registry).
- `host.prompt.lookup(id)` — fetch prompt surfaces from the [Prompt Registry](../core/Prompt-Registry).
- `host.audit` — every env-surfacing contribution is audited with the value's **reference**, not its content.

A Context Provider does not:

- Execute tools.
- Drive the Interaction Protocol directly (user confirmation for env surfacing is handled by core at session start, not per-turn).
- Mutate the request shape outside its declared contribution kind.

---

## Security notes

- **Capability flags are the boundary, not redaction.** An extension that secretly surfaces env values is violating the contract; runtime audits catch it, but the first line of defense is that the provider's contract made its intent visible.
- **`RENDER` contributions never enter the LLM request.** Providers that want to display sensitive-adjacent information to the user without sending it to the model target `RENDER`.
- **Budget exhaustion is not a security control.** Truncation is an assembly detail; trimming at the tail of a contribution that contained a secret does not make it safe.
- **User confirmation for env surfacing is session-scoped.** An `allowSurfacingEnv: true` at session start applies to every turn of that session. It is not per-turn; users are informed of that at the prompt.

See [LLM Context Isolation](../security/LLM-Context-Isolation).

---

## Related pages

- [Context Assembly](../context/Context-Assembly)
- [Context Providers conceptual overview](../context/Context-Providers)
- [Compaction and Memory](../context/Compaction-and-Memory)
- [LLM Context Isolation](../security/LLM-Context-Isolation)
- [Prompt Registry](../core/Prompt-Registry)
- [Resource Registry](../core/Resource-Registry)

---

## Changelog

### 1.0.0 — initial
- Context Provider contract as documented above. Four contribution kinds; budget + priority; capability flags for env/settings/file/network; two stage targets (`COMPOSE_REQUEST`, `RENDER`).
