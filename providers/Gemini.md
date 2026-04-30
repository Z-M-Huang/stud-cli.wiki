# Gemini

> `contractVersion`: **1.0.0**

The bundled Google Gemini provider reference extension. `protocol: gemini`.

---

## Config shape

The entry sits at `settings.json.providers.<id>` (the user picks the id — e.g., `gemini-prod`):

```json
{
  "providers": {
    "gemini-prod": {
      "protocol": "gemini",
      "apiKeyRef": { "kind": "env", "name": "GEMINI_API_KEY" },
      "baseURL": "https://generativelanguage.googleapis.com/v1beta",
      "models": ["gemini-2.0-flash"],
      "timeoutMs": 30000,
      "defaultParams": {}
    }
  },
  "active": { "provider": "gemini-prod" }
}
```

- `protocol: "gemini"` selects this adapter.
- `apiKeyRef` is required and is a secret reference, never a plaintext API key.
- `models` is required — a string array of Gemini model ids. List every model you want exposed via `/model`.
- `baseURL` is optional and may point at a Google API or Vertex-compatible route.
- `timeoutMs` and `defaultParams` are optional provider defaults.

A working configuration example ships under the bundled Gemini reference extension.

---

## Capability posture

The Gemini reference provider declares `streaming`, `toolCalling`, and `multimodal` as `hard`; `structuredOutput` as `preferred`; `reasoning`, `promptCaching`, and `contextWindow` as `probed`. See [Model Capabilities](Model-Capabilities) for the seven-vector definition. The values are consumed by [Capability Negotiation](Capability-Negotiation).

