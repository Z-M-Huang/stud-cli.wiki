# Protocol Adapters

> `contractVersion`: **1.1.0**

How the `protocol` field in a provider config chooses the adapter that translates between core's internal request shape and a vendor's wire protocol. Providers are extensions; adapters are the protocol-recognition layer that lets stud-cli talk to many vendors without knowing about any of them in the kernel.

---

## The resolution

```mermaid
flowchart LR
    Cfg["provider config<br/>protocol: X"] -->|resolve| Match[match adapter<br/>by protocol key]
    Match -->|protocol=anthropic| A1[anthropic adapter]
    Match -->|protocol=openai-compatible| A2[openai-compatible adapter]
    Match -->|protocol=gemini| A3[gemini adapter]
    Match -->|protocol=third-party| A4[third-party adapter]
    A1 -->|request| Wire[wire protocol X]
    A2 -->|request| Wire
    A3 -->|request| Wire
    A4 -->|request| Wire
```

- Config: a provider entry at `settings.json.providers.<id>` (the user-chosen map key is the id), whose body declares `{ protocol, baseURL, apiKeyRef, models }`.
- `protocol` is a string key; the adapter that claims the key handles the translation. The map key is **not** used for adapter lookup.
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

| Key                 | Adapter                                                                      | Page                                   |
| ------------------- | ---------------------------------------------------------------------------- | -------------------------------------- |
| `anthropic`         | Anthropic Messages API                                                       | [Anthropic](Anthropic)                 |
| `openai-compatible` | OpenAI ChatCompletion-compatible (OpenAI, Azure OpenAI, open-source proxies) | [OpenAI-Compatible](OpenAI-Compatible) |
| `gemini`            | Google Gemini                                                                | [Gemini](Gemini)                       |

A third-party protocol registers its own `protocol` key through a Provider extension contract. See [Providers (contract)](Providers).

---

## What an adapter translates

| Direction | Input                                                                 | Output                                                             |
| --------- | --------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Outbound  | Core's assembled request (system, messages, tools, parameters)        | Vendor wire shape.                                                 |
| Inbound   | Vendor wire response (streamed tokens, tool calls, structured output) | Core's internal `StreamEvent` union consumed by `STREAM_RESPONSE`. |

Adapters mediate **capabilities**:

- Stream tokens vs whole responses.
- Tool calling syntax.
- Structured output.
- Multimodal inputs (images, audio, video where supported).
- Context window size.
- Reasoning / thinking tokens exposure.

See [Capability Negotiation](Capability-Negotiation), [Model Capabilities](Model-Capabilities).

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

Sessions that depend on a capability (e.g., streaming) declare that dependency. `/model` or `/provider` switches **fail fast** if the target lacks a required capability. See [Capability-Mismatch-Switch flow](Capability-Mismatch-Switch).

---

## Authentication

Adapters resolve credential references rather than storing plaintext keys in config manifests:

- `apiKeyRef: { kind: "env", name: "ANTHROPIC_API_KEY" }`
- `apiKeyRef: { kind: "keyring", name: "anthropic/prod" }`
- resolution occurs at request time
- manifests retain only the reference shape

Beyond the header / param, auth shape is adapter-specific. The adapter encapsulates that.

---

## Error translation

Adapters map vendor-specific errors into core's typed-error taxonomy ([Error Model](Error-Model)):

| Vendor                       | Core class                                  |
| ---------------------------- | ------------------------------------------- |
| 429 / rate-limit             | `ProviderTransient` / `RateLimited`         |
| 5xx                          | `ProviderTransient` / `Provider5xx`         |
| 401 / auth failure           | `ProviderTransient` / `Unauthorized`        |
| Capability mismatch response | `ProviderCapability` / `MissingToolCalling` |
| Invalid tool / shape output  | `ProviderCapability` / `OutputMalformed`    |
| Network error                | `ProviderTransient` / `NetworkTimeout`      |

Retry policy per class is adapter-declared; core applies it uniformly.

---

## ai-sdk v6 wire-shape → STREAM_RESPONSE mapping

This section is **core** and **unversioned**. Future ai-sdk majors update this page in place instead of incrementing a contract version.

### Narrow adapter surface

Every provider adapter exposes one request entry point: `request({ system, messages, tools, params, signal }, host)` returning an async iterable of `StreamEvent` values.

