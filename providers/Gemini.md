# Gemini

> `contractVersion`: **1.1.0**

> **Verified against:** `@ai-sdk/google@3.0.66` (verification date **2026-05-01**). Re-verified on every dependency bump to this package.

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
      "models": ["gemini-3-pro-preview"],
      "timeoutMs": 30000,
      "defaultParams": {
        "temperature": 0.7,
        "thinkingConfig": {
          "thinkingLevel": "high",
          "includeThoughts": true
        }
      }
    }
  },
  "active": { "provider": "gemini-prod" }
}
```

- `protocol: "gemini"` selects this adapter.
- `apiKeyRef` is required and is a secret reference, never a plaintext API key.
- `models` is required — a string array of Gemini model ids. List every model you want exposed via `/model`.
- `baseURL` is optional and may point at a Google API or Vertex-compatible route.
- `timeoutMs` and `defaultParams` are optional provider defaults. The shape of `defaultParams` is pinned by [Provider Params](Provider-Params); native fields below.

---

## Capability posture

The Gemini reference provider declares `streaming`, `toolCalling`, and `multimodal` as `hard`; `structuredOutput` as `preferred`; `reasoning`, `promptCaching`, and `contextWindow` as `probed`. See [Model Capabilities](Model-Capabilities) for the seven-vector definition. The values are consumed by [Capability Negotiation](Capability-Negotiation).

Per-vendor notes: `multimodal` is `hard` because inline image data parts are handled explicitly by the adapter (see [Content-parts handling](#content-parts-handling)). `reasoning` is exposed only where the selected model reports it.

---

## Native fields {#native-fields}

The adapter accepts the AI SDK's `providerOptions.google` shape verbatim per `@ai-sdk/google@3.0.66`. Wire snake_case is rejected; only the AI SDK camelCase form is canonical.

| Field | Type / Values | Notes |
|---|---|---|
| `thinkingConfig.thinkingBudget` | integer; sentinels `-1` (dynamic) and `0` (disable, where supported) | **Gemini 2.5 only.** Per-model ranges per Google's docs: 2.5 Pro `128`–`32768` (cannot disable; `0` rejected); 2.5 Flash `0`–`24576`; 2.5 Flash-Lite `512`–`24576`. Default `-1` (dynamic). Cross-field validation rejects values outside the model-specific range. |
| `thinkingConfig.thinkingLevel` | `"minimal" \| "low" \| "medium" \| "high"` | **Gemini 3 only.** Per-model accepted set per AI SDK 3.0.66: Gemini 3 Pro `low | high`; Gemini 3.1 Pro `low | medium | high`; Gemini 3 Flash all four. Gemini 3.1 Flash-Lite per AI SDK docs: defaults to `"minimal"`; supported levels enumerated by the SDK. Setting an unsupported value on a given model surfaces a server error. |
| `thinkingConfig.includeThoughts` | bool | Both Gemini 2.5 and Gemini 3. Controls whether reasoning summaries appear in the response. |
| `safetySettings` | `{ category, threshold }[]` | `category`: `HARM_CATEGORY_HATE_SPEECH | HARM_CATEGORY_DANGEROUS_CONTENT | HARM_CATEGORY_HARASSMENT | HARM_CATEGORY_SEXUALLY_EXPLICIT`. `threshold`: `HARM_BLOCK_THRESHOLD_UNSPECIFIED | BLOCK_LOW_AND_ABOVE | BLOCK_MEDIUM_AND_ABOVE | BLOCK_ONLY_HIGH | BLOCK_NONE`. |
| `responseModalities` | `string[]` of `"TEXT" \| "IMAGE"` | Modalities to use for the response. Empty / unset → text only. |
| `imageConfig` | `{ aspectRatio?, imageSize? }` | `aspectRatio`: `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`. |
| `structuredOutputs` | bool | Default `true`. Set to `false` when JSON Schema contains elements not supported by Google's OpenAPI schema variant. |
| `audioTimestamp` | bool | Audio-input timestamp control. |
| `mediaResolution` | string | Media-input resolution control per AI SDK schema. |
| `labels` | object | Request labels per AI SDK schema. |

### Reserved (adapter-managed; `defaultParams` MAY NOT set)

The full `defaultParams` shape is pinned by [Provider Params](Provider-Params). Reservations specific to Gemini:

- **`cachedContent`** (singular) — Cache identity is owned by [Prompt Caching](Prompt-Caching). The AI SDK 3.0.66 field name is the singular `cachedContent`; the underlying Google API resource family is named `cachedContents` (plural — translation note only). Implicit caching is the active mechanism per the [Prompt caching](#prompt-caching) section below.
- **Top-level `threshold`** — Reserved pending clarification of its relationship with `safetySettings.threshold`. Avoiding double-spec until the SDK schema settles.

---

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

### 1.1.0 — `defaultParams` shape; native fields enumerated; reserved keys

- `defaultParams: {}` example replaced with a worked example showing `temperature` and `thinkingConfig.{ thinkingLevel, includeThoughts }`. Active model in the example updated to `gemini-3-pro-preview` to align with the Gemini 3 thinkingLevel surface.
- New "Native fields" section enumerates the AI SDK 3.0.66 `providerOptions.google` surface verbatim: `thinkingConfig.{ thinkingBudget (Gemini 2.5), thinkingLevel (Gemini 3), includeThoughts }` with per-model ranges and accepted-set tables (2.5 Pro 128–32768 cannot disable; 2.5 Flash 0–24576; 2.5 Flash-Lite 512–24576; 3 Pro `low | high`; 3.1 Pro `low | medium | high`; 3 Flash all four; 3.1 Flash-Lite defaults `minimal`); `safetySettings`, `responseModalities`, `imageConfig`, `structuredOutputs`, `audioTimestamp`, `mediaResolution`, `labels`.
- Reserved (adapter-managed) subsection: `cachedContent` (singular; cache identity owned by [Prompt Caching](Prompt-Caching)); top-level `threshold` (reserved pending clarification with `safetySettings.threshold`).
- Wire snake_case names documented as translation notes only; canonical accepted shape in `defaultParams` is the AI SDK camelCase form.
- No removal of pre-existing prose; all changes are additive on top of 1.0.0.
