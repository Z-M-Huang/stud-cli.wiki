# Anthropic

The bundled adapter for Anthropic's Messages API. `protocol: anthropic`.

---

## Shape

`{ id, protocol: anthropic, api_url, api_key, models[] }`.

- `api_url` defaults to Anthropic's API endpoint; overridable for on-prem / proxy setups that speak the same protocol.
- `api_key` resolved through [Env Provider](../core/Env-Provider).
- `models[]` lists the Claude model IDs the session may use (e.g., `claude-opus-4-7`).

---

## Capabilities

Anthropic models declared in the adapter:

| Capability | Posture |
|---|---|
| `streaming` | `true` for all supported models. |
| `toolCalling` | `strict` — Anthropic's tool-use supports constrained tool calls. |
| `structuredOutput` | `true` via tool-use-as-return (or explicit structured output where advertised). |
| `multimodalInputs` | `{text, image, pdf}` for multimodal-capable models. |
| `contextWindow` | Per-model; adapter has declared values. |
| `reasoning` | `true` for models with extended thinking. |
| `parallelToolCalls` | `true`. |

The declared set is kept current per [Deprecation Policy](../contracts/Deprecation-Policy). Adapter updates ride contract version bumps.

---

## Request translation

```mermaid
flowchart LR
    Core[core request] --> Adapter[adapter]
    Adapter --> Msg[messages []]
    Adapter --> Sys[system []]
    Adapter --> Tools[tools []]
    Adapter --> Params[max_tokens,<br/>temperature, etc.]
    Msg --> Wire[Messages API call]
    Sys --> Wire
    Tools --> Wire
    Params --> Wire
```

- System messages split from history per Anthropic's API shape.
- Tool manifest translated to `tools: [{ name, description, input_schema }]`.
- Extended-thinking budget configured if the model advertises `reasoning` and the session's capability contract includes it.

---

## Response translation

Streamed events translate to core's internal events:

- `content_block_delta` (text) → `ProviderTokensStreamed`.
- `content_block_start` (tool_use) → `ToolInvocationProposed` (on completion of the tool-use block).
- `message_stop` → `ProviderRequestCompleted`.
- `thinking` blocks → `ProviderReasoningStreamed` (separate from text tokens; consumed per the session's reasoning policy).

---

## Auth

`x-api-key: <resolved key>` header. Resolution through the env provider; literal values in config are loudly warned.

Organization / account scoping is passed through if the config declares it.

---

## Error translation

| Anthropic wire | Core class / code |
|---|---|
| 429 `rate_limit_error` | `ProviderTransient` / `RateLimited` |
| 529 `overloaded_error` | `ProviderTransient` / `Provider5xx` |
| 5xx | `ProviderTransient` / `Provider5xx` |
| 401 `authentication_error` | `ProviderTerminal` / `AuthFailure` |
| 403 `permission_error` | `ProviderTerminal` / `Forbidden` |
| 400 `invalid_request_error` | `ProviderTerminal` / `InputRejected` |
| `overloaded_error` with retry-after | `ProviderTransient` / `RateLimited` with adapter-honored backoff |
| Network timeout | `ProviderTransient` / `NetworkTimeout` |

Retry policy: same shape as [OpenAI-Compatible](OpenAI-Compatible); defaults tuned for Anthropic's observed response patterns. Both adapters override the [core default retry schedule](../core/Error-Model#core-default-on-ratelimited); the core default applies only when no adapter override is declared.

---

## Tool calling

Anthropic's tool-use is the `strict` tier:

- Tool inputs validated against `input_schema`.
- Tool result returned via a tool-result content block in the follow-up message.
- Parallel tool calls supported for multi-tool models.

The adapter passes `strict` through unconditionally for named Anthropic models.

---

## Context window and token counting

- Anthropic's tokenizer is published; the adapter uses it for token counts.
- Reasoning tokens (for extended-thinking models) count separately; the adapter tracks them for usage reporting but does not count them against the user's input budget.

See [Context Assembly](../context/Context-Assembly).

---

## Extended thinking

For models with `reasoning: true`:

- The adapter exposes the reasoning stream as `ProviderReasoningStreamed` events.
- Context assembly can include prior reasoning blocks per the user's privacy preference (default: excluded from LLM-facing history, included in UI rendering).
- Reasoning content is **not** automatically redacted; loggers apply default redaction.

---

## Observability

- `ProviderRequestStarted` with model, `apiKeyRef`, request token estimate.
- `ProviderTokensStreamed` for text tokens.
- `ProviderReasoningStreamed` for reasoning (if declared).
- `ProviderRequestCompleted` with usage (input, output, cache-read, cache-write tokens).
- `ProviderRequestFailed` with typed error.

---

## Prompt caching

Anthropic's prompt caching is an adapter-level optimization:

- The adapter marks stable system / long-context blocks as cacheable.
- Cache hits / misses reported in usage.
- User-facing behavior is unchanged.

---

## Related pages

- [Protocol Adapters](Protocol-Adapters)
- [Model Capabilities](Model-Capabilities)
- [Providers (contract)](../contracts/Providers)
- [OpenAI-Compatible](OpenAI-Compatible)
- [Gemini](Gemini)
- [Error Model](../core/Error-Model)
- [Env Provider](../core/Env-Provider)
