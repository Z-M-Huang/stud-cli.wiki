# Context-Compaction

Bundled reference tool. Explicit compaction trigger. The tool does not itself summarize — it asks core's compaction subsystem to run now. Sensitivity: `read`.

Reference only. Normative compaction behavior in [Compaction and Memory](../../context/Compaction-and-Memory).

---

## Shape

| Field | Meaning |
|---|---|
| Name | `Compact` |
| Sensitivity | `read` |
| Inputs | `targetTokens?` — desired output budget for the compacted history. |
| Output | `{ beforeTokens, afterTokens, summaryRef }`. |

---

## Flow

```mermaid
sequenceDiagram
    autonumber
    participant LLM
    participant Core
    participant Compact as compaction subsystem
    LLM->>Core: tool call Compact
    Core->>Compact: run now
    Compact-->>Core: summary integrated<br/>into history
    Core-->>LLM: "{ beforeTokens, afterTokens, summaryRef }"
```

The tool exists so an SM or a workflow can decide compaction should fire before the threshold would otherwise trigger it. See [Compaction and Memory](../../context/Compaction-and-Memory).

---

## When to use

- The SM anticipates a long tool-output-heavy stretch and wants predictable context space.
- The user explicitly asks the assistant to "compact now."
- A workflow wants compaction at a known turn boundary (e.g., every 10 turns) for deterministic context layout.

Note: repeated explicit compaction does not guarantee determinism, because LLM-generated summaries are non-deterministic in v1. See [Determinism and Ordering](../../runtime/Determinism-and-Ordering).

---

## Security

- The tool operates on session state; it does not reach the network directly. It does indirectly cause an LLM request via the session's compaction provider.
- Compaction summaries may inherit any redaction applied to history by post-tool hooks. Sensitive content in old turns is the session's responsibility, not the compaction tool's.

---

## Related pages

- [Tools (contract)](../../contracts/Tools)
- [Compaction and Memory](../../context/Compaction-and-Memory)
- [State Machines](../../contracts/State-Machines)
- [Determinism and Ordering](../../runtime/Determinism-and-Ordering)
