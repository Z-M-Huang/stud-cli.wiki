# Model Capabilities

The set of capabilities a model exposes — streaming, tool calling, structured output, multimodal inputs, context window size, reasoning / thinking. Capabilities drive [Capability Negotiation](../contracts/Capability-Negotiation) and are the basis for **fail-fast** `/model` and `/provider` switches.

---

## The capability set

```mermaid
classDiagram
    class CapabilitySet {
        streaming : bool
        toolCalling : bool | strict
        structuredOutput : bool
        multimodalInputs : Set~string~
        contextWindow : tokens
        reasoning : bool
        parallelToolCalls : bool
        maxOutputTokens : tokens
    }
```

| Capability | Meaning |
|---|---|
| `streaming` | Model can stream tokens back (vs whole-response). |
| `toolCalling` | `false` / `true` (best-effort) / `strict` (adapter guarantees tool-call adherence). |
| `structuredOutput` | Model can enforce a JSON shape (function-call or native structured output). |
| `multimodalInputs` | Set of MIME-family tags supported: `image`, `audio`, `video`, `pdf`, `text`. |
| `contextWindow` | Maximum input tokens. |
| `reasoning` | Emits a visible "thinking" / "reasoning" stream (Anthropic extended thinking, OpenAI reasoning summaries). |
| `parallelToolCalls` | Model can propose multiple tool calls in a single response. |
| `maxOutputTokens` | Maximum tokens in a single response. |

The set may grow across contract versions. See [Capability Negotiation](../contracts/Capability-Negotiation) and [Versioning and Compatibility](../contracts/Versioning-and-Compatibility).

---

## Declared vs probed

```mermaid
flowchart LR
    Decl[adapter declares<br/>CapabilitySet for model] --> Merge[merge with<br/>runtime probe]
    Probe[runtime probe<br/>optional] --> Merge
    Merge --> Session[session capability set]
```

- **Declared** — the adapter ships a capability map for each model it knows. Fast, offline.
- **Probed** — at session start (or on `/model`), the adapter may test a capability (e.g., send a minimal tool-calling request). Correct, slower.

Most bundled adapters declare capabilities. Probing is used when the provider is a proxy / compatibility layer whose backing model is not statically knowable.

---

## Session capability contract

At session start, core computes the **session capability contract**:

- Every capability declared as required by any extension (Providers, Context Providers, Hooks, SM, Commands, Tools).
- Merged into a single contract.
- Compared against the active provider's model capabilities.
- Mismatch → session refuses to start with a capability diagnostic.

Example:

- Extension X requires `streaming: true`.
- Extension Y requires `toolCalling: strict`.
- Extension Z requires `contextWindow >= 128_000`.

Session contract: `{ streaming: true, toolCalling: strict, contextWindow >= 128_000 }`.

Active model with `{ streaming: true, toolCalling: true, contextWindow: 64_000 }` → mismatch on `contextWindow`. Session refuses.

---

## Hot-switch fail-fast

`/model` and `/provider` revalidate against the session contract:

- Target model supports all contract capabilities → switch proceeds.
- Target model missing one → command fails with explanation.

No silent fallback. The user picks a different target or updates extensions to drop the dependency. See [Capability-Mismatch-Switch flow](../flows/Capability-Mismatch-Switch).

---

## Levels of dependency

Extensions declare capability needs at three levels:

| Level | Semantics |
|---|---|
| `hard` | Required. Mismatch → session refuses / switch fails. |
| `preferred` | Reduced functionality without; no hard failure. |
| `probed` | Checked at runtime; may be discovered unsupported mid-session. |

See [Capability Negotiation](../contracts/Capability-Negotiation).

---

## Tool calling: `true` vs `strict`

Tool calling has two tiers because tool-calling quality varies:

- `true` — the model **can** emit tool calls in the expected syntax, but may hallucinate or drift.
- `strict` — the adapter guarantees syntactic validity (e.g., via native constrained decoding or server-side validation).

Workflows depending on tool-calling **determinism** should require `strict`.

---

## Context window subtleties

- The declared `contextWindow` is a **token count**, not a character count.
- Tokenization differs per provider; the adapter counts tokens using the vendor's tokenizer.
- Per-provider quirks (reserved tokens for reasoning, etc.) are deducted from the usable window by the adapter.

Context budgeting in [Context Assembly](../context/Context-Assembly) uses the **usable** window, not the nominal one.

---

## Multimodal

Inputs are tagged by MIME family. An extension contributing a PDF to context declares `pdf` in its needed `multimodalInputs`. Session refuses to start with a text-only model if PDF is hard-required.

Output modality is assumed text in v1. Audio / image / video output is out of scope.

---

## Capability drift (MCP, remote)

Remote providers and MCP servers can change capabilities between sessions:

- A provider upgrade may add or remove features.
- An MCP server re-handshake may advertise different tools / prompts / resources.

Core emits `CapabilityMismatch` events when drift is detected mid-session. SM / hooks can react; core does not auto-correct. See [State Machines](../contracts/State-Machines), [Determinism and Ordering](../runtime/Determinism-and-Ordering).

---

## Recording capabilities in the manifest

The [Session Manifest](../core/Session-Manifest) records the session capability contract and the active provider's model capabilities at session start. Reload appends a new revision with the updated pair. Resume validates the contract against the persisted entry — any mismatch is a resume error.

---

## Related pages

- [Capability Negotiation](../contracts/Capability-Negotiation)
- [Protocol Adapters](Protocol-Adapters)
- [Providers (contract)](../contracts/Providers)
- [Anthropic](Anthropic)
- [OpenAI-Compatible](OpenAI-Compatible)
- [Gemini](Gemini)
- [Session Manifest](../core/Session-Manifest)
- [Capability-Mismatch-Switch flow](../flows/Capability-Mismatch-Switch)
