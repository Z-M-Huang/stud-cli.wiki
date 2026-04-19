# Protocol Adapters

How the `protocol` field in a provider config chooses the adapter that translates between core's internal request shape and a vendor's wire protocol. Providers are extensions; adapters are the protocol-recognition layer that lets stud-cli talk to many vendors without knowing about any of them in the kernel.

---

## The resolution

```mermaid
flowchart LR
    Cfg["provider config<br/>protocol: X"] --> Match[match adapter<br/>by protocol key]
    Match --> A1[anthropic adapter]
    Match --> A2[openai-compatible adapter]
    Match --> A3[gemini adapter]
    Match --> A4[third-party adapter]
    A1 --> Wire[wire protocol X]
    A2 --> Wire
    A3 --> Wire
    A4 --> Wire
```

- Config: `{ id, protocol, api_url, api_key, models[] }`.
- `protocol` is a string key; the adapter that claims the key handles the translation.
- Bundled adapters ship with core. Third-party adapters plug in as Providers.

---

## Why adapters and not providers

Every provider is an adapter. The two words are slightly different:

- **Provider** — the session-visible thing the user selects by `id` (e.g., "my openai-proxy", "claude-prod").
- **Adapter** — the shared protocol translation a Provider extension uses internally.

A Provider **is** an adapter plus configuration. The `protocol` key is what lets two providers that talk the same protocol share the same adapter logic.

---

## Core-registered adapters (v1)

Bundled `protocol` keys — see per-vendor pages for details:

| Key | Adapter | Page |
|---|---|---|
| `anthropic` | Anthropic Messages API | [Anthropic](Anthropic) |
| `openai-compatible` | OpenAI ChatCompletion-compatible (OpenAI, Azure OpenAI, open-source proxies) | [OpenAI-Compatible](OpenAI-Compatible) |
| `gemini` | Google Gemini | [Gemini](Gemini) |

A third-party protocol registers its own `protocol` key through a Provider extension contract. See [Providers (contract)](../contracts/Providers).

---

## What an adapter translates

| Direction | Input | Output |
|---|---|---|
| Outbound | Core's assembled request (messages, tools, parameters) | Vendor wire shape. |
| Inbound | Vendor wire response (streamed tokens, tool calls, structured output) | Core's internal event shape (`ProviderTokensStreamed`, `ToolInvocationProposed`, etc.). |

Adapters mediate **capabilities**:

- Stream tokens vs whole responses.
- Tool calling syntax.
- Structured output.
- Multimodal inputs (images, audio, video where supported).
- Context window size.
- Reasoning / thinking tokens exposure.

See [Capability Negotiation](../contracts/Capability-Negotiation), [Model Capabilities](Model-Capabilities).

---

## Capability discovery

Each adapter declares the capabilities each of its models supports via a capability set (declared or runtime-probed):

```mermaid
flowchart LR
    Model[model name] --> Caps[capability set]
    Caps --> Stream[streaming]
    Caps --> Tool[tool-calling]
    Caps --> Struct[structured output]
    Caps --> Multi[multimodal]
    Caps --> Window[context window]
    Caps --> Reason[reasoning / thinking]
```

Sessions that depend on a capability (e.g., streaming) declare that dependency. `/model` or `/provider` switches **fail fast** if the target lacks a required capability. See [Capability-Mismatch-Switch flow](../flows/Capability-Mismatch-Switch).

---

## Authentication

Adapters resolve `api_key` through the [Env Provider](../core/Env-Provider):

- Config references an env name (`api_key: "env.ANTHROPIC_API_KEY"`) → resolved at session start; stored as reference in manifest.
- Config literal value → allowed, loudly warned. See [Secrets Hygiene](../security/Secrets-Hygiene).

Beyond the header / param, auth shape is adapter-specific (bearer token, HMAC, session token). The adapter encapsulates that.

---

## Error translation

Adapters map vendor-specific errors into core's typed-error taxonomy ([Error Model](../core/Error-Model)):

| Vendor | Core class |
|---|---|
| 429 / rate-limit | `ProviderTransient` / `RateLimited` |
| 5xx | `ProviderTransient` / `Provider5xx` |
| 401 / auth failure | `ProviderTransient` / `AuthFailure` — but non-retryable |
| Capability mismatch response | `ProviderCapability` |
| Invalid input | `ProviderTerminal` / `InputRejected` |
| Network error | `ProviderTransient` / `NetworkTimeout` |

Retry policy per class is adapter-declared; core applies it uniformly.

---

## Adding a new protocol

A third-party adapter packages:

1. A Provider extension with its `protocol` key.
2. Declared capability sets per supported model.
3. A retry policy.
4. Translation logic for outbound requests and inbound streams.
5. A config schema under [Validation Pipeline](../contracts/Validation-Pipeline).

The wiki does not prescribe implementation; it prescribes the shape the extension must conform to.

---

## Related pages

- [Providers (contract)](../contracts/Providers)
- [Model Capabilities](Model-Capabilities)
- [Anthropic](Anthropic)
- [OpenAI-Compatible](OpenAI-Compatible)
- [Gemini](Gemini)
- [Capability Negotiation](../contracts/Capability-Negotiation)
- [Env Provider](../core/Env-Provider)
- [Error Model](../core/Error-Model)
