# Prompt Caching

How stud-cli reuses the static slice of an LLM request across turns to cut tokens, latency, and cost. Core selects the cacheable shape during [Context Assembly](Context-Assembly); each [Protocol Adapter](Protocol-Adapters) renders the breakpoint per its wire shape. Caching is **always-on** for any provider that advertises support and is **not user-configurable**.

---

## Strategy in one sentence

Lock `system + tools` as the static cache prefix and rely on each provider's native caching to extend the prefix through conversation history as turns accumulate.

---

## The two-layer cache

```mermaid
flowchart LR
    Sys[system layer] --> Static[static cache prefix]
    Tools[tool definitions] --> Static
    Static --> Adapter[protocol adapter]
    Hist[conversation history] --> Rolling[rolling cache]
    Rolling --> Adapter
    Adapter --> Wire[provider wire request]
```

| Layer | What it covers | How it is locked |
|---|---|---|
| **Static** | `system` (the merged system-prompt layer from `system-message` Context Providers — see [Context Assembly](Context-Assembly)) plus `tool definitions` (registered, active Tools filtered by security mode and SM gating, including [MCP](MCP)-discovered tools). | Per-provider explicit mechanism: Anthropic explicit `cache_control: { type: "ephemeral" }` on the last system content block; OpenAI byte-stable serialization plus optional `prompt_cache_key`; Gemini 2.5+ `systemInstruction` covered by implicit caching. |
| **Rolling** | Conversation history (user turns, assistant responses, tool calls, tool results) for completed turns. | Each provider extends its own cache forward as turns land. Core does not hand-place a marker on the most recent message. |

The user message that triggered turn N's response is in the cached prefix on turn N+1 because the provider extends its cache forward as the prefix repeats — not because core relocates a marker.

---

## Per-provider mapping

| Provider | Static-layer mechanism | Rolling-layer mechanism | Constraints to respect |
|---|---|---|---|
| [Anthropic](Anthropic) | `system` rendered as content blocks (not a flat string); one explicit `cache_control: { type: "ephemeral" }` on the last system content block. Per Anthropic's `tools → system → messages` cache hierarchy, this single marker covers `tools + system`. | Anthropic top-level automatic caching extends the cached prefix through history as turns accumulate. | Maximum **4** explicit breakpoints. ~20-block lookback per breakpoint. Exact-prefix matching. Default TTL 5 minutes; 1-hour TTL available as an opt-in. Per-model minimum cacheable prefix size. |
| [OpenAI-Compatible](OpenAI-Compatible) | Adapter keeps the prefix byte-stable (canonical JSON ordering, deterministic field order). Forwards `prompt_cache_key` for routing stability across replicas, and `prompt_cache_retention` where the deployment exposes it. | Automatic prefix caching on supported models — no in-band markers. | The Responses API uses top-level `instructions`; Chat Completions uses a synthetic `{role: "system", content}` message prepended to `messages`. Cache hits reported via `usage.prompt_tokens_details.cached_tokens`. |
| [Gemini](Gemini) | `systemInstruction` field carries the system layer. | Gemini 2.5+ implicit caching covers the rolling layer at no in-band cost. | Explicit `cachedContents` API (named cache resources with TTL) is a v1 scope decision to defer; implicit caching is the active mechanism. |

Providers whose backend cannot honor a stable prefix at all declare `promptCaching: absent` in [Model Capabilities](Model-Capabilities); the adapter places no markers and relies on neither layer.

---

## Invalidation triggers

Cache markers, probe state, and any forwarded `prompt_cache_key` are keyed by the active `(providerId, modelId)` pair. A switch to a different pair starts fresh on a different cache slot; the prior pair's slot remains warm at the backend until its TTL expires.

