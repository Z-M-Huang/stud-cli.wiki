# OpenAI-Compatible

The bundled adapter for OpenAI's ChatCompletion-shaped APIs and for any proxy / gateway that speaks the same wire protocol (OpenAI itself, Azure OpenAI, open-source proxies that mimic OpenAI, local gateways, etc.).

`protocol: openai-compatible`

---

## Why one adapter for many vendors

The OpenAI ChatCompletion wire shape has become a de facto compatibility layer. Many providers expose an OpenAI-compatible endpoint. One adapter, many configurations.

A `{ id, protocol: openai-compatible, api_url, api_key, models[] }` entry in `settings.json` is enough to talk to any of them. The wiki does not list every proxy; the pattern is the point.

---

## Typical configurations

- OpenAI direct: `api_url: https://api.openai.com/v1`.
- Azure OpenAI: per-region endpoint with deployment-name models.
- Open-source proxy: local URL.
- A corporate gateway that fronts multiple vendors: per-gateway URL.

Each is the same adapter with different `api_url` and `models[]`.

---

## Capability declaration

The adapter declares capabilities per-model where known (e.g., for OpenAI's named models). For user-configured models backed by unknown engines, capabilities default to conservative values and may be overridden in the provider config.

```mermaid
flowchart LR
    Model[model from models[]] --> Known{named model<br/>adapter knows?}
    Known -->|yes| Decl[use declared CapabilitySet]
    Known -->|no| Conservative[start with conservative defaults]
    Conservative --> Override[apply any config overrides]
    Decl --> Use[capability set used by session]
    Override --> Use
```

Conservative defaults:

- `streaming: true` (assumed).
- `toolCalling: true` (assumed, not `strict`).
- `structuredOutput: false`.
- `multimodalInputs: {text}`.
- `contextWindow: 8_000`.
- `reasoning: false`.
- `parallelToolCalls: false`.

Workflows depending on non-default capabilities for an unnamed model must declare them in the provider config. This is the user's responsibility — the adapter cannot know.

---

## Auth

`api_key` is resolved by the [Env Provider](../core/Env-Provider):

- Resolved name references preferred (`env.OPENAI_API_KEY`).
- Literal values tolerated, loudly warned. See [Secrets Hygiene](../security/Secrets-Hygiene).

Send as `Authorization: Bearer <key>` by default. Azure variants use `api-key` header; the adapter sets this based on `api_url` shape.

---

## Tool calling

Tool calls use OpenAI's function-call / tools syntax:

- Core's tool manifest translates to `tools: [{ type: "function", function: { name, parameters } }]`.
- Responses with `tool_calls` translate into core's `ToolInvocationProposed` events.
- Parallel tool calls are passed through if the model supports them.

Strict mode (`toolCalling: strict`) maps to OpenAI's strict JSON mode where available. The adapter marks it in the declared capability set for models that support it.

---

## Structured output

Where the model supports constrained JSON output, the adapter uses it to enforce schema-valid responses. Otherwise, `structuredOutput: false` is declared and the session refuses if the contract requires it.

---

## Streaming

Streaming uses OpenAI's `stream: true` + server-sent events. The adapter translates chunks into `ProviderTokensStreamed` events with a `deltaText` payload and final `ProviderRequestCompleted`.

---

## Error translation

| OpenAI wire status | Core class + code |
|---|---|
| 429 | `ProviderTransient` / `RateLimited` |
| 408, 5xx | `ProviderTransient` / `Provider5xx` |
| 401 | `ProviderTerminal` / `AuthFailure` (non-retryable) |
| 400 (schema / content) | `ProviderTerminal` / `InputRejected` |
| Network timeout | `ProviderTransient` / `NetworkTimeout` |

Retry policy (default):

- `RateLimited` → exponential backoff + jitter, max 3 attempts.
- `Provider5xx` → linear backoff, max 2 attempts.
- `NetworkTimeout` → linear backoff, max 2 attempts.
- Others → no retry.

This adapter's `RateLimited` schedule **overrides** the [core default](../core/Error-Model#core-default-on-ratelimited) because OpenAI-compatible providers typically recover faster than the core default anticipates. User-configurable per provider.

---

## Context windows and tokens

Tokenization uses the vendor's published tokenizer where known. For unknown models, the adapter falls back to a cl100k-style estimator with a published overhead factor. Context budgeting pessimism is enabled by default to avoid edge-case overflows.

---

## Observability

The adapter emits:

- `ProviderRequestStarted` with model, `apiKeyRef`, request token estimate.
- `ProviderTokensStreamed` with per-chunk deltas.
- `ProviderRequestCompleted` with final usage counts (prompt, completion, total).
- `ProviderRequestFailed` with typed error on failure.

See [Observability](../operations/Observability).

---

## Quirks

- Azure OpenAI uses deployment names, not model names. The adapter accepts either `"gpt-4o"` or `"deployments/my-gpt4"` style IDs.
- Some proxies do not stream; the adapter falls back to non-streaming if `streaming: false` is declared.
- Some proxies advertise tool calling but mis-parse complex schemas; this is what `toolCalling: true` vs `strict` captures.

Quirks are the adapter's problem, not core's.

---

## Related pages

- [Protocol Adapters](Protocol-Adapters)
- [Model Capabilities](Model-Capabilities)
- [Providers (contract)](../contracts/Providers)
- [Anthropic](Anthropic)
- [Gemini](Gemini)
- [Error Model](../core/Error-Model)