`system` is a single string carrying the merged system-prompt layer (the bundled `SystemPromptFile` content plus any other `system-message` Context Provider contributions, joined by [Context Assembly](Context-Assembly)). Each adapter renders `system` per its wire shape — see [Anthropic](Anthropic), [OpenAI-Compatible](OpenAI-Compatible), [Gemini](Gemini) for the per-protocol rendering and the cache-breakpoint placement documented in [Prompt Caching](Prompt-Caching).

`StreamEvent` is exactly one of:

- `{ kind: "text-delta", text }`
- `{ kind: "tool-call-delta", callId, nameDelta?, argsJsonDelta? }`
- `{ kind: "tool-call", callId, name, args }`
- `{ kind: "reasoning", text }` when the loop opts in
- `{ kind: "source-citation", uri, excerpt? }`
- `{ kind: "step-start", stepId }` when the loop opts in
- `{ kind: "step-finish", stepId }` when the loop opts in
- `{ kind: "finish", reason, usage? }`
- `{ kind: "error", class, code, message }`

`STREAM_RESPONSE` consumes only that narrow shape. Vendor-specific chunks never cross the adapter boundary.

### Outbound request translation

Adapters receive a protocol request and normalize it into ai-sdk v6 input:

| Core field | ai-sdk v6 concept | Mapping notes                                                                                              |
| ---------- | ----------------- | ---------------------------------------------------------------------------------------------------------- |
| `system`   | system instruction | Anthropic emits a top-level `system` field rendered as content blocks; OpenAI Chat Completions prepends a synthetic `{role: "system"}` message; OpenAI Responses sets `instructions`; Gemini sets `systemInstruction`. The cache breakpoint that locks `system + tools` is placed by the adapter at this seam — see [Prompt Caching](Prompt-Caching). |
| `messages` | `CoreMessage[]`   | Provider message roles and content-parts are normalized before calling ai-sdk.                             |
| `tools`    | tool definitions  | JSON Schema parameters are forwarded as the tool input schema.                                             |
| `params`   | model settings    | Two-zone shape pinned by [Provider Params](Provider-Params): a curated common bucket forwarded by every adapter, plus an adapter-native bucket whose fields each adapter declares per its own `configSchema`. The native bucket mirrors the AI SDK's `providerOptions.<vendor>` shape verbatim. Wire snake_case is rejected; only the AI SDK camelCase form is accepted. |
| `signal`   | `AbortSignal`     | Passed directly to the ai-sdk request; cancellation stops streaming promptly.                              |

### Inbound stream mapping

ai-sdk v6 chunks are translated into `StreamEvent` values as follows:

