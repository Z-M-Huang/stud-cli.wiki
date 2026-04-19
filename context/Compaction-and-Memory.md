# Compaction and Memory

How a session handles conversation history that exceeds the model's context window: summarization, token budgeting, the non-determinism implication, and why deterministic workflows need to design around it.

---

## The problem

Every LLM has a finite context window. A long session — many turns, many tool calls — accumulates history that eventually exceeds it. Compaction is the process of summarizing old history into a smaller representation so newer content fits.

Compaction is a **core subsystem**. Extensions cannot replace it, but can influence it (SM may force compaction earlier; Context Providers may contribute to the compaction summary).

---

## When compaction fires

```mermaid
flowchart TD
    Assembly[context assembly] --> Check{fits in<br/>model window?}
    Check -->|yes| Send[send request]
    Check -->|no, near limit| Warn[emit threshold event]
    Warn --> Compact[compact history]
    Compact --> Retry[rebuild request]
    Retry --> Send
```

Triggers:

- **Threshold**: the request token count crosses a configured fraction of the model window (default 80%).
- **Explicit**: the user runs `/compact`.
- **Post-failure**: a `ContextOverflow` from the provider forces compaction as a recovery path.

---

## What gets compacted

| Section | Compactable? |
|---|---|
| System prompt | No. It is considered load-bearing. |
| Recent N turns | No. The window of "fresh" history is preserved. |
| Older turns | Yes. Summarized into a "compacted history" block. |
| Tool outputs | Yes — often more compactable than messages. |
| Compacted history (prior) | Yes — further compacted as needed. |
| Context Provider contributions | No. Re-computed each turn. |

The boundary between "recent" and "older" is the session's compaction threshold — configurable, default is something like "last 4 turns."

---

## How compaction runs

```mermaid
sequenceDiagram
    autonumber
    participant Core
    participant Provider as "compaction provider<br/>(bundled: LLM-based)"
    participant LLM
    Core->>Provider: request summary<br/>(older history + prior compaction)
    Provider->>LLM: summarization call
    LLM-->>Provider: summary text
    Provider-->>Core: compacted block
    Core->>Core: replace older history<br/>with compacted block
    Core->>Core: re-assemble next request
```

The bundled compaction provider uses the session's active LLM provider with a compaction-specific prompt (from the [Prompt Registry](../core/Prompt-Registry)). Compaction itself is core — see [Extensibility Boundary](../overview/Extensibility-Boundary). Extensions influence it (SM may force or defer; Context Providers may contribute the compaction prompt or ambient context) but cannot replace the subsystem.

---

## Non-determinism, loudly

**Compaction is non-deterministic** when it uses an LLM to produce summaries:

- The same history compacted twice may yield different summaries.
- Downstream decisions (SM transitions, hook guards, tool choices) reading compacted content inherit that non-determinism.
- Replaying a session that crossed a compaction boundary is not guaranteed to produce the same future turns.

This is called out loudly because:

- Deterministic workflows are a primary use case for stud-cli (see the user's state-machine motivation).
- A silent LLM-summarization step that flips determinism on its head would be a rug-pull.

---

## Designing around compaction (for deterministic workflows)

Two strategies:

1. **Size the context to avoid compaction.** Keep turns small; use Context Providers that load pertinent info per turn rather than accumulating history.
2. **Configure a deterministic compaction mode** on the core compaction subsystem (e.g., "drop tool outputs older than N turns; keep everything else verbatim until the window"). Core may ship alternative compaction modes under a configuration key; the subsystem remains core. This trades fidelity for predictability.

Either strategy is compatible with v1. The wiki does not pick one; workflows pick.

---

## Memory vs compaction

**Memory** in v1 is conversation history. stud-cli does not ship a long-term, cross-session "memory" store. Long-term memory (facts the assistant should remember across sessions) is a **workflow choice**:

- A Context Provider can read project files (e.g., CLAUDE.md-style conventions) and contribute them at COMPOSE_REQUEST.
- A Session Store that persists a "memory" slot can be composed with a Context Provider that reads from it.
- A third-party extension can ship a memory category — but it is a Context Provider in the v1 taxonomy, not a separate kind.

The wiki does not promise a bundled memory system. See [Extensibility Boundary](../overview/Extensibility-Boundary).

---

## Compaction and Context Providers

Context Provider contributions are **re-assembled per turn** and are not part of the history that gets compacted. A provider returning the same data each turn pays that token cost each turn. If a provider's content should be part of long-term session memory, the provider itself must handle persistence (via a state slot — see [Extension State](../contracts/Extension-State)).

---

## Compaction and SM

The SM does not force compaction directly. Each [stage execution](../core/Stage-Executions) runs a fresh LLM transcript with its own `turnCap` and `allowedTools`, so compaction pressure is bounded per stage. A stage authored to keep transcripts short avoids compaction entirely; a long-running stage with a high `turnCap` will see compaction fire on threshold just like any other composition.

Orchestrator-level compaction (outside stage executions) follows the same thresholds and can be invoked by `/compact` per [Commands](../contracts/Commands).

See [State Machines](../contracts/State-Machines) and [Stage Definitions](../contracts/Stage-Definitions).

---

## Compaction and audit

Compaction events are audited:

- `CompactionThresholdHit` — threshold crossed.
- `CompactionStarted` — compaction provider invoked.
- `CompactionCompleted` — summary integrated.
- `CompactionFailed` — compaction errored (e.g., provider unavailable).

The audit records reference the compaction provider used, the token counts before/after, and the correlation ID to the turn that triggered compaction. See [Audit Trail](../operations/Audit-Trail).

---

## Failure modes

| Failure | Handling |
|---|---|
| Compaction provider errors | Retry per the provider's retry policy; if still failing, the turn errors with `ContextOverflow`. |
| Summary exceeds reserved budget | Emit `CompactionSummaryOversize` diagnostic; re-attempt with a tighter prompt; eventually truncate. |
| Compaction loop (summary grows each turn) | Emit `CompactionNoProgress` diagnostic; user / SM intervenes. |

---

## Security

Compaction summaries are derived from conversation history, which may contain sensitive user input. The compaction provider inherits the same constraints as any LLM request:

- Env values are not inlined.
- Tool outputs have already been redacted per the tool's contract and any post-tool hooks.
- The summary text, once produced, is treated like any other LLM-generated content (untrusted, possibly prompt-injection-bearing).

See [LLM Context Isolation](../security/LLM-Context-Isolation), [Secrets Hygiene](../security/Secrets-Hygiene).

---

## Related pages

- [Context Assembly](Context-Assembly)
- [Context Providers (concept)](Context-Providers)
- [Context Providers (contract)](../contracts/Context-Providers)
- [State Machines](../contracts/State-Machines)
- [Prompt Registry](../core/Prompt-Registry)
- [Determinism and Ordering](../runtime/Determinism-and-Ordering)
- [Audit Trail](../operations/Audit-Trail)
