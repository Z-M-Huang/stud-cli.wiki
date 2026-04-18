# Determinism and Ordering

What is deterministic in a stud-cli session, what is not, and what workflows that want determinism need to design around. Determinism is a **workflow property**, not a core guarantee — core is deterministic where it can be and explicit where it cannot.

---

## Determinism axes

```mermaid
flowchart LR
    Deterministic[deterministic surfaces]
    NonDeterministic[non-deterministic surfaces]
    Deterministic --> Stage[stage order]
    Deterministic --> Hook[hook order within stage×position]
    Deterministic --> Cmd[command dispatch]
    Deterministic --> SM[SM transitions]
    Deterministic --> Audit[audit structure]
    NonDeterministic --> Model[LLM sampling]
    NonDeterministic --> Retry[provider retries]
    NonDeterministic --> Compact[compaction summaries]
    NonDeterministic --> Time[wall clock]
    NonDeterministic --> Approval[user approvals]
    NonDeterministic --> MCP[MCP capability drift]
    NonDeterministic --> Remote[remote tool outputs]
```

---

## Deterministic surfaces

Given identical session state and inputs, these produce the same result:

| Surface | Determinism basis |
|---|---|
| **Stage order** | Fixed by core; see [Message Loop](../core/Message-Loop). |
| **Hook order** within a stage × position | Fixed by ordering manifest (or concat); see [Configuration Scopes](Configuration-Scopes). |
| **Command dispatch** | Serial per session; see [Command Model](../core/Command-Model). |
| **SM transitions** | Deterministic given SM inputs; SM implementations are expected to be deterministic in their `Assert` and `Next()` logic. |
| **Audit structure** | Shape is stable per contract version. |
| **Context assembly (core layer)** | Pure build from state + contributions. |
| **Event-bus ordering** | Total order per session; see [Event and Command Ordering](../core/Event-and-Command-Ordering). |

---

## Non-deterministic surfaces (enumerated)

Repeated runs may differ here:

| Surface | Why |
|---|---|
| **LLM sampling** | Temperature / nucleus sampling. Even at temp=0, tokenization and server-side nondeterminism can vary. |
| **Provider retries** | Timing-dependent; retry counts may differ across runs. |
| **Compaction summaries** | LLM-generated. Different runs → different summaries. See [Compaction and Memory](../context/Compaction-and-Memory). |
| **Wall clock** | `emittedAt` fields, `grantedAt` timestamps. |
| **User approvals** | Human-in-the-loop. |
| **MCP capability drift** | Remote MCP servers can re-handshake with different advertised tools / prompts / resources between sessions. |
| **Remote tool outputs** | Any tool reading live network state. |
| **Compaction threshold firing** | Depends on token counts, which depend on model tokenization (may change between provider versions). |
| **Cross-subscriber event delivery** | Subscriber A may have processed event 5 while subscriber B is on event 10. |

---

## What the SM guarantees

The SM is expected to be deterministic given its inputs. It does **not** promise determinism for the LLM or for tools — it promises that its transitions react consistently to what it observes. This is a **workflow contract** the SM author writes into their implementation.

A user's deterministic-workflow goal is achieved by:

- Writing an SM whose decisions depend only on deterministic signals (stage identity, tool names, error codes) and not on LLM text analysis.
- Using deterministic tools where possible.
- Avoiding compaction by sizing context tight.
- Avoiding remote MCP servers for load-bearing decisions.

See the motivating use case in [Vision](../overview/Vision) and the case study [Ralph](../case-studies/Ralph).

---

## Cross-session ordering

No guarantee. Two sessions in the same core have independent event buses and command dispatchers.

Cross-session coordination (e.g., "run this after that session finishes") is the caller's problem, typically solved by not overlapping sessions.

---

## Resume and determinism

Resume does **not** replay past events. The event bus starts fresh. The session continues from the persisted state; the audit trail is appended to.

Any tool call that was in flight at a crash is **not** automatically re-issued unless the SM drives it. Snapshot/turn-boundary mechanics are specified in [Persistence and Recovery](../core/Persistence-and-Recovery).

---

## Time

Wall-clock timestamps are observational, not load-bearing. No core decision depends on absolute time. An SM that depends on time (e.g., a timeout) should use a core-provided monotonic timer through the Host API, not wall clock.

Correlation IDs and event IDs are UUIDs — random, non-reproducible across runs. Workflows that want reproducible traces record the IDs they care about.

---

## Determinism and hooks

Hooks run in order within stage × position. Two hook implementations that depend on the same state may produce different outputs across runs if either is non-deterministic internally (e.g., timing-based, random).

A deterministic session requires every hook in the chain to be deterministic in its effects on the stage's object. `transform` hooks mutating in place are the highest-risk; `observer` hooks are safer because they don't mutate.

See [Hooks (contract)](../contracts/Hooks).

---

## Determinism under reload

Reload changes the live extension set. A workflow that crosses a reload boundary has a different extension set before and after. The session manifest records both revisions; a reviewer can see what changed. But determinism across a reload is, by definition, not a property of "the session" — it is a property of "this revision of the session." See [Extension Reloading](Extension-Reloading), [Session Manifest](../core/Session-Manifest).

---

## The honest answer

stud-cli is designed to make the deterministic parts **visibly deterministic** and the non-deterministic parts **loudly non-deterministic**. An SM-driven workflow that avoids compaction, avoids remote MCP, and avoids LLM text-parsing for decisions can be quite deterministic. A chat session reading live web pages and summarizing with compaction is not.

The wiki does not promise session-level determinism. It promises that the **kernel layer** — stage order, command dispatch, event ordering, audit shape — is deterministic, and that extensions building on it can achieve determinism by choosing their dependencies carefully.

---

## Related pages

- [Message Loop](../core/Message-Loop)
- [Event and Command Ordering](../core/Event-and-Command-Ordering)
- [Command Model](../core/Command-Model)
- [State Machines](../contracts/State-Machines)
- [Compaction and Memory](../context/Compaction-and-Memory)
- [Extension Reloading](Extension-Reloading)
- [Persistence and Recovery](../core/Persistence-and-Recovery)
- [Ralph (case study)](../case-studies/Ralph)