| ai-sdk v6 chunk                          | Normalized wire event                        | `StreamEvent` emitted by `mapStream()`       | Default behavior | Notes                                                                                         |
| ---------------------------------------- | -------------------------------------------- | -------------------------------------------- | ---------------- | --------------------------------------------------------------------------------------------- |
| `text-delta`                             | `{ kind: "text-delta", text }`               | `{ kind: "text-delta", text }`               | emit             | Direct mapping of incremental assistant text.                                                 |
| `tool-call-delta`                        | `{ kind: "tool-call-delta", ... }`           | buffered; later emits `tool-call`            | emit-on-complete | Partial tool name and/or JSON arg text are assembled by `createToolCallAssembler()`.          |
| `tool-call`                              | `{ kind: "tool-call", callId, name, args }`  | `{ kind: "tool-call", callId, name, args }`  | emit             | Already-complete tool calls pass through unchanged.                                           |
| `reasoning`                              | `{ kind: "reasoning", text }`                | `{ kind: "reasoning", text }`                | gated off        | Emitted only when `passReasoningToLoop: true` (see provider config `stream` block; see [Provider Params § Stream gates](Provider-Params#stream-gates-separate-sibling-block)). Otherwise dropped. **Emit-only on the event bus** — manifest persistence of reasoning content is governed separately by adapter-specific options (Anthropic `defaultParams.sendReasoning`). |
| `source-citation`                        | `{ kind: "source-citation", uri, excerpt? }` | `{ kind: "source-citation", uri, excerpt? }` | emit             | First-class stream event; no opt-in flag required.                                            |
| `step-start`                             | `{ kind: "step-start", stepId }`             | `{ kind: "step-start", stepId }`             | gated off        | Emitted only when `emitStepMarkers: true` (see provider config `stream` block). Otherwise dropped.                                 |
| `step-finish`                            | `{ kind: "step-finish", stepId }`            | `{ kind: "step-finish", stepId }`            | gated off        | Emitted only when `emitStepMarkers: true` (see provider config `stream` block). Otherwise dropped.                                 |
| `finish-message` / terminal finish chunk | `{ kind: "finish", rawReason, usage? }`      | `{ kind: "finish", reason, usage? }`         | emit once        | `rawReason` is normalized by `mapFinishReason()`. Exactly one finish event may be emitted.    |
| transport / provider error               | `{ kind: "error", httpStatus?, message }`    | `{ kind: "error", class, code, message }`    | emit             | HTTP status and message text map onto typed `ProviderTransient` / `ProviderCapability` codes. |

### OpenAI-compatible mapping rows

The OpenAI-compatible adapter recognizes both Chat Completions and Responses stream shapes from a single configuration surface. `baseURL` is routed without mutation; only `apiShape` changes the wire contract selected internally.

| OpenAI-compatible shape | Wire event                               | Normalized wire event                                                      | Output event              | Notes                                                              |
| ----------------------- | ---------------------------------------- | -------------------------------------------------------------------------- | ------------------------- | ------------------------------------------------------------------ |
| `chat-completions`      | `choices[].delta.content`                | `{ kind: "text-delta", text }`                                             | `text-delta`              | Plain assistant token stream from Chat Completions chunks.         |
| `chat-completions`      | `choices[].delta.tool_calls[]`           | `{ kind: "tool-call-delta", callId, nameDelta?, argsJsonDelta? }`          | assembled `tool-call`     | Function-call deltas are buffered by the shared assembler.         |
| `chat-completions`      | final `choices[].finish_reason`          | `{ kind: "finish", rawReason }`                                            | `finish`                  | Emits exactly one terminal finish event.                           |
| `responses`             | `response.output_text.delta`             | `{ kind: "text-delta", text }`                                             | `text-delta`              | Responses text deltas normalize to the same stream event.          |
| `responses`             | `response.function_call_arguments.delta` | `{ kind: "tool-call-delta", callId, argsJsonDelta }`                       | assembled `tool-call`     | Responses tool-call argument deltas are buffered until valid JSON. |
| `responses`             | `response.reasoning_text.delta`          | `{ kind: "reasoning", text }`                                              | `reasoning` when opted in | Reasoning remains gated by `passReasoningToLoop`.                  |
| `responses`             | `response.completed`                     | `{ kind: "finish", rawReason }`                                            | `finish`                  | Completion maps through shared finish normalization.               |
| either                  | HTTP 401                                 | `{ kind: "error", httpStatus: 401, message }` or direct unauthorized event | `error`                   | Maps to `ProviderTransient/Unauthorized`; secrets are scrubbed.    |

### Gemini content-parts mapping rows

Gemini streams candidates with `content.parts[]`. The reference provider exposes `normalizeGeminiParts(parts)` so the adapter and conformance tests share the same content-part bridge before `mapStream()` runs.

| Gemini content part | Normalized wire event | Output event | Notes |
| --- | --- | --- | --- |
| `text` | `{ kind: "text-delta", text }` | `text-delta` | Plain assistant token text. |
| `functionCall.name` + `functionCall.args` | `{ kind: "tool-call", callId, name, args }` | `tool-call` | Gemini emits complete function-call args, so no delta assembly is needed. |
| `functionResponse.name` + `functionResponse.response` | `{ kind: "source-citation", uri, excerpt }` | `source-citation` | Preserves the returned tool/provenance payload without throwing adapter errors. |
| `inlineData.mimeType: image/*` + `inlineData.data` | `{ kind: "source-citation", uri: "data:<mime>;base64,<data>" }` | `source-citation` | Inline image data is the explicit multimodal mapping. |
| `inlineData` with non-image MIME | no event | none | Non-image inbound blobs are dropped by the reference mapper. |
| candidate `finishReason` | `{ kind: "finish", rawReason }` | `finish` | Shared finish normalization emits at most one terminal finish. |
| HTTP 401 / 403 | `{ kind: "error", httpStatus, message }` | `error` | Maps to `ProviderTransient/Unauthorized`. |
| HTTP 429 or 5xx | `{ kind: "error", httpStatus, message }` | `error` | Maps to `RateLimited` or `Provider5xx`. |

### Anthropic-specific mapping rows

The Anthropic adapter recognizes the Anthropic Messages stream and normalizes it before `mapStream()`:

| Anthropic wire event                                    | Normalized wire event                                | Output event    | Notes                                                 |
| ------------------------------------------------------- | ---------------------------------------------------- | --------------- | ----------------------------------------------------- |
| `content_block_delta` with text delta                   | `{ kind: "text-delta", text }`                       | `text-delta`    | Plain assistant token stream.                         |
| `content_block_start` for `tool_use`                    | buffered tool-call state                             | none yet        | Begins a tool call block keyed by Anthropic block id. |
| `content_block_delta` for partial `tool_use.input_json` | `{ kind: "tool-call-delta", callId, argsJsonDelta }` | assembled later | Shared assembler emits only when JSON is complete.    |
| `content_block_stop` for `tool_use`                     | completed tool call                                  | `tool-call`     | Emits exactly one completed invocation.               |
| reasoning / thinking token stream                       | `{ kind: "reasoning", text }`                        | `reasoning`     | Used for extended-thinking models.                    |
| final message stop                                      | `{ kind: "finish", rawReason }`                      | `finish`        | Emits exactly one terminal finish.                    |
| error with HTTP 429                                     | `{ kind: "error", httpStatus: 429, message }`        | `error`         | Maps to `ProviderTransient/RateLimited`.              |

### Anthropic usage payload shape

Anthropic usage metadata is normalized onto the shared `usage` bag:

| Anthropic field                  | Shared usage field                                                               |
| -------------------------------- | -------------------------------------------------------------------------------- |
| `input_tokens`                   | `inputTokens`                                                                    |
| `output_tokens`                  | `outputTokens`                                                                   |
| `input_tokens + output_tokens`   | `totalTokens`                                                                    |
| prompt cache read/write counters | provider-specific observability only; capability remains `promptCaching: probed` |

### Event-by-event mapping table

| Wire event kind   | Input shape highlights                   | Output `StreamEvent`                      | Report counter    | Notes                                                                                     |
| ----------------- | ---------------------------------------- | ----------------------------------------- | ----------------- | ----------------------------------------------------------------------------------------- |
| `text-delta`      | `text`                                   | `text-delta`                              | `textDeltas`      | Forwarded verbatim.                                                                       |
| `tool-call-delta` | `callId`, `nameDelta?`, `argsJsonDelta?` | none immediately or completed `tool-call` | `toolCalls`       | Assembly is incremental and keyed by `callId`.                                            |
| `tool-call`       | `callId`, `name`, `args`                 | `tool-call`                               | `toolCalls`       | Complete wire tool calls bypass assembly.                                                 |
| `reasoning`       | `text`                                   | `reasoning` only when opted in            | `reasoningEvents` | Default off via `passReasoningToLoop?: false`.                                            |
| `source-citation` | `uri`, `excerpt?`                        | `source-citation`                         | `sourceCitations` | Always surfaced as a first-class stream event.                                            |
| `step-start`      | `stepId`                                 | `step-start` only when opted in           | `stepStarts`      | Default off via `emitStepMarkers?: false`.                                                |
| `step-finish`     | `stepId`                                 | `step-finish` only when opted in          | `stepFinishes`    | Default off via `emitStepMarkers?: false`.                                                |
| `finish`          | `rawReason`, `usage?`                    | `finish`                                  | `finishEvents`    | `rawReason` is mapped; duplicate finish wire events are ignored after the first emission. |
| `error`           | `httpStatus?`, `message`                 | `error`                                   | `errorEvents`     | Typed error mapping is deterministic and side-effect free.                                |

### Finish-reason normalization

`mapFinishReason(rawReason)` maps ai-sdk v6 finish reasons into the core union:

| Raw reason                           | Normalized `FinishReason` |
| ------------------------------------ | ------------------------- |
| `stop`                               | `stop`                    |
| `length`                             | `length`                  |
| `tool_calls` or `tool-calls`         | `tool_calls`              |
| `content_filter` or `content-filter` | `content_filter`          |
| anything else                        | `error`                   |

### Tool-call assembly contract

When the vendor stream arrives as deltas, adapters use the shared assembler contract:

1. Ingest each `tool-call-delta` chunk in arrival order.
2. Keep buffering by `callId` until both conditions are true:
   - a complete tool name has been received, and
   - concatenated `argsJsonDelta` parses as valid JSON.
3. Emit exactly one `tool-call` event for that `callId`.
4. Never emit a partial `tool-call`.
5. If the stream terminates with unfinished or malformed tool-call JSON, emit `error` with typed code rather than throwing from the middle of the stream loop.

This preserves the invariant that the loop's `TOOL_CALL` stage only sees complete invocations.

### Stream invariants

- At most one `finish` event is emitted per request.
- `finish` is terminal for normal completion.
- Cancellation via `signal` stops iteration without synthesizing a normal `finish`.
- `error` events carry one of two classes only: `ProviderTransient` or `ProviderCapability`.
- The adapter boundary has no filesystem side effects.

### Error-code normalization

The base adapter surface reserves these typed codes:

| Class                | Codes                                                                                |
| -------------------- | ------------------------------------------------------------------------------------ |
| `ProviderTransient`  | `NetworkTimeout`, `Provider5xx`, `RateLimited`, `Unauthorized`                       |
| `ProviderCapability` | `MissingStreaming`, `MissingToolCalling`, `ContextWindowTooSmall`, `OutputMalformed` |

Vendor-specific pages may add mapping detail, but they still normalize onto the same base error-event shape.

---

## Adding a new protocol

A third-party adapter packages:

1. A Provider extension with its `protocol` key.
2. Declared capability sets per supported model.
3. A retry policy.
4. Translation logic for outbound requests and inbound streams.
5. A config schema under [Validation Pipeline](Validation-Pipeline).

The wiki does not prescribe implementation; it prescribes the shape the extension must conform to.

---

## Related pages

- [Providers (contract)](Providers)
- [Model Capabilities](Model-Capabilities)
- [Anthropic](Anthropic)
- [OpenAI-Compatible](OpenAI-Compatible)
- [Gemini](Gemini)
- [Capability Negotiation](Capability-Negotiation)
- [Env Provider](Env-Provider)
- [Error Model](Error-Model)

---

## Changelog

### 1.0.0 — initial

- Protocol-adapter shape: `protocol` key resolves an adapter; bundled adapters cover `anthropic`, `openai-compatible`, `gemini`; third-party adapters register through the Provider extension contract.
- Comprehensive ai-sdk v6 → `StreamEvent` mapping table with per-vendor specialization rows for Anthropic, OpenAI-compatible (chat-completions and responses), and Gemini.
- Wire mapping is **core and unversioned**: future ai-sdk majors update this page in place; the mapping is not part of any per-extension `contractVersion`.
- Narrow adapter surface: `request({system, messages, tools, params, signal}, host) => AsyncIterable<StreamEvent>`. `system` carries the merged system-prompt layer; each adapter renders it per its wire shape and places the cache breakpoint at the appropriate seam — see [Prompt Caching](Prompt-Caching).
- Stream invariants: at most one `finish` per request; `error` events carry `ProviderTransient` or `ProviderCapability` only; tool-call assembly completes before emission to `TOOL_CALL`.

### 1.1.0 — `params` shape pinned to Provider Params; stream-gate cross-references

- Outbound `params` row replaces the freeform "Temperature, top-p, max-tokens, and vendor-specific knobs" wording with a reference to [Provider Params](Provider-Params). The shape is the two-zone form (curated common bucket plus adapter-native bucket); the native bucket mirrors the AI SDK's `providerOptions.<vendor>` shape verbatim. Wire snake_case is rejected at validation; only the AI SDK camelCase form is accepted.
- Inbound stream-mapping rows for `reasoning`, `step-start`, and `step-finish` add a parenthetical pointer to the provider config `stream` block where their gates live. The page does not redefine the gates — see [Provider Params § Stream gates](Provider-Params#stream-gates-separate-sibling-block) for the canonical contract.
- Reasoning events are documented as **emit-only on the event bus**. Manifest persistence of reasoning content is governed separately by adapter-specific options — Anthropic's `defaultParams.sendReasoning` (default `true` in v1) controls whether prior reasoning blocks are round-tripped through `messages` and persisted in the manifest. See [Provider Params § Reasoning persistence policy](Provider-Params#reasoning-persistence-policy-sendreasoning).
- The wire-mapping subsection remains **core and unversioned** as in 1.0.0; this version bump is for the `params` shape and stream-gate cross-references, which are part of the contract.
