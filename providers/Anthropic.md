# Anthropic

> `contractVersion`: **1.1.0**

> **Verified against:** `@ai-sdk/anthropic@3.0.73` (verification date **2026-05-01**). Re-verified on every dependency bump to this package.

The bundled Anthropic reference provider. `protocol: anthropic`.

---

## Config shape

The entry sits at `settings.json.providers.<id>` (the user picks the id — e.g., `anthropic-prod`):

```json
{
  "providers": {
    "anthropic-prod": {
      "protocol": "anthropic",
      "apiKeyRef": { "kind": "env", "name": "ANTHROPIC_API_KEY" },
      "baseURL": "https://api.anthropic.com",
      "models": ["claude-opus-4-7"],
      "timeoutMs": 30000,
      "defaultParams": {
        "temperature": 0.7,
        "effort": "high",
        "sendReasoning": true,
        "thinking": { "type": "adaptive" }
      },
      "stream": {
        "passReasoningToLoop": false,
        "emitStepMarkers": false
      }
    }
  },
  "active": { "provider": "anthropic-prod" }
}
```

Notes:

- `protocol: "anthropic"` selects this adapter.
- `models` is a string array; `/model` switches between entries while this provider is active. To declare more than one model, list them all in `models[]`.
- `apiKeyRef` is a reference, never a plaintext secret. `apiKeyRef.kind` may be `env` or `keyring`. `apiKeyRef` is resolved at request time.
- The manifest stores only the reference.
- `defaultParams` and `stream` are both optional and default to `{}`. Their canonical shape is pinned by [Provider Params](Provider-Params); native fields below.

---

## Capability posture

The Anthropic reference provider declares `streaming` and `toolCalling` as `hard`; `structuredOutput`, `multimodal`, and `reasoning` as `preferred`; `promptCaching` and `contextWindow` as `probed`. See [Model Capabilities](Model-Capabilities) for the seven-vector definition and the meaning of each level. The values are consumed by [Capability Negotiation](Capability-Negotiation) at session start and on every `/model` / `/provider` switch.

---

## Native fields {#native-fields}

The adapter accepts the AI SDK's `providerOptions.anthropic` shape verbatim per `@ai-sdk/anthropic@3.0.73`. Wire snake_case names (e.g., `output_config.effort`, `thinking.budget_tokens`) appear here only as translation notes — the canonical accepted shape in `defaultParams` is the AI SDK camelCase form.

| Field | Type / Values | Notes |
|---|---|---|
| `effort` | `"low" \| "medium" \| "high" \| "xhigh" \| "max"` | Default `"high"`. **Affects all tokens** — text, tool calls, thinking. Per-model gating per Anthropic's effort docs: base levels (`low`/`medium`/`high`) on Mythos Preview, Opus 4.7, Opus 4.6, Sonnet 4.6, **Opus 4.5**; `max` on Mythos / 4.7 / 4.6 / Sonnet 4.6 (NOT 4.5); `xhigh` on Opus 4.7 only. Setting an unsupported value on a given model surfaces a server error. The wire field name is `output_config.effort`; the adapter forwards under the AI SDK's flat `effort` key. |
| `thinking` | `{ type: "adaptive" \| "enabled" \| "disabled", budgetTokens?: number, display?: "omitted" \| "summarized" }` | Adaptive thinking (`type: "adaptive"`) is the recommended path on Opus 4.6 and later (combine with `effort`). Manual `{ type: "enabled", budgetTokens }` is **deprecated** on Opus 4.6 / Sonnet 4.6 and **rejected** on Opus 4.7. Older Claude 4 models still use manual. Nested `display` (Opus 4.7+) controls displayed thinking output: `"summarized"` (default for Opus 4.7) or `"omitted"`. AI SDK casing is `budgetTokens`; wire is `budget_tokens` (translation note). |
| `sendReasoning` | bool | **Default `true`** (matches the AI SDK default). When `true`, prior assistant reasoning blocks are included in subsequent requests' `messages` — preserves thinking continuity across turns; manifest grows with thinking depth; reasoning content participates in the rolling cache prefix. When `false`, reasoning is excluded from subsequent requests and from manifest assistant messages. See [Reasoning persistence](#reasoning-persistence) below. |
| `speed` | `"fast" \| "standard"` | Fast Mode toggle. |
| `inferenceGeo` | `"us" \| "global"` | Data residency. |
| `taskBudget` | object | Pass-through to the AI SDK `taskBudget` shape; see [@ai-sdk/anthropic](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic) for the field's substructure. |
| `toolStreaming` | bool | Default `true`. Streaming of tool-call arguments (and structured-output streaming). |
| `structuredOutputMode` | `"outputFormat" \| "jsonTool" \| "auto"` | Structured-output strategy. |
| `disableParallelToolUse` | bool | Default `false`. |
| `metadata` | `{ userId?: string }` | Shaped around `userId` per the current AI SDK schema — **not** a generic record. |
| `contextManagement` | object | Provider-native context editing / compaction / thinking-clearing. **Interacts with core compaction** — see [Compaction and Memory](Compaction-and-Memory) for the precedence rule (core compaction wins) and the `DoubleCompactionConfigured` validation warning emitted when both surfaces are configured. |

