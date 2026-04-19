# Context Assembly

How core builds the LLM request: the system prompt, the message history, the tool manifest, and the contributions from Context Providers. This is a **core subsystem** — extensions plug in through the [Context Providers](../contracts/Context-Providers) contract and through [Hooks](../contracts/Hooks); they do not replace assembly itself.

---

## The output of assembly

The LLM request is a structured object per the provider's protocol (messages, tools, parameters, etc.). Regardless of provider, its logical shape is:

```mermaid
flowchart LR
    System[system messages] --> Req[LLM request]
    History[conversation history] --> Req
    Tools[tool manifest] --> Req
    Ctx[context fragments<br/>from providers] --> Req
    Params["model parameters<br/>temperature, max tokens, etc."] --> Req
```

Assembly is a pure build step from session state + Context Provider contributions to the outgoing request. The transformation is **core-owned** so it is deterministic (modulo non-determinism already inherent to session state, e.g., past tool results).

---

## Where assembly runs

Assembly runs during the `COMPOSE_REQUEST` turn stage of the [Message Loop](../core/Message-Loop). The turn stage has pre/post hook points ([Hooks (contract)](../contracts/Hooks)) that can transform the request after assembly. The order within the turn stage:

1. Core computes the base request (system + history + tool manifest + model parameters).
2. Core resolves Context Provider contributions targeting `COMPOSE_REQUEST`.
3. Core merges contributions per their kind (system message / prompt fragment / resource binding / tool hint).
4. Core applies per-provider context budget enforcement.
5. Pre-stage `transform` hooks may further modify.
6. Post-stage `transform` hooks may further modify.
7. `guard` hooks may block.
8. The request is sent.

Each step is observable via bus events.

---

## What "the base request" contains

| Input | Source |
|---|---|
| System prompt | Bundled default + any system-message Context Providers. |
| Conversation history | Session state — user turns, prior assistant responses, prior tool calls and results. |
| Tool manifest | The registered, active Tools filtered for the current security mode and any SM gating. |
| Model parameters | Session config + SM overrides. |

The base request is the minimum viable LLM call for this turn. Context Providers add; they do not define the base.

---

## Context Provider contributions

Context Providers supply structured inputs. Four kinds (matching the contract):

