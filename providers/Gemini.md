# Gemini

The bundled adapter for Google Gemini. `protocol: gemini`.

---

## Shape

`{ id, protocol: gemini, api_url, api_key, models[] }`.

- `api_url` defaults to the Gemini API endpoint; overridable for Vertex AI-style deployments with the appropriate auth shape.
- `api_key` via [Env Provider](../core/Env-Provider).
- `models[]` enumerates Gemini model IDs.

---

## Capabilities

Per-model declared by the adapter:

| Capability | Posture |
|---|---|
| `streaming` | `true` for supported models. |
| `toolCalling` | `true` or `strict` depending on model. |
| `structuredOutput` | `true` where the model supports response-schema. |
| `multimodalInputs` | `{text, image, audio, video, pdf}` for multimodal variants; `{text}` for text-only. |
| `contextWindow` | Per-model; Gemini models often have large windows. |
| `reasoning` | Declared per-model where Gemini exposes reasoning streams. |
| `parallelToolCalls` | Per-model. |

---

## Auth

Two common flows:

- **API key** — bearer-style `?key=<resolved>` parameter or `x-goog-api-key` header, per the endpoint.
- **OAuth / service account** (Vertex AI) — the adapter delegates to an OAuth token provider. The provider config references env names for the service-account credentials; actual token exchange happens in-process. Device-code flow (for interactive OAuth) goes through [Interaction Protocol](../core/Interaction-Protocol).

Credentials resolve through [Env Provider](../core/Env-Provider) as references.

---

## Request translation

Gemini's API uses `contents` (message history) + `tools` + `systemInstruction` + generation config. The adapter:

- Splits system messages into `systemInstruction`.
- Translates alternating user/assistant turns into `contents[]` with `role` + `parts[]`.
- Translates tool manifest into Gemini's tool-declaration shape.
- Passes generation config (temperature, max output tokens, response schema where relevant).

Multimodal inputs map to `parts` with MIME types.

---

## Response translation

- Streamed text chunks → `ProviderTokensStreamed`.
- Function calls → `ToolInvocationProposed` on completion.
- Safety ratings / finish reasons translated to core's typed result / error shape.
- Safety blocks translate to `ProviderTerminal` / `SafetyBlocked` error code.

---

## Error translation

| Gemini wire | Core class / code |
|---|---|
| 429 | `ProviderTransient` / `RateLimited` |
| 5xx | `ProviderTransient` / `Provider5xx` |
| 401 / 403 | `ProviderTerminal` / `AuthFailure` or `Forbidden` |
| 400 (invalid argument) | `ProviderTerminal` / `InputRejected` |
| Safety-blocked | `ProviderTerminal` / `SafetyBlocked` |
| Network timeout | `ProviderTransient` / `NetworkTimeout` |

Safety-blocked is a terminal class because retry rarely helps — the content itself tripped the filter.

---

## Tool calling

Gemini's function calling is the baseline; tier is `true`. Some models support constrained JSON responses — those are tagged `strict`.

Parallel function calls supported per-model.

---

## Structured output

Models that support `responseSchema` are declared `structuredOutput: true`. The adapter translates a requested schema into Gemini's response-schema format.

---

## Multimodal

PDFs and images are common; audio / video supported for capable models. MIME family declared in the capability set drives the session capability contract (see [Model Capabilities](Model-Capabilities)).

---

## Observability

- `ProviderRequestStarted` with model, `apiKeyRef`, estimate.
- `ProviderTokensStreamed` per chunk.
- `ProviderRequestCompleted` with usage (prompt, candidates, total; safety ratings attached).
- `ProviderRequestFailed` with typed error; safety-block adds safety category metadata for audit.

---

## Quirks

- Google's tokenizer is proprietary; the adapter uses the vendor's API-reported token counts where possible and an estimator otherwise.
- Vertex AI routes have per-region endpoints; `api_url` is the route discriminator.
- Some models require explicit opt-in for multimodal inputs via config; the adapter passes the flag through.

---

## Related pages

- [Protocol Adapters](Protocol-Adapters)
- [Model Capabilities](Model-Capabilities)
- [Providers (contract)](../contracts/Providers)
- [Anthropic](Anthropic)
- [OpenAI-Compatible](OpenAI-Compatible)
- [Error Model](../core/Error-Model)
- [Env Provider](../core/Env-Provider)
