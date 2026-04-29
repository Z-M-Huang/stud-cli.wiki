# OpenAI-Compatible

> `contractVersion`: **1.0.0**

The bundled OpenAI-compatible provider is the reference extension for any backend that speaks an OpenAI-schema API. It supports OpenAI direct, self-hosted gateways, corporate proxies, and local runtimes through one `baseURL` configuration value.

`protocol: openai-compatible`

---

## Configuration

| Field | Required | Type | Meaning |
|---|---|---|---|
| `apiKeyRef` | yes | reference (`{ kind: "env" \| "keyring", name }`) | Credential reference. Resolved at request time; never persisted in the manifest. |
| `baseURL` | yes | absolute http/https URL | Forwarded without mutation. |
| `model` | yes | string | Provider model or deployment name. |
| `apiShape` | no | `"chat-completions"` (default) \| `"responses"` | Selects the wire contract. |
| `timeoutMs` | no | integer ms | Request timeout budget. |
| `defaultParams` | no | object | Provider-specific request defaults. |

Required fields:

- `apiKeyRef` stores only a credential reference. The provider resolves it at request time.
- `baseURL` is an absolute `http` or `https` URL and is forwarded without mutation.
- `model` is the provider model or deployment name.

Optional fields:

- `apiShape` selects the wire contract. It defaults to `chat-completions`.
- `timeoutMs` sets the request timeout budget.
- `defaultParams` supplies provider-specific request defaults.

Example:

```json
{
  "apiKeyRef": { "kind": "env", "name": "OPENAI_API_KEY" },
  "baseURL": "https://api.openai.com/v1",
  "model": "gpt-4o",
  "apiShape": "chat-completions"
}
```

---

## API shapes

| `apiShape`         | Endpoint family                          | Use when                                              |
| ------------------ | ---------------------------------------- | ----------------------------------------------------- |
| `chat-completions` | Chat Completions compatible stream shape | The backend exposes `/chat/completions`-style chunks. |
| `responses`        | Responses compatible stream shape        | The backend exposes the newer Responses stream shape. |

Both shapes normalize through the shared protocol adapter and emit the same internal `StreamEvent` union. See [Protocol Adapters](Protocol-Adapters) for the wire-shape mapping rows.

---

## OpenAI-compatible wire-shape specialization

A single `baseURL` configuration value covers any backend that speaks one of the two OpenAI schemas. The `apiShape` toggle selects which wire contract the adapter assembles and parses.

### `chat-completions` shape

The Chat Completions stream emits `choices[].delta` chunks. The adapter handles three delta classes:

| Delta class | Adapter behavior |
|---|---|
| `choices[].delta.content` | Emit `text-delta`. |
| `choices[].delta.tool_calls[]` | Buffer `tool-call-delta` keyed by index; emit assembled `tool-call` once `name` is complete and `arguments` parses as JSON. |
| `choices[].finish_reason` | Emit exactly one `finish` event with the normalized reason. |

The Chat Completions shape is the historical default and the most widely supported across OSS proxies, corporate gateways, and local runtimes.

### `responses` shape

The Responses stream emits typed events on a single event channel. The adapter handles four event classes:

| Event class | Adapter behavior |
|---|---|
| `response.output_text.delta` | Emit `text-delta`. |
| `response.function_call_arguments.delta` | Buffer `tool-call-delta`; emit assembled `tool-call` once arguments parse. |
| `response.reasoning_text.delta` | When `passReasoningToLoop: true`, emit `reasoning`; otherwise drop. |
| `response.completed` | Emit `finish` with the normalized reason. |

The Responses shape is the newer schema; backends that opt in expose richer event taxonomy (reasoning, structured output, citations) on the same channel.

### `baseURL` routing

`baseURL` is forwarded **without mutation** to the underlying ai-sdk client. The adapter does not normalize trailing slashes, append paths, or rewrite the URL. The configuration is the URL the backend serves; if the backend wants `/v1/chat/completions`, the user provides a `baseURL` that resolves correctly under the chosen `apiShape`.

## Capability posture

The OpenAI-compatible reference provider declares `streaming` and `toolCalling` as `hard`; `structuredOutput` as `preferred`; everything else (`multimodal`, `reasoning`, `contextWindow`, `promptCaching`) as `probed`. See [Model Capabilities](Model-Capabilities) for the seven-vector definition.

Per-vendor notes: the `probed` defaults exist because OpenAI-compatible backends vary widely. Capability Negotiation verifies the actual posture at session start before any dependent flow relies on it.

---

## System-prompt rendering and prefix caching

The adapter renders the [Protocol Adapters](Protocol-Adapters) `system` argument differently per `apiShape`:

| `apiShape` | Wire rendering of `system` |
|---|---|
| `chat-completions` | A synthetic `{ role: "system", content }` message is prepended to the `messages` array. |
| `responses` | The top-level `instructions` field carries the merged system content. |

Prefix caching on supported backends is **automatic** — there is no in-band cache marker to place. The adapter's job is to keep the static prefix byte-stable across turns: canonical JSON ordering, deterministic field order, no incidental whitespace drift. A stable prefix is the precondition for the backend's automatic prefix cache to hit.

Optional knobs the adapter forwards when the deployment exposes them:

- `prompt_cache_key` — a routing identifier the backend uses to keep cache entries attached to the same logical session across replicas. The adapter derives this from the session id by default; deployments that pin the cache to a different identity can override.
- `prompt_cache_retention` — a retention hint where supported.

Cache observability lands on `usage.prompt_tokens_details.cached_tokens` in the stream's terminal `finish` usage payload, normalized into the shared usage bag described in [Protocol Adapters](Protocol-Adapters).

See [Prompt Caching](Prompt-Caching) for the cross-provider strategy.

---

## Auth and secrets hygiene

The provider never stores plaintext keys in manifests and never resolves `apiKeyRef` during construction. Request execution resolves the reference through the host secrets surface when present, falling back to `host.env.get` for environment references.

401 responses and credential-resolution failures surface as `ProviderTransient / Unauthorized` without including the resolved credential in errors or logs.

---

## Error translation

| Wire condition           | Core class + code                           |
| ------------------------ | ------------------------------------------- |
| 429 / rate limit         | `ProviderTransient` / `RateLimited`         |
| 5xx                      | `ProviderTransient` / `Provider5xx`         |
| 401                      | `ProviderTransient` / `Unauthorized`        |
| Network timeout          | `ProviderTransient` / `NetworkTimeout`      |
| Tool capability mismatch | `ProviderCapability` / `MissingToolCalling` |

The adapter honors `signal` and has no filesystem side effects.

---

## Related pages

- [Protocol Adapters](Protocol-Adapters)
- [Model Capabilities](Model-Capabilities)
- [Providers (contract)](Providers)
- [Secrets Hygiene](Secrets-Hygiene)

---

## Changelog

### 1.0.0 — initial

- OpenAI-compatible reference provider: `apiShape` defaults to `chat-completions`; standard provider error taxonomy; `apiKeyRef` resolved at request time.
- OpenAI-compatible wire-shape specialization on top of ai-sdk v6: both `chat-completions` and `responses` stream shapes with a `baseURL` toggle. `baseURL` URL-routing semantics are forwarded without mutation.
- System-prompt rendering: `chat-completions` prepends a synthetic system-role message; `responses` uses top-level `instructions`. Automatic prefix caching benefits from byte-stable prefix serialization; optional `prompt_cache_key` / `prompt_cache_retention` forwarded where supported. Cache hits reported via `usage.prompt_tokens_details.cached_tokens`. See [Prompt Caching](Prompt-Caching).