### Reserved (adapter-managed; `defaultParams` MAY NOT set)

- **`cacheControl`** (camelCase) — cache markers are placed by the adapter at the system seam per the cache-breakpoint section below. [Prompt Caching](Prompt-Caching) owns cache identity in v1.
- **`mcpServers`** — Reserved in v1. The field's nested `authorizationToken` collides with the [forbidden secret-key policy](Provider-Params#forbidden-key-names); a reference-only form may be defined in a future contract revision.
- **`anthropicBeta`** — beta-header opt-ins are an adapter/version concern; reserved in v1. Future explicit override mechanism if real demand surfaces.
- **`container`** — agent-skills configuration; deferred to a dedicated agent-skills contract.

---

## Reasoning persistence — `sendReasoning` {#reasoning-persistence}

`sendReasoning: true` is the v1 default. The choice is documented on [Provider Params § Reasoning persistence policy](Provider-Params#reasoning-persistence-policy-sendreasoning) with six explicit consequences. Summary on this page:

- **Manifest** — assistant messages persist a `content` array including thinking blocks: `{ role: "assistant", content: [{type: "thinking", ...}, {type: "text", ...}, {type: "tool_use", ...}?] }`. Manifest size scales with thinking depth.
- **Cache prefix** — reasoning content participates in the rolling cache prefix; turn-to-turn reasoning differences extend prefix turnover.
- **Compaction** — reasoning blocks are a compactable content type; core compaction never fabricates provider-native thinking blocks from summaries.
- **Audit / export** — reasoning treated as durable conversation content for persistence, sensitive derived content for logs / audit / exports / summaries.
- **Provider switch** — Anthropic thinking blocks may not round-trip to OpenAI / Gemini. The destination adapter strips or normalizes reasoning blocks; a `ReasoningProviderPortabilityWarning` diagnostic surfaces on `/provider` switch with reasoning in history.
- **Provider-native context management** — `contextManagement` interacts with core compaction; precedence is core wins; validation emits `DoubleCompactionConfigured` when both are configured.

Users who want smaller manifests opt into `sendReasoning: false`; the trade-off is loss of thinking continuity across turns (the model does not see its own prior reasoning).

---

## Stream gates {#stream-gates}

The two flags `passReasoningToLoop` and `emitStepMarkers` are **not** in `defaultParams`. They live on a sibling `stream` block on the provider entry:

```json
{
  "stream": {
    "passReasoningToLoop": false,
    "emitStepMarkers": false
  }
}
```

Locked at provider config; no `/params` mutation. They govern event-bus delivery only — the inbound stream from `mapStream()` filters reasoning and step-marker events according to these gates. **Manifest persistence of reasoning is independent**: it is governed by `sendReasoning`, not by `passReasoningToLoop`. See [Provider Params § Stream gates](Provider-Params#stream-gates-separate-sibling-block).

---

## System-prompt rendering and cache breakpoint

The adapter renders the [Protocol Adapters](Protocol-Adapters) `system` argument as the Anthropic top-level `system` field as **content blocks**, not a flat string. Block rendering is required so a `cache_control` marker can attach.

Per Anthropic's `tools → system → messages` cache hierarchy, a single explicit `cache_control: { type: "ephemeral" }` placed on the **last system content block** locks `tools + system` as the static cache prefix. Conversation-history caching is delegated to Anthropic's top-level automatic caching; the adapter does **not** hand-place a rolling marker on the most recent message.

Binding constraints the adapter respects:

- Maximum **4** explicit cache breakpoints per request.
- Approximately 20-block lookback window from each breakpoint.
- Exact-prefix matching — any byte change above the marker invalidates the entry.
- Default cache TTL of 5 minutes; 1-hour TTL is opt-in per Anthropic's docs.
- Per-model minimum cacheable prefix size; below the minimum the request is sent without the marker.

See [Prompt Caching](Prompt-Caching) for the cross-provider strategy.

---

## Request-time secret resolution

The provider resolves `apiKeyRef` lazily when a request is made:

- construction/load time does not resolve secrets
- request time resolves the credential through the [Env Provider](Env-Provider) (or keyring, when `apiKeyRef.kind` is `keyring`)
- resolved secret material must not be written into the manifest or surfaced in error strings

---

## Error surface

Anthropic responses normalize into the shared provider error taxonomy:

| Condition | Class | Code |
| --- | --- | --- |
| 429 / rate limit | `ProviderTransient` | `RateLimited` |
| 5xx / overloaded | `ProviderTransient` | `Provider5xx` |
| network timeout | `ProviderTransient` | `NetworkTimeout` |
| unauthorized / bad API key | `ProviderTransient` | `Unauthorized` |
| missing tool calling capability | `ProviderCapability` | `MissingToolCalling` |

---

## Stream behavior

The adapter maps Anthropic wire events through the shared protocol adapter surface and stream mapper:

- text deltas stream as `text-delta`
- completed tool-use blocks surface as `tool-call`
- reasoning token streams are mapped as reasoning events
- terminal stop emits exactly one `finish`
- 429 maps to `ProviderTransient/RateLimited`

See [Protocol Adapters](Protocol-Adapters) for the comprehensive ai-sdk v6 mapping.

---

## Anthropic-specific wire-shape specialization

The Anthropic adapter recognizes Anthropic's Messages stream events and normalizes them before `mapStream()` produces the loop-facing `StreamEvent` union. The specialization sits between the raw vendor stream and the shared mapper.

### `content_block_start` / `content_block_stop`

Anthropic streams content as a sequence of typed blocks (`text`, `tool_use`, `thinking`). Each block is bracketed by `content_block_start` and `content_block_stop`:

| Anthropic event | Adapter behavior |
|---|---|
| `content_block_start` with `type: "tool_use"` | Begin buffering a tool call keyed by Anthropic's block id. No event emitted yet. |
| `content_block_stop` with prior `tool_use` block | Emit the assembled `tool-call` (complete `name` + parsed `args`). |
| `content_block_start` with `type: "text"` | No event; subsequent `content_block_delta` events stream text. |
| `content_block_start` with `type: "thinking"` | If `passReasoningToLoop: true`, subsequent thinking deltas emit `reasoning` events; otherwise dropped. |

### `input_json_delta`

Anthropic streams tool-call arguments as incremental `input_json_delta` events on the `tool_use` block's `content_block_delta`. The adapter:

1. Concatenates `input_json_delta.partial_json` strings keyed by block id.
2. Holds emission until `content_block_stop` arrives for the block.
3. Parses the concatenated JSON at stop. If parsing fails, emits an `error` `StreamEvent` rather than throwing from the stream loop.
4. Emits exactly one `tool-call` per completed block.

This preserves the loop's invariant that `TOOL_CALL` only sees complete invocations.

### Thinking-delta handling

Extended-thinking models (e.g., claude-opus-4 / 4.7 with thinking enabled) emit a `thinking` content block with `thinking_delta` events. The adapter:

- When `passReasoningToLoop: true`: maps each `thinking_delta` to `{ kind: "reasoning", text }`.
- When `passReasoningToLoop: false` (default): drops thinking deltas.

Thinking blocks have their own `content_block_start` / `content_block_stop` bracketing; the adapter does not interleave them with text or tool-call blocks.

---

## Related pages

- [Protocol Adapters](Protocol-Adapters)
- [Model Capabilities](Model-Capabilities)
- [Providers (contract)](Providers)
- [Capability Negotiation](Capability-Negotiation)

---

## Changelog

### 1.0.0 — initial

- Anthropic reference provider: `apiKeyRef` resolved at request time; `streaming`/`toolCalling` `hard`; standard provider error taxonomy.
- Anthropic-specific wire-shape specialization on top of ai-sdk v6: `content_block_start` / `content_block_stop` bracketing, `input_json_delta` argument assembly, and thinking-delta handling for extended-thinking models.
- System-prompt rendering: top-level `system` field as content blocks, with one explicit `cache_control: ephemeral` on the last system block locking `tools + system` as the static cache prefix per Anthropic's cache hierarchy. Conversation-history rolling delegated to Anthropic's top-level automatic caching. See [Prompt Caching](Prompt-Caching).

### 1.1.0 — `defaultParams` shape; reasoning persistence policy; stream gates documented

- `defaultParams: {}` example replaced with a worked example listing `temperature`, `effort`, `sendReasoning`, and `thinking: { type: "adaptive" }`.
- New "Native fields" section enumerates the AI SDK 3.0.73 `providerOptions.anthropic` surface verbatim: `effort` with full `low | medium | high | xhigh | max` enum and per-model gating (Opus 4.5 added at base levels; `xhigh` Opus-4.7-only; `max` on Mythos / 4.7 / 4.6 / Sonnet 4.6); `thinking` with nested `budgetTokens` and `display: omitted | summarized`; `sendReasoning`, `speed`, `inferenceGeo`, `taskBudget`, `toolStreaming`, `structuredOutputMode`, `disableParallelToolUse`, `metadata.userId`, `contextManagement`.
- Reserved (adapter-managed) subsection: `cacheControl` (camelCase), `mcpServers` (authorizationToken collision), `anthropicBeta`, `container`.
- New "Reasoning persistence" subsection documents the `sendReasoning: true` v1 default and its six consequences (manifest size, cache prefix, compaction, audit / export, provider switch, double compaction with `contextManagement`). Cross-links Provider-Params, Compaction-and-Memory, Capability-Mismatch-Switch.
- New "Stream gates" subsection cross-references the sibling `stream` block on the provider entry. Stream gates govern event-bus delivery only; manifest persistence is governed by `sendReasoning` (independent surface).
- Wire snake_case names (`output_config.effort`, `thinking.budget_tokens`) documented as translation notes only; canonical accepted shape in `defaultParams` is the AI SDK camelCase form.
- No removal of pre-existing prose; all changes are additive on top of 1.0.0.
