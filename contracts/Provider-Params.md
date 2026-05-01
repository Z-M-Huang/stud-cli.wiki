# Provider Params

How the `defaultParams` and runtime-override surfaces are shaped, validated, merged, and surfaced to the active adapter. The contract that pins **what goes inside** `providers.<id>.defaultParams` and what `--param` / `/params` may set at runtime.

> `contractVersion`: **1.0.0**

> **Verified against:** `ai@6.0.172`, `@ai-sdk/anthropic@3.0.73`, `@ai-sdk/openai@3.0.55`, `@ai-sdk/google@3.0.66` — verification date **2026-05-01**. Re-verified on every dependency bump that touches `ai` or any `@ai-sdk/*` provider package, plus a quarterly drift pass on adapter pages. Each adapter page repeats the verification line for the package it covers.

---

## Intent

Each Provider entry in [Settings Shape](Settings-Shape) carries a `defaultParams` object plus a sibling `stream` block. This page pins the shape of those two surfaces, the rules for combining them across configuration scopes and runtime overrides, and the diagnostic taxonomy for every way a value can fail to apply.

The user-visible question this page answers: **"How do I configure reasoning effort, thinking budget, sampling, and other adapter-tunable knobs across the bundled providers?"**

The architectural question this page answers: **"What is the canonical shape of the request-tuning bag, and how does it route to each adapter's native option set without growing a unified abstraction the wiki must maintain?"**

---

## Scope

**This page covers:**

- The two-zone shape of `defaultParams`: a curated common bucket plus an adapter-native bucket.
- The canonical-shape rule (AI SDK camelCase, single accepted form).
- The forbidden-key invariants for credential-shaped names.
- The merge precedence for `defaultParams` and runtime overrides.
- The capability-mismatch diagnostic taxonomy (no silent drops).
- The SDK-vs-wire drift policy.
- The Anthropic-specific reasoning-persistence policy (`sendReasoning`).

**This page does not cover:**