| Kind | Where it lands in the request |
|---|---|
| `system-message` | Additional system content. |
| `prompt-fragment` | Injected string with a declared insertion point (typically near the user's message). |
| `resource-binding` | A resource from the [Resource Registry](../core/Resource-Registry) referenced by ID; core fetches and inlines per the binding's rule. |
| `tool-hint` | Metadata steering the model toward or away from particular tools (does **not** register new tools). |

Each contribution declares a token budget and a priority. See [Context Providers (contract)](../contracts/Context-Providers).

---

## Budget enforcement

```mermaid
flowchart LR
    Contribs[provider contributions] --> Sort[sort by priority]
    Sort --> Pack[pack within<br/>provider budget]
    Pack --> Fit{fits within<br/>model window?}
    Fit -->|yes| Merge[merge into request]
    Fit -->|no| Compact[compaction fires]
    Compact --> Merge
```

Each Context Provider declares a token budget for its contribution. Core enforces that budget before merge. If the aggregate request exceeds the model's context window, core triggers **compaction** on the conversation history (not on Context Provider output) — see [Compaction and Memory](Compaction-and-Memory).

---

## Priority and conflict

When two Context Providers contribute overlapping content (e.g., both want to set a system message), priority decides precedence:

- Higher `priority` wins for the insertion slot.
- Ties broken by `ownerExtId` lexicographic order for determinism.
- A `conflict` diagnostic emits when two providers compete for the same exclusive slot.

Contributions are **additive** by default. Exclusive-slot contributions (a single system message from a single provider) are rare and explicit in the contract.

---

## Hooks and assembly

Hooks attach at turn-stage boundaries around `COMPOSE_REQUEST`:

- `pre-COMPOSE_REQUEST transform` can adjust session inputs before assembly.
- `post-COMPOSE_REQUEST transform` can adjust the assembled request before send.
- `post-COMPOSE_REQUEST guard` can block the send outright.

Hooks and Context Providers are **distinct** surfaces with different jobs. See the contract pages: [Hooks](../contracts/Hooks), [Context Providers](../contracts/Context-Providers). A hook is an imperative interception; a Context Provider is a structured, budget-bounded content contribution.

---

## SM and assembly

When an SM is attached, each [stage execution](../core/Stage-Executions) runs its own **stage-local LLM transcript**. The composition pipeline above still applies per stage request, with two deliberate differences:

| Input | When stage-local | When session-scope (no SM attached) |
|---|---|---|
| System prompt | The stage's rendered body template (with `ctx` placeholders substituted against the populated [`StageContext`](../contracts/SM-Stage-Lifecycle#stagecontext)). The bundled-default system prompt does **not** apply inside a stage. | Bundled default + any system-message Context Providers. |
| Conversation history | The stage's own `Act` messages so far for this execution. Session message history is **not** replayed into the stage transcript. | Session message history. |
| Tool manifest | Orchestrator-session tool set narrowed by the stage's `allowedTools`, plus the injected completion channel (`completionTool`). | Registered, active Tools filtered for the current security mode. |
| Context Provider contributions | Per their targeting, same as below. | Per their targeting. |

Stage isolation is by construction. A stage that needs prior conversation or a prior stage's output reads it through [`ctx`](../contracts/SM-Stage-Lifecycle#stagecontext), which the SM explicitly populates in `Setup`. Implicit replay would defeat the stage's declared `completionSchema` and `allowedTools` bounds. See [SM Stage Lifecycle § StageContext](../contracts/SM-Stage-Lifecycle#stagecontext) for the `ctx` shape, mutation rules, and parallel-fan-out visibility, and [Stage Executions — Stage-local transcript](../core/Stage-Executions#stage-local-transcript--what-the-llm-sees) for how the transcript is assembled.

The SM does not rewrite the orchestrator's assembled request. Stage-level composition is the mechanism.

See [State Machines](../contracts/State-Machines), [Stage Definitions](../contracts/Stage-Definitions), and [Stage Executions](../core/Stage-Executions).

---

## Security constraints

| Constraint | Reference |
|---|---|
| Env / settings values cannot enter the request except via user input or a `surfacesEnvValues` Context Provider with confirmation. | [LLM Context Isolation](../security/LLM-Context-Isolation) |
| Resource content from MCP or Context Providers is **untrusted**. It may carry prompt injection. | [Resource Registry](../core/Resource-Registry), [LLM Context Isolation](../security/LLM-Context-Isolation) |
| Tool manifest filtering respects the current security mode and allowlist. | [Security Modes](../security/Security-Modes), [Tool Approvals](../security/Tool-Approvals) |

Assembly itself does not gate. It composes. Gating happens upstream (what loads) and downstream (who approves a tool call).

---

## Determinism

Assembly is deterministic given session state + live contributions. What is **not** deterministic:

- The session state itself after user input, tool results, or provider responses.
- Contributions from providers that read live external resources (e.g., a time-of-day resource).
- Summaries generated by compaction. See [Determinism and Ordering](../runtime/Determinism-and-Ordering).

Deterministic workflows should bound Context Provider contributions to deterministic sources.

---

## Failure modes

| Failure | Handling |
|---|---|
| A Context Provider throws during contribution | The provider's contribution is dropped; a `ContextProviderFailed` diagnostic emits; the turn continues if the provider's contract declares `graceful: true`. |
| A resource binding references a missing resource | `ResourceMissing` typed error; the binding's contribution is empty; see [Resource Registry](../core/Resource-Registry). |
| A prompt-fragment references a missing prompt | `PromptMissing` typed error; see [Prompt Registry](../core/Prompt-Registry). |
| Total request exceeds model window after compaction | `ContextOverflow` typed error; attached SM's stage `Assert` decides (fail the attempt) or turn errors. |

See [Error Model](../core/Error-Model).

---

## Related pages

- [Context Providers (concept)](Context-Providers)
- [Context Providers (contract)](../contracts/Context-Providers)
- [Compaction and Memory](Compaction-and-Memory)
- [Message Loop](../core/Message-Loop)
- [Hooks (contract)](../contracts/Hooks)
- [State Machines](../contracts/State-Machines)
- [Prompt Registry](../core/Prompt-Registry)
- [Resource Registry](../core/Resource-Registry)
- [LLM Context Isolation](../security/LLM-Context-Isolation)
- [Determinism and Ordering](../runtime/Determinism-and-Ordering)
