# Anthropic

> `contractVersion`: **1.0.0**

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
      "defaultParams": {}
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

---

## Capability posture

The Anthropic reference provider declares `streaming` and `toolCalling` as `hard`; `structuredOutput`, `multimodal`, and `reasoning` as `preferred`; `promptCaching` and `contextWindow` as `probed`. See [Model Capabilities](Model-Capabilities) for the seven-vector definition and the meaning of each level. The values are consumed by [Capability Negotiation](Capability-Negotiation) at session start and on every `/model` / `/provider` switch.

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