| Event | Static layer | Rolling layer |
|---|---|---|
| Active tool set changes (extension reload, SM activation/deactivation that narrows the manifest, MCP server adding/removing tools — see [MCP § Lifecycle events](MCP#observability)) | invalidates | unaffected directly; re-warmed naturally on the next turn behind the new static layer |
| `system-message` Context Provider contribution changes (e.g., user edits `~/.stud/system.md` between turns) | invalidates | unaffected directly |
| `/model <name>` switches the active model within the current provider | new `(providerId, modelId)` pair → cold cache slot for the next turn; the prior model's slot stays warm at the backend until TTL | same — cold under the new pair until re-warmed |
| `/provider <id>` switches the active provider | new `(providerId, modelId)` pair → cold cache slot | same — cold until re-warmed |
| Security mode change | does not occur — mode is session-fixed; new mode means new session | n/a |
| [Compaction](Compaction-and-Memory) rewrites history | unaffected — the static layer sits ahead of compaction's blast radius | invalidates for the next turn; the turn after re-warms naturally |
| New user turn | unaffected | extended by the provider's native mechanism |
| Wire-affecting [provider params](Provider-Params) mutation (via `--param` at launch or `/params` mid-session) — any field in `defaultParams` (common bucket or adapter-native bucket) | invalidates the static layer for the next turn; the turn after re-warms | unaffected directly; re-warmed naturally behind the new static layer |
| **Stream gates** (`passReasoningToLoop`, `emitStepMarkers`) | does not occur — gates are inbound-stream filters, do not affect the wire | does not occur |
| **Anthropic `sendReasoning` change** between turns (rare; usually pinned at provider config) | invalidates — reasoning blocks are part of the assistant message and shape the rolling prefix | invalidates for the next turn; the turn after re-warms |

---

## SM stage transcripts

Stage executions run their own [stage-local LLM transcript](Stage-Executions#stage-local-transcript--what-the-llm-sees), with their own system prompt (the rendered stage body template) and a narrowed tool manifest. The two-layer strategy applies **per transcript**:

- The stage's static layer is its rendered body template plus its narrowed `allowedTools` (and the injected `completionTool`).
- The stage's rolling layer is the stage's own `Act` messages so far for this execution.

Cache state does not cross between the orchestrator transcript and a stage transcript. A stage that re-runs (`Assert → retry`) starts a fresh cache prefix because the stage transcript is fresh — the orchestrator's cache is untouched.

---

## Session resume

Provider caches are remote and TTL-bound. On [session resume](Session-Resume) the cache may:

- **hit** if the resume happens within the provider's TTL, the resumed `(providerId, modelId)` pair matches the one that warmed the cache, and the static layer matches byte-for-byte;
- **miss** if the TTL has expired, the resumed pair differs (a different provider or a different model was made active before resume), or the static layer changed (e.g., `~/.stud/system.md` was edited offline) — re-warmed naturally on the next turn at no correctness cost;
- **be re-routed** when the adapter forwards a `prompt_cache_key` (OpenAI) tying the cache to the same logical session across replicas.

Resume does not require explicit cache warming. The first post-resume turn pays a cache miss; subsequent turns hit normally.

---

## Always-on, no flag

The strategy is unconditional. There is no `cacheEnabled` configuration. Per-provider capability (`promptCaching` in [Model Capabilities](Model-Capabilities)) is the only gate: when capability is `hard` or `preferred`, the adapter places markers and forwards cache hints; when `probed`, the adapter attempts markers and downgrades on rejection (see § Capability negotiation); when `absent`, the adapter sends a stable prefix but no markers or hints.

### Reasoning content in the rolling prefix

When Anthropic's `defaultParams.sendReasoning: true` (the v1 default; see [Anthropic § Reasoning persistence](Anthropic#reasoning-persistence) and [Provider Params § Reasoning persistence policy](Provider-Params#reasoning-persistence-policy-sendreasoning)), prior assistant reasoning blocks are part of every subsequent request's `messages` array. They participate in the rolling cache prefix exactly like text and tool-call content: turn-to-turn stability extends the cached prefix; turn-to-turn changes (different reasoning content for the same prior turn after a re-roll, or a `sendReasoning` flip) cold-start the rolling layer.

This is a deliberate design consequence of `sendReasoning: true`. Users who want a tighter rolling cache and cannot tolerate reasoning content extending the prefix opt into `sendReasoning: false` per provider entry; the trade-off is loss of thinking continuity across turns.

### v1 cache identity is adapter-managed

Cache identity (the `prompt_cache_key` on OpenAI, the `cache_control` placement on Anthropic, the explicit `cachedContent` resource on Gemini) is owned by this contract page in v1 and is not user-configurable. The reserved fields on each adapter page (`promptCacheKey`, `promptCacheRetention`, `cachedContent`, Anthropic `cacheControl`) are excluded from `defaultParams` for this reason. See [Provider Params](Provider-Params) for the normative reservation list. A future contract revision may define an explicit cache-identity override mechanism (e.g., a `cacheRouting` block on the provider entry) for power-user manual cache routing. v1 spec recommendation: refuse the v1 use case explicitly on each adapter page.

---

## Capability negotiation

`promptCaching: probed` is the default for newly-introduced models. The strategy applies opportunistically:

- A request that includes a marker on a model that rejects it surfaces an error from the provider.
- The adapter **strips the marker and retries** once for that session, then continues without markers for subsequent requests in the same session.
- The adapter logs a one-shot `CacheMarkerIgnored` diagnostic with the provider id, model id, and the rejection reason.
- The session does not error.

This is distinct from "always succeeds" — invalid placement, proxy incompatibilities, or model-side feature gates can surface as errors. The strip-and-retry path is the prescribed recovery, not a guarantee that every request bypasses the failure mode.

---

## Observability

Each provider's cache metrics normalize onto the shared `usage` bag described in [Protocol Adapters § Anthropic usage payload shape](Protocol-Adapters#anthropic-usage-payload-shape):

| Provider | Source field | Mapped meaning |
|---|---|---|
| Anthropic | `cache_creation_input_tokens` | tokens written to the cache on this turn (first time the prefix was seen) |
| Anthropic | `cache_read_input_tokens` | tokens served from the cache on this turn |
| OpenAI / OpenAI-compat | `usage.prompt_tokens_details.cached_tokens` | tokens served from the automatic prefix cache |
| Gemini | `usageMetadata.cachedContentTokenCount` | tokens served from implicit (or explicit) cached content |

Bus events:

| Event | Fired when |
|---|---|
| `CacheHit` | Adapter observes a non-zero cache-hit count on the response. |
| `CacheMiss` | Adapter observes a zero cache-hit count when caching was advertised. |
| `CacheMarkerIgnored` | Adapter strips a marker after a rejection (one-shot per session per provider). |

These events are non-authoritative — sinks observe; they never gate.

---

## Failure modes

| Failure | Handling |
|---|---|
| Marker rejected on probe | Adapter strips and retries once; subsequent requests in the same session skip the marker; `CacheMarkerIgnored` logged once. |
| Prefix shorter than provider minimum | Cache miss, no error. The next turn that grows the prefix past the minimum will start hitting. |
| Prefix changed unexpectedly mid-session | Next turn misses; the turn after that re-warms naturally. |
| Backend has no caching at all | `promptCaching: absent` in [Model Capabilities](Model-Capabilities); adapter places no markers; usage bag reports no cache fields. |

---

## Related pages

- [Context Assembly](Context-Assembly)
- [Protocol Adapters](Protocol-Adapters)
- [Model Capabilities](Model-Capabilities)
- [Anthropic](Anthropic)
- [OpenAI-Compatible](OpenAI-Compatible)
- [Gemini](Gemini)
- [Compaction and Memory](Compaction-and-Memory)
- [Stage Executions](Stage-Executions)
- [Session Resume](Session-Resume)
- [MCP](MCP)