Per-vendor notes: `multimodal` is `hard` because inline image data parts are handled explicitly by the adapter (see [Content-parts handling](#content-parts-handling)). `reasoning` is exposed only where the selected model reports it.

---

## Auth

`apiKeyRef` resolves at request time through the [Env Provider](Env-Provider) (or keyring, when `apiKeyRef.kind` is `keyring`). The adapter does not resolve credentials during construction and does not write secrets to manifests, logs, or stream errors.

Gemini API-key auth is sent as `x-goog-api-key`. Vertex-style deployments may override `baseURL`; the reference implementation still keeps the credential as a secret reference.

---

## Request translation

Gemini uses `contents[]`, `parts[]`, optional `systemInstruction`, tool declarations, and generation config. The adapter:

- maps the [Protocol Adapters](Protocol-Adapters) `system` argument into `systemInstruction.parts[]`,
- maps non-system messages into `contents[]` with Gemini roles (`user` or `model`),
- forwards tools as Gemini function declarations,
- passes `maxTokens` as `generationConfig.maxOutputTokens`,
- passes `temperature` as `generationConfig.temperature`, and
- keeps the abort `signal` on the streaming HTTP request.

---

## Prompt caching

Gemini 2.5+ ships **implicit caching** on by default: when the same request prefix repeats, the backend serves cached tokens automatically without any in-band marker from the adapter. The two-layer cache strategy described in [Prompt Caching](Prompt-Caching) maps to:

- **Static layer** (`system` + `tools`) — covered by the `systemInstruction` field plus stable function-declaration ordering.
- **Rolling layer** (conversation history) — extended forward by Gemini's implicit caching as the same prefix repeats turn after turn.

Cache observability lands on `usageMetadata.cachedContentTokenCount` in the candidate's terminal usage payload, normalized into the shared usage bag described in [Protocol Adapters](Protocol-Adapters).

The **explicit `cachedContents` API** (named cache resources with TTL, created out-of-band and referenced by name) is a v1 scope decision to defer; implicit caching is the active mechanism. A future revision may wire explicit cached-content for high-stakes long-context workloads; the deferral is recorded on the [Prompt Caching](Prompt-Caching) page, not as a capability gap.

---

## Gemini-specific wire-shape specialization

Gemini's wire shape differs from Anthropic and OpenAI in two structural ways the adapter must reconcile:

1. **`contents[]` + `parts[]` instead of `messages[]`.** Each conversation turn is a `Content` with a `role` (`user` or `model`) and an array of typed `Part` values. The adapter normalizes the loop's `messages` into this shape on the outbound path.
2. **`candidates` array on the response.** Gemini returns a `candidates[]` array; v1 reads `candidates[0]` only. Multi-candidate sampling is not surfaced through the loop.

### Content-parts handling

The adapter's `normalizeGeminiParts(parts)` is the explicit bridge from Gemini's content parts to shared adapter `WireEvent` values. The reference handles four part shapes:

| Part shape | Wire event | Notes |
|---|---|---|
| `text` | `text-delta` | Plain assistant token text. |
| `functionCall.name` + `functionCall.args` | `tool-call` | Gemini supplies complete args (no streaming assembly needed). |
| `functionResponse.name` + `functionResponse.response` | `source-citation` | Preserves provenance for tool/function-response material. |
| `inlineData` (image MIME) | `source-citation` with `data:` URI | Inline multimodal image data. |

Non-image `inlineData` parts are dropped at the reference adapter; downstream extensions that need them must subclass the adapter or write their own.

### Candidates array

The adapter consumes `candidates[0]` only. Future multi-candidate support would be an opt-in adapter feature, not a default. The loop's `STREAM_RESPONSE` is single-track per turn.

## Content-parts response mapping

Gemini streamed candidates contain `content.parts[]`. `normalizeGeminiParts(parts)` is the explicit bridge from those content parts to shared adapter `WireEvent` values; `mapStream()` then normalizes them to loop-facing `StreamEvent`s.

| Gemini content part | Normalized wire event | Output event | Notes |
| --- | --- | --- | --- |
| `{ text }` | `{ kind: "text-delta", text }` | `text-delta` | Plain assistant token text. |
| `{ functionCall: { name, args } }` | `{ kind: "tool-call", callId, name, args }` | `tool-call` | Gemini supplies complete args for the call. |
| `{ functionResponse: { name, response } }` | `{ kind: "source-citation", uri, excerpt }` | `source-citation` | Kept explicit for provenance; it is not rethrown as a tool error. |
| `{ inlineData: { mimeType: "image/*", data } }` | `{ kind: "source-citation", uri: "data:<mime>;base64,<data>" }` | `source-citation` | Multimodal inline image data is preserved at the adapter boundary. |
| `{ inlineData }` with non-image MIME | dropped | none | Non-image inbound blobs are not emitted as citations by the reference provider. |

Malformed function-call arguments are not thrown by the Gemini adapter. The shared assembler / stream mapper surfaces malformed tool-call data as stream errors where applicable.

---

## Error translation

| Gemini condition | Core event |
| --- | --- |
| 429 / rate-limit | `ProviderTransient` / `RateLimited` |
| 5xx | `ProviderTransient` / `Provider5xx` |
| 401 / 403 | `ProviderTransient` / `Unauthorized` |
| Network timeout | `ProviderTransient` / `NetworkTimeout` |
| Tool use requested for a model without function calling | `ProviderCapability` / `MissingToolCalling` |

---

## Related pages

- [Protocol Adapters](Protocol-Adapters)
- [Model Capabilities](Model-Capabilities)
- [Providers (contract)](Providers)
- [Anthropic](Anthropic)
- [OpenAI-Compatible](OpenAI-Compatible)
- [Error Model](Error-Model)
- [Env Provider](Env-Provider)

---

## Changelog

### 1.0.0 — initial

- Gemini reference provider: API-key auth via `x-goog-api-key`; `streaming`/`toolCalling`/`multimodal` `hard`; standard provider error taxonomy.
- Gemini-specific wire-shape specialization on top of ai-sdk v6: `contents[]` + `parts[]` request shape, `candidates[]` response shape, content-parts handling for text / functionCall / functionResponse / inlineData.
- System-prompt rendering: `system` argument maps to `systemInstruction.parts[]`. Implicit caching (Gemini 2.5+) covers both static and rolling layers; observability via `usageMetadata.cachedContentTokenCount`. Explicit `cachedContents` API deferred. See [Prompt Caching](Prompt-Caching).