- Each adapter's individual native field set — that belongs on [Anthropic](Anthropic), [OpenAI-Compatible](OpenAI-Compatible), and [Gemini](Gemini).
- Stream-gate semantics — see the `stream` block on [Providers](Providers#configuration-schema) and the cross-references on each adapter page.
- Cache identity and invalidation — owned by [Prompt Caching](Prompt-Caching).
- The `/params` and `--param` invocation syntax — covered in [Bundled](Bundled) and [Launch Arguments](Launch-Arguments). Audit shape is in [Audit Trail](Audit-Trail).
- Stage-local params — out of scope in v1; stages inherit the orchestrator's `(providerId, modelId)` pair AND the orchestrator's effective params bag per [Stage Definitions](Stage-Definitions).

---

## Shape

```mermaid
classDiagram
    class DefaultParams {
        +CommonBucket common
        +AdapterNativeBucket native
    }
    class CommonBucket {
        +number temperature
        +number topP
        +number topK
        +number maxOutputTokens
        +string[] stopSequences
        +number seed
    }
    class AdapterNativeBucket {
        +per_adapter_configSchema fields
    }
    DefaultParams --> CommonBucket : "universal"
    DefaultParams --> AdapterNativeBucket : "per provider entry"
```

The `defaultParams` object is a flat map at the JSON level — `common` and `native` are conceptual zones, not nested objects in the on-disk shape. Validation and adapter logic distinguish the two zones by which fields are listed in the [common bucket](#common-bucket) versus declared by the active adapter's `configSchema`.

A worked example with one common-bucket field and one adapter-native field on an Anthropic provider entry:

```json
{
  "providers": {
    "anthropic-prod": {
      "protocol": "anthropic",
      "apiKeyRef": { "kind": "env", "name": "ANTHROPIC_API_KEY" },
      "models": ["claude-opus-4-7"],
      "defaultParams": {
        "temperature": 0.7,
        "effort": "high"
      },
      "stream": {
        "passReasoningToLoop": false,
        "emitStepMarkers": false
      }
    }
  }
}
```

---

## Canonical shape — AI SDK camelCase

The single accepted shape is the Vercel AI SDK's `providerOptions.<vendor>` form per the package tuple in the verification line above. Wire snake_case names (the form the user sees in official provider docs — `reasoning_effort`, `output_config.effort`, `thinking_config.thinking_budget`) are not accepted in `defaultParams`. The Validation Pipeline rejects wire snake_case with a `ParamWireShape` diagnostic that names the camelCase equivalent.

This is one of the [single accepted shapes per "one way to do each thing"](Glossary#load-bearing-vocabulary). Dual-shape acceptance was rejected because:

- Dual-shape doubles the validation surface and the failure modes.
- Wire snake_case differs across providers (`reasoning_effort` vs `output_config.effort` vs `thinking_config.thinking_budget`); a single canonical shape lets users keep a single mental model.
- The SDK shape mostly matches official provider docs already; the few casing shifts (`reasoning_effort` → `reasoningEffort`, `thinking_config.thinking_budget` → `thinkingConfig.thinkingBudget`) are isolated to subfield names and called out as translation notes on each adapter page.

---

## Common bucket — curated subset

Six universal knobs every adapter forwards:

| Field | Type | Meaning |
|---|---|---|
| `temperature` | number | Sampling temperature. |
| `topP` | number | Nucleus-sampling cutoff. |
| `topK` | number | Top-K sampling. |
| `maxOutputTokens` | number | Maximum tokens the model may emit. |
| `stopSequences` | string[] | Stop strings. |
| `seed` | number | Sampling seed where supported. |

The set is **curated, not exhaustive**. Provider-specific sampling controls — `presencePenalty`, `frequencyPenalty`, `logitBias`, `maxCompletionTokens` — live on the adapter-native page that supports them (today, OpenAI). Adding a provider-specific sampling field to the common bucket would mislead authors of the providers that ignore it.

Adapters internally rename common-bucket camelCase to wire (e.g., `maxOutputTokens` → wire `max_tokens` for OpenAI; `maxOutputTokens` → wire `generationConfig.maxOutputTokens` for Gemini). Adapter pages document these renames as translation notes.

When a common-bucket field cannot apply on the active model (e.g., reasoning models that ignore `temperature`), the adapter emits `ParamUnsupportedOnActive` at validation or `/model` switch — never silent drop. See [Capability-mismatch behavior](#capability-mismatch-behavior).

---

## Adapter-native bucket — per-provider fields

Each adapter's `configSchema` declares the fields and values it accepts, mirroring the Vercel AI SDK's `providerOptions.<vendor>` shape verbatim. The fields in this bucket are collectively called **provider-native params** (see [Glossary](Glossary)). Mirroring the AI SDK shape avoids the maintenance cost of a unified mapping table and keeps the wiki spec close to the provider's own documentation as adapters evolve.

The complete native-field tables live on each bundled adapter's page:

- [Anthropic](Anthropic#native-fields) — `effort`, `thinking` (with nested `display`), `sendReasoning`, `speed`, `inferenceGeo`, `taskBudget`, `toolStreaming`, `structuredOutputMode`, `disableParallelToolUse`, `metadata` (shaped around `userId`), `contextManagement`, plus reserved keys `cacheControl`, `mcpServers`, `anthropicBeta`, `container`.
- [OpenAI-Compatible](OpenAI-Compatible#native-fields) — `reasoningEffort`, `reasoningSummary`, `forceReasoning`, `textVerbosity`, `serviceTier`, `safetyIdentifier`, `systemMessageMode`, plus the full set of `OpenAILanguageModelResponsesOptions` fields and Chat-Completions sampling extras (`presencePenalty`, `frequencyPenalty`, `logitBias`, `maxCompletionTokens`). Reserved: `promptCacheKey`, `promptCacheRetention`, `instructions`, `prediction`.
- [Gemini](Gemini#native-fields) — `thinkingConfig.{ thinkingBudget, thinkingLevel, includeThoughts }`, `safetySettings`, `responseModalities`, `imageConfig`, `structuredOutputs`, `audioTimestamp`, `mediaResolution`, `labels`. Reserved: `cachedContent` (singular), top-level `threshold`.

Per-model gating (e.g., Anthropic `xhigh` on Opus 4.7 only; OpenAI `xhigh` on models after GPT-5.1-Codex-Max; Gemini 3 Pro `thinkingLevel` `low | high` only) is documented on each adapter page, not duplicated here.

---

## Forbidden key names

Validation rejects any `defaultParams` key matching credential-shaped names at any depth in the tree:

- `apiKey`
- `api_key`
- `authorization`
- `bearer`
- `x-api-key`
- `authorizationToken` (the field name inside Anthropic's `mcpServers`, which is reserved as a whole in v1)
- Any other credential-shaped HTTP header name

Plus, value-level secret-shape patterns from [Secrets Hygiene](Secrets-Hygiene) (Bearer-token shapes, JWT shape, leading `sk-`/`pk-`/etc.) are rejected by the Validation Pipeline regardless of which key they appear under.

Forbidden-key rejection is **defense in depth** — a key called `api_key` is unambiguous misuse even when its value happens not to match a secret pattern. It also catches the case where a user pastes a vendor option that includes a credential-shaped subfield without realizing it.

---

## SDK-vs-wire drift policy

The wiki spec lists wire-supported values per official provider docs; the adapter forwards values verbatim to the AI SDK. When the SDK type lags the wire (a provider has shipped a value the SDK has not yet typed), TypeScript users may see warnings, but the wire request still succeeds.

As of the verification date in the pinning header, the lag set is mostly empty:

- Anthropic `effort` — fully typed `low | medium | high | xhigh | max` in `@ai-sdk/anthropic@3.0.73`.
- Gemini `thinkingLevel` — fully typed `minimal | low | medium | high` in `@ai-sdk/google@3.0.66`.
- OpenAI `reasoningEffort` — fully typed `none | minimal | low | medium | high | xhigh` in `@ai-sdk/openai@3.0.55`.

The policy applies prospectively. When a provider ships a new value before the SDK adds it to the typed enum, the adapter's `configSchema` lists the new value (sourced from the provider's official docs), the wiki adapter page lists it under "Native fields," the adapter forwards it verbatim, and the SDK type-warning is documented as the known cost of pure pass-through.

---

## Reasoning persistence policy — `sendReasoning`

Anthropic's adapter exposes `sendReasoning` as a top-level field that defaults to `true`. When `true`, prior assistant reasoning blocks are included in subsequent requests' `messages` — the model sees its own thinking from earlier turns. When `false`, reasoning is excluded and thinking continuity is lost across turns.

**v1 design: `sendReasoning: true` (the SDK default).** This preserves Anthropic's recommended thinking-continuity posture at the cost of larger manifests and reasoning content participating in the rolling cache prefix.

Six explicit consequences land on cross-cutting contract pages:

| Concern | Where documented | Behavior |
|---|---|---|
| **Manifest size** | [Session Manifest](Session-Manifest), [Session Resume](Session-Resume) | Manifest persists assistant `content` array including thinking blocks. Manifest size scales with thinking depth. Resume emits `ManifestSizeBudgetExceeded` before hydration when the persisted manifest exceeds a configured threshold. |
| **Cache prefix** | [Prompt Caching](Prompt-Caching) | Reasoning content is part of the rolling cache prefix; cache hit rate scales with prefix stability across turns. |
| **Compaction** | [Compaction and Memory](Compaction-and-Memory) | Reasoning blocks are a compactable content type with explicit retention rules (verbatim / summarized / dropped / cleared by provider-native context-management). Compaction never fabricates provider-native thinking blocks from summaries. |
| **Audit and export** | [Audit Trail](Audit-Trail) | Reasoning content is durable conversation content for persistence, sensitive derived content for logs/audit/exports/summaries. Secrets-Hygiene patterns extend to reasoning text. |
| **Provider switch** | [Capability Mismatch Switch flow](Capability-Mismatch-Switch) | Anthropic reasoning blocks may not round-trip to OpenAI/Gemini. Adapter emits `ReasoningProviderPortabilityWarning` and either strips or normalizes reasoning blocks per the destination adapter. |
| **Provider-native context management** | [Compaction and Memory](Compaction-and-Memory) | Anthropic `contextManagement` (provider-native context editing) interacts with core Compaction. Precedence: core Compaction wins. Validation emits `DoubleCompactionConfigured` when both surfaces are configured. |

Users wanting smaller manifests opt into `sendReasoning: false` per provider entry. The trade-off (loss of thinking continuity across turns) is documented on the [Anthropic](Anthropic) adapter page.

`sendReasoning` is Anthropic-specific. OpenAI and Gemini reasoning surfaces have different round-trip semantics — see each adapter's page.

---

## Merge layers — precedence

Two layers in v1, from lowest to highest precedence:

1. **Provider `defaultParams`** under `providers.<id>.defaultParams` in `settings.json`. Static; layered through bundled / global / project per [Configuration Scopes](Configuration-Scopes). The merge follows the same name-based override rule as the rest of the providers map: later-layer wins.
2. **Session/runtime overrides** set via launch-arg `--param <path=value>` (repeatable; see [Launch Arguments](Launch-Arguments)) or the `/params` slash command (see [Bundled](Bundled)). Live in session-runtime state.

**Runtime overrides are not persisted to the [session manifest](Session-Manifest).** On resume, the session re-applies `defaultParams` from the merged settings layers; pre-crash overrides are gone. [Session Resume](Session-Resume) emits `RuntimeParamsNotResumed` when the prior audit trail records pre-crash overrides, enumerating the affected param paths so the user can re-issue them.

Per-model overrides under one provider entry are **not supported** in v1. Users who want different params per model split into multiple provider entries. Splitting incurs a documented cache-cold-start cost: each split entry has its own `(providerId, modelId)` cache slot, so `/provider`-switching across them starts a fresh cache. See [Prompt Caching](Prompt-Caching).

SM-stage-local params are **deferred** to a future contract revision. [Stage Definitions](Stage-Definitions) explicitly states that stages inherit the orchestrator's provider and model in v1; stages also inherit the orchestrator's effective params bag.

---

## Capability-mismatch behavior

Two cases. No silent drops in either.

### Case A — declarative drift at validation time

User sets a field or value the active provider's `configSchema` does not accept. The Validation Pipeline emits `ParamUnsupportedOnActive`, with two flavors to keep noise manageable:

- **Load-time "declared model may reject"** — provider entry lists multiple models; value applies to some but not others. Informational; grouped at validation; emitted once per provider entry per offending param path.
- **Active-model diagnostic** — the currently-active model rejects the value at request time. Louder; surfaced both at validation AND on `/model`/`/provider` switch.

### Case B — runtime drift on `/model` or `/provider` switch

[Capability Negotiation](Capability-Negotiation) runs on every switch. Its diagnostic shape gains a `paramsAffected` field:

```
paramsAffected: {
  paramPath: string[],        // e.g., ["effort"] or ["thinkingConfig", "thinkingLevel"]
  reason: string,              // e.g., "model 'gpt-4o' has reasoning: absent"
  activeModelId: string,       // the destination model's id
  currentValue: any,           // the current value (redacted via the same audit redaction pipeline)
  sourceLayer: "defaultParams" | "launch" | "/params"  // where the value came from
}[]
```

The diagnostic is `preferred-unmet`-class — the switch is **not** blocked. The user is told exactly which params will not apply post-switch and where each value came from, so they can react.

---

## Stream gates — separate sibling block

The two flags `passReasoningToLoop` and `emitStepMarkers` are not generation parameters. They filter the inbound AI-SDK stream events. They live as a sibling block on each provider entry, NOT inside `defaultParams`:

```json
{
  "providers": {
    "anthropic-prod": {
      "protocol": "anthropic",
      "defaultParams": { "effort": "high" },
      "stream": {
        "passReasoningToLoop": false,
        "emitStepMarkers": false
      }
    }
  }
}
```

Locked at provider config; no `/params` mutation. Stream gates govern event-bus delivery only — not manifest persistence (which is governed by `sendReasoning` on Anthropic). See [Protocol Adapters](Protocol-Adapters) for the inbound stream-mapping table that lists the gated events.

---

## Reserved options across adapters

Reservations protect contract surfaces that another contract owns. Each adapter's page enumerates its reserved set; the categories below are normative across all adapters:

| Reserved category | Owned by | Example fields |
|---|---|---|
| Cache identity and markers | [Prompt Caching](Prompt-Caching) | OpenAI `promptCacheKey` / `promptCacheRetention`; Gemini `cachedContent`; Anthropic `cacheControl` |
| Second system-prompt surfaces | [Context Assembly](Context-Assembly) | OpenAI `instructions`; OpenAI `systemMessageMode: "remove"` (loud diagnostic / rejected when system layer is load-bearing) |
| Credentials | [Secrets Hygiene](Secrets-Hygiene) | Anthropic `mcpServers` (contains `authorizationToken`); credential-shaped header keys |
| Beta/version channel | adapter version | Anthropic `anthropicBeta` |
| Agent-skills configuration | future agent-skills contract | Anthropic `container` |
| Speculative-decoding hints | future decoding-hints contract | OpenAI `prediction` |
| Top-level `threshold` (Gemini) | clarification pending | reserved to avoid double-spec with `safetySettings.threshold` |

Future contract revisions may unlock specific reservations through explicit override mechanisms; see each adapter page for the rationale and the proposed unlock path.

---

## Validation summary

The [Validation Pipeline](Validation-Pipeline) enforces, in order:

1. **Shape** — `defaultParams` is a JSON object; `stream` is a JSON object; both are optional.
2. **Forbidden keys** — credential-shaped names at any depth fail validation immediately.
3. **Forbidden values** — Secrets-Hygiene patterns fail validation immediately.
4. **Wire-shape rejection** — wire snake_case keys (e.g., `reasoning_effort`, `output_config.effort`) fail validation with a `ParamWireShape` diagnostic naming the camelCase equivalent.
5. **Schema** — every key must be listed in either the [common bucket](#common-bucket) or the active adapter's `configSchema`; unknown keys fail with `ParamUnknown`.
6. **Reserved keys** — keys reserved by another contract fail with `ParamReserved`, naming the owning contract.
7. **Cross-field constraints** — adapter-specific (e.g., legacy Anthropic `thinking.budgetTokens < maxOutputTokens`) — fail with `ParamCrossFieldInvalid`.
8. **Capability-mismatch** — values that pass the above but cannot apply on the active model emit `ParamUnsupportedOnActive` (warning, not error) per the rules in [Capability-mismatch behavior](#capability-mismatch-behavior).

---

## Related pages

- [Providers](Providers) — the top-level Provider config-schema where `defaultParams` and `stream` sit.
- [Settings Shape](Settings-Shape) — where Provider entries are layered.
- [Anthropic](Anthropic), [OpenAI-Compatible](OpenAI-Compatible), [Gemini](Gemini) — per-adapter native-field tables.
- [Protocol Adapters](Protocol-Adapters) — outbound translation of `params`; inbound stream events the `stream` gates filter.
- [Capability Negotiation](Capability-Negotiation) — the `paramsAffected` diagnostic enrichment.
- [Validation Pipeline](Validation-Pipeline) — schema, forbidden keys, capability-mismatch surfacing.
- [Prompt Caching](Prompt-Caching) — reasoning content in the rolling cache prefix; reserved cache-identity options.
- [Compaction and Memory](Compaction-and-Memory) — reasoning blocks as a compactable content type.
- [Session Manifest](Session-Manifest), [Session Resume](Session-Resume) — manifest size threshold; runtime params not persisted.
- [Audit Trail](Audit-Trail) — `/params` and `--param` records carry redacted deltas.
- [Launch Arguments](Launch-Arguments) — the `--param` flag.
- [Bundled](Bundled) — the `/params` slash command.
- [Event Bus](Event-Bus) — the `ParamsChanged` event.
- [Event and Command Ordering](Event-and-Command-Ordering) — `/params` turn-safety.

---

## Changelog

### 1.0.0 — initial

- Two-zone shape (curated common bucket + adapter-native bucket); single canonical AI SDK camelCase form; wire snake_case as translation notes only.
- Per-adapter native-field tables delegated to [Anthropic](Anthropic), [OpenAI-Compatible](OpenAI-Compatible), [Gemini](Gemini).
- Forbidden key names, forbidden value shapes, reserved keys (cache identity, second system-prompt surfaces, credentials, beta channels, agent-skills, decoding hints).
- SDK-vs-wire drift policy.
- Reasoning persistence policy with `sendReasoning: true` v1 default and six explicit consequences cross-linked.
- Two-layer merge (provider `defaultParams` ← session/runtime override). SM-stage-local params deferred. Per-model overrides handled by multi-entry split with documented cache-cold-start cost.
- Capability-mismatch fail-loud via `ParamUnsupportedOnActive` (two flavors) and `paramsAffected` diagnostic enrichment in Capability Negotiation.
- Stream gates documented as a sibling `stream` block; emit-only on event bus; locked at provider config.
- Pinned source: `ai@6.0.172`, `@ai-sdk/anthropic@3.0.73`, `@ai-sdk/openai@3.0.55`, `@ai-sdk/google@3.0.66` (verified 2026-05-01).
