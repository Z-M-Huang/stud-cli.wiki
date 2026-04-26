# Context Providers

Context Provider extensions **contribute content** to the LLM request: prompt fragments, system messages, context snippets, resource references. They are the sanctioned inputs to core-owned [Context Assembly](../context/Context-Assembly).

> `contractVersion`: **1.0.0**

---

## Intent

Every turn assembles a prompt from several sources: system prompt, message history, tool schemas, user-contributed context (open file, repo tree, selected text), cached summaries. The set is open — different projects want different things in the request — but assembly is a core concern. Fanning that out to arbitrary extensions would destabilize prompt shape.

Context Providers are the reconciliation: structured contributors that core composes into the final request. Extensions that want to shape the prompt **must** go through this contract, not through a generic request-mutation hook.

---

## Context Providers vs Hooks

Both Context Providers and [Hooks](Hooks) can land content in the LLM request. They are complementary surfaces, not alternatives — the distinction is the **guarantee** each carries.

A `COMPOSE_REQUEST` transform hook **may** introduce new request content: that is what a transform hook does ([Message Loop § COMPOSE_REQUEST](../core/Message-Loop#compose_request), [Hooks contract](Hooks)). A Context Provider contributes through the core [context assembly](../context/Context-Assembly) pipeline, which enforces token budget, priority, and contribution-kind typing.

| If the extension wants to… | Use… | Why |
|---|---|---|
| Contribute content that must be budget-bounded, priority-ranked, and audited as a named source (prompt fragments, context snippets, system messages, resource bindings, tool hints) | **Context Provider** | The contract's `provide()` function and the four fragment kinds are what core reads during assembly. |
| Observe, audit, or enforce policy around the request without changing its content | **Hook** (observer or guard) | Hooks at `COMPOSE_REQUEST` see the composed request without having to author content. |
| Transform stage data that is not the LLM request (e.g., normalize an input payload in `RECEIVE_INPUT`, mask a render payload in `RENDER`) | **Hook** (transform, on a non-request stage) | The transform surface is category-general, not Context-Provider-shaped. |
| Rewrite the composed request imperatively — reshape, append, or remove — **without** budget, priority, or contribution-kind accounting | **Hook** (transform, on `COMPOSE_REQUEST`) | Hooks run on the already-assembled request. They bypass Context Provider budget audits. |

---

## Hard ban: env / settings / credentials / secrets (Q-6)

**Env values, `settings.json` content, provider credentials, and secrets must not enter the LLM prompt under any condition.** This is a hard ban enforced at Context Assembly, not an opt-in capability flag.

There is no env-surfacing flag on this contract. There is no `capabilities` array. There is no session-consent path for env surfacing via Context Providers. Any fragment whose content contains env values, `settings.json` internals, provider credentials, or secret material is rejected at assembly time with a `Validation/ContextContainsForbiddenSource` typed error.

MCP resource content flows via MCP trust (see [LLM Context Isolation](../security/LLM-Context-Isolation)); it does not bypass this ban.

See [LLM Context Isolation](../security/LLM-Context-Isolation) for the full invariant and enforcement detail.

---

## Contract shape

```mermaid
classDiagram
    class ContextProviderContract {
        kind : "ContextProvider"
        loadedCardinality : "unlimited"
        activeCardinality : "unlimited"
        provide(host) : ContextFragment[]
    }
    class ContextFragment {
        kind : FragmentKind
        content : string
        tokenBudget : int
        priority : int
    }
    class FragmentKind {
        one of: system-message
        prompt-fragment
        resource-binding
        tool-hint
    }
    ContextProviderContract --> ContextFragment : "provide() returns"
    ContextFragment --> FragmentKind : "kind is"
```

The contract specialises the meta-shape (see [Contract Pattern](Contract-Pattern)) with a `provide(host)` function that returns zero or more `ContextFragment`s. Both cardinality axes are `unlimited`. There is no `capabilities` array (see § [Hard ban](#hard-ban-env--settings--credentials--secrets-q-6)).

---

## Fragment kinds

| Kind | Meaning |
|---|---|
| `prompt-fragment` | A chunk added to the message history or user-context section. |
| `system-message` | A string injected into the system-prompt layer. |
| `resource-binding` | A pointer to an entry in the [Resource Registry](../core/Resource-Registry); core assembles its content. |
| `tool-hint` | A structured hint about tool availability or expected usage. |

A single `provide()` call may return fragments of mixed kinds. The frozen `FRAGMENT_KINDS` array enumerates all four values for runtime validation.

---

## Budget and priority

Every fragment declares a **token budget** and a **priority**:

- `tokenBudget` — non-negative upper bound on the fragment's token cost. Core clips to this budget during assembly. Must be ≥ 0; a negative value is rejected with `Validation/FragmentBudgetNegative`.
- `priority` — integer priority; higher wins when the overall context window is tight. Ties break in provider-registration order.

Core does not give any provider an unbounded share of the context window. See [Context Assembly](../context/Context-Assembly) and [Compaction and Memory](../context/Compaction-and-Memory).

---

## Configuration schema

Every Context Provider's `configSchema` must accept at minimum `enabled`. Individual providers extend this base with provider-specific fields.

| Field | Meaning |
|---|---|
| `enabled` | Whether the provider participates in context assembly. |

Core ships a base config schema that validates this minimum shape; provider-specific extensions add their own fields on top.

---

## provide() contract

`provide(host)` is called during Context Assembly at the `COMPOSE_REQUEST` stage. It:

- Returns zero or more `ContextFragment` values.
- Must not return fragments containing env values, `settings.json` internals, provider credentials, or secret material — see § [Hard ban](#hard-ban-env--settings--credentials--secrets-q-6).
- Must not produce side effects visible outside the current turn.
- Is on the synchronous assembly path; heavy work belongs in a state slot (pre-computed summaries).

Validation errors raised by core at assembly time:

| Error | Code | When |
|---|---|---|
| `Validation` | `FragmentKindInvalid` | `kind` is not one of the four permitted values. |
| `Validation` | `FragmentBudgetNegative` | `tokenBudget` is negative. |
| `Validation` | `ContextContainsForbiddenSource` | Fragment contains env, settings, credential, or secret material. |

---

## Lifecycle

| Phase | Provider responsibilities |
|---|---|
| `init` | Validate config; claim resources needed to produce contributions. |
| `activate` | Register with the context assembly surface. |
| `deactivate` | Finish in-flight contribution preparations; refuse new calls. |
| `dispose` | Release resources. Idempotent. |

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

## Discovery path

Context Providers live in a `context-providers/` folder under each [configuration scope](../runtime/Configuration-Scopes) layer:

| Layer | Location |
|---|---|
| Bundled | Ships with the package. |
| Global | `~/.stud/context-providers/…` |
| Project | `<cwd>/.stud/context-providers/…` |

---

## Reload behavior

`reloadBehavior: between-turns`. Reloading a Context Provider mid-turn would change the composed request after the LLM has started responding.

---

## Interaction with core

A Context Provider reads and writes only through the [Host API](../core/Host-API):

- `host.resource.read(id)` — fetch resource entries from the [Resource Registry](../core/Resource-Registry).
- `host.prompt.lookup(id)` — fetch prompt surfaces from the [Prompt Registry](../core/Prompt-Registry).
- `host.audit` — contribution activity is audited with fragment metadata.

A Context Provider does **not**:

- Call `host.env.get(name)` — Context Providers do not have env access (see § [Hard ban](#hard-ban-env--settings--credentials--secrets-q-6)).
- Execute tools.
- Drive the Interaction Protocol directly.
- Mutate the request shape outside its declared fragment kind.

---

## Security notes

- **The hard ban is unconditional.** There is no opt-in, no session consent, no capability flag. Env / settings / credential / secret material must not appear in any fragment under any circumstance.
- **Budget exhaustion is not a security control.** Truncation is an assembly detail; trimming the tail of a fragment that contained a secret does not make it safe.
- **No `capabilities` array.** The Q-6 resolution removed the capability enum entirely. Any prior reference to env-surfacing flags or session-consent fields on this contract is superseded.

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

- Context Provider contract as documented above. Four fragment kinds; per-fragment `tokenBudget` + `priority`; `provide(host)` function.
- No `capabilities` array. Hard ban on env / `settings.json` / credentials / secrets in any fragment — see § [Hard ban](#hard-ban-env--settings--credentials--secrets-q-6).
- MCP resource content flows via [MCP trust](../security/MCP-Trust), not a Context Provider capability.
- No `targetStage` field — Context Providers always contribute to `COMPOSE_REQUEST`.
- No `validationSeverity` field — failed Context Providers are disabled per the categorical fail-disabled model.
