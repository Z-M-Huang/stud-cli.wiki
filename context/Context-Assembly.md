# Context Assembly

How core builds the LLM request: the system prompt, the message history, the tool manifest, and the contributions from Context Providers. This is a **core subsystem** — extensions plug in through the [Context Providers](Context-Providers) contract and through [Hooks](Hooks); they do not replace assembly itself.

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

Assembly runs during the `COMPOSE_REQUEST` turn stage of the [Message Loop](Message-Loop). The turn stage has pre/post hook points ([Hooks (contract)](Hooks)) that can transform the request after assembly. The order within the turn stage:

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
| System prompt | Any `system-message` Context Provider contributions, merged into a single string. The bundled [SystemPromptFile](System-Prompt-File) is one such CP and is the path for both the shipped default text (written to `~/.stud/system.md` on first-run setup) and the user's own edits. The merged string is delivered to the protocol adapter as the `system` argument — see [Protocol Adapters § Narrow adapter surface](Protocol-Adapters#narrow-adapter-surface). |
| Conversation history | Session state — user turns, prior assistant responses (including thinking blocks when Anthropic `defaultParams.sendReasoning: true`), prior tool calls and results. |
| Tool manifest | The registered, active Tools filtered for the current security mode and any SM gating. |
| Model parameters | Assembled at request time from two layers, lowest to highest precedence: provider `defaultParams` (per [Provider Params](Provider-Params)) ← session/runtime overrides set via `--param` (see [Launch Arguments](Launch-Arguments)) or the `/params` slash command. **SM-stage-local params are out of scope in v1** — stage executions inherit the orchestrator's effective params bag per [Stage Definitions](Stage-Definitions). |

The single `system` argument delivered to the adapter is the canonical source. **OpenAI's `systemMessageMode: "remove"` and `instructions` interact with this surface**: `remove` would omit the assembled system layer entirely (loud diagnostic; **rejected** when the system layer is load-bearing — i.e., when an SM stage body or a `system-message` Context Provider contribution is present). The OpenAI `instructions` field is reserved (see [OpenAI-Compatible](OpenAI-Compatible#native-fields)) so it does not become a second system-prompt surface that bypasses Context Assembly.

The base request is the minimum viable LLM call for this turn. Context Providers add; they do not define the base.

---

## Context Provider contributions

Context Providers supply structured inputs. Four kinds (matching the contract):

| Kind | Where it lands in the request |
|---|---|
| `system-message` | Additional system content. |
| `prompt-fragment` | Injected string with a declared insertion point (typically near the user's message). |
| `resource-binding` | A resource from the [Resource Registry](Resource-Registry) referenced by ID; core fetches and inlines per the binding's rule. |
| `tool-hint` | Metadata steering the model toward or away from particular tools (does **not** register new tools). |

Each contribution declares a token budget and a priority. See [Context Providers (contract)](Context-Providers).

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

## Cache prefix

The leading slice of the assembled request — `system` plus `tool definitions` — is the **stable cache prefix**. Adapters lock it with a provider-native cache breakpoint so the static prefix can be reused turn after turn while the model only re-reads the rolling history. The full strategy, breakpoint placement, invalidation triggers, and per-provider rendering live in [Prompt Caching](Prompt-Caching).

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

Hooks and Context Providers are **distinct** surfaces with different jobs. See the contract pages: [Hooks](Hooks), [Context Providers](Context-Providers). A hook is an imperative interception; a Context Provider is a structured, budget-bounded content contribution.

---

## SM and assembly

When an SM is attached, each [stage execution](Stage-Executions) runs its own **stage-local LLM transcript**. The composition pipeline above still applies per stage request, with two deliberate differences:

| Input | When stage-local | When session-scope (no SM attached) |
|---|---|---|
| System prompt | The stage's rendered body template (with `ctx` placeholders substituted against the populated [`StageContext`](SM-Stage-Lifecycle#stagecontext)). Session-scope `system-message` contributions (including [SystemPromptFile](System-Prompt-File)) do **not** apply inside a stage. | Any `system-message` Context Provider contributions (including [SystemPromptFile](System-Prompt-File)), merged into the `system` argument delivered to the adapter. |
| Conversation history | The stage's own `Act` messages so far for this execution. Session message history is **not** replayed into the stage transcript. | Session message history. |
| Tool manifest | Orchestrator-session tool set narrowed by the stage's `allowedTools`, plus the injected completion channel (`completionTool`). | Registered, active Tools filtered for the current security mode. |
| Context Provider contributions | Per their targeting, same as below. | Per their targeting. |

Stage isolation is by construction. A stage that needs prior conversation or a prior stage's output reads it through [`ctx`](SM-Stage-Lifecycle#stagecontext), which the SM explicitly populates in `Setup`. Implicit replay would defeat the stage's declared `completionSchema` and `allowedTools` bounds. See [SM Stage Lifecycle § StageContext](SM-Stage-Lifecycle#stagecontext) for the `ctx` shape, mutation rules, and parallel-fan-out visibility, and [Stage Executions — Stage-local transcript](Stage-Executions#stage-local-transcript--what-the-llm-sees) for how the transcript is assembled.

The SM does not rewrite the orchestrator's assembled request. Stage-level composition is the mechanism.

See [State Machines](State-Machines), [Stage Definitions](Stage-Definitions), and [Stage Executions](Stage-Executions).

---

## Security constraints

| Constraint | Reference |
|---|---|
| Env / `settings.json` / credentials / secrets cannot enter the request. Hard ban; the only sanctioned path is user-typed input. | [LLM Context Isolation](LLM-Context-Isolation) |
| Resource content from MCP or Context Providers is **untrusted**. It may carry prompt injection. | [Resource Registry](Resource-Registry), [LLM Context Isolation](LLM-Context-Isolation) |
| Tool manifest filtering respects the current security mode and allowlist. | [Security Modes](Security-Modes), [Tool Approvals](Tool-Approvals) |

Assembly itself does not gate. It composes. Gating happens upstream (what loads) and downstream (who approves a tool call).

---

## Determinism

Assembly is deterministic given session state + live contributions. What is **not** deterministic:

- The session state itself after user input, tool results, or provider responses.
- Contributions from providers that read live external resources (e.g., a time-of-day resource).
- Summaries generated by compaction. See [Determinism and Ordering](Determinism-and-Ordering).

Deterministic workflows should bound Context Provider contributions to deterministic sources.

---

## Failure modes

| Failure | Handling |
|---|---|
| A Context Provider throws during contribution | The provider's contribution is dropped; a `ContextProviderFailed` diagnostic emits; the turn continues if the provider's contract declares `graceful: true`. |
| A resource binding references a missing resource | `ResourceMissing` typed error; the binding's contribution is empty; see [Resource Registry](Resource-Registry). |
| A prompt-fragment references a missing prompt | `PromptMissing` typed error; see [Prompt Registry](Prompt-Registry). |
| Total request exceeds model window after compaction | `ContextOverflow` typed error; attached SM's stage `Assert` decides (fail the attempt) or turn errors. |

See [Error Model](Error-Model).

---

## Related pages

- [Context Providers (concept)](Context-Providers-Overview)
- [Context Providers (contract)](Context-Providers)
- [Compaction and Memory](Compaction-and-Memory)
- [Message Loop](Message-Loop)
- [Hooks (contract)](Hooks)
- [State Machines](State-Machines)
- [Prompt Registry](Prompt-Registry)
- [Resource Registry](Resource-Registry)
- [LLM Context Isolation](LLM-Context-Isolation)
- [Determinism and Ordering](Determinism-and-Ordering)
