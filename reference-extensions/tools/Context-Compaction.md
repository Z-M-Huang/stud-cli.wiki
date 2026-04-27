# Context-Compaction

Bundled tool. Explicit compaction trigger. The tool itself does not summarize — it asks core's compaction subsystem to run now, which delegates summarization to agentool's `compactMessages` function. Sensitivity: `read`.

Reference only. Normative compaction behavior in [Compaction and Memory](Compaction-and-Memory).

---

## Shape

| Field | Meaning |
|---|---|
| Name | `Compact` |
| Sensitivity | `read` |
| Inputs | `targetTokens?` — desired output budget for the compacted history. |
| Output | `{ beforeTokens, afterTokens, summaryRef }`. |

---

## Implementation

```mermaid
sequenceDiagram
    autonumber
    participant LLM
    participant Core
    participant Tool as "Compact tool<br/>(in-tree)"
    participant agentool as "agentool/<br/>compactMessages"
    LLM->>Core: tool call Compact
    Core->>Tool: execute
    Tool->>agentool: compactMessages(history, options)
    agentool-->>Tool: compacted messages
    Tool->>Core: replace older history<br/>with compacted block
    Core-->>LLM: "{ beforeTokens, afterTokens, summaryRef }"
```

`compactMessages` is a pure function — it returns the new message array and the caller persists it. The Compact tool is the call site for the LLM-/SM-facing path; the message loop calls the same function directly for threshold-driven and `ContextOverflow`-recovery compaction.

The tool is one of stud-cli's few in-tree tools. It exists because compaction must persist its result into session state — agentool ships `compactMessages` as a function precisely so the caller decides when to compact and where the result goes. See [Bundled Tools](Bundled-Tools) for why other tools are sourced from agentool directly.

---

## When to use

The tool exists so an SM or a workflow can decide compaction should fire before the threshold would otherwise trigger it. See [Compaction and Memory](Compaction-and-Memory).

- The SM anticipates a long tool-output-heavy stretch and wants predictable context space.
- The user explicitly asks the assistant to "compact now."
- A workflow wants compaction at a known turn boundary (e.g., every 10 turns) for deterministic context layout.

Note: repeated explicit compaction does not guarantee determinism, because LLM-generated summaries are non-deterministic in v1. See [Determinism and Ordering](Determinism-and-Ordering).

---

## Threshold and post-failure paths

Threshold-fired and `ContextOverflow`-recovery compaction use the same `compactMessages` function — the message loop calls it directly without going through the tool. The Compact tool is the LLM-/SM-facing entry point only. See [Compaction and Memory § When compaction fires](Compaction-and-Memory#when-compaction-fires).

---

## Security

- The tool operates on session state; it does not reach the network directly. It does indirectly cause an LLM request via the session's compaction provider.
- Compaction summaries may inherit any redaction applied to history by post-tool hooks. Sensitive content in old turns is the session's responsibility, not the compaction tool's.

---

## Related pages

- [Tools (contract)](Tools)
- [Bundled Tools](Bundled-Tools)
- [Compaction and Memory](Compaction-and-Memory)
- [State Machines](State-Machines)
- [Determinism and Ordering](Determinism-and-Ordering)
- [agentool repo](https://github.com/Z-M-Huang/agentool)
