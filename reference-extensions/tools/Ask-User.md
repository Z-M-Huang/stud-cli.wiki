# Ask-User

Bundled reference tool. Asks the user a question via the [Interaction Protocol](../../core/Interaction-Protocol). Sensitivity: `read`.

Reference only. Contract in [Tools](../../contracts/Tools).

---

## Shape

| Field | Meaning |
|---|---|
| Name | `AskUser` |
| Sensitivity | `read` (no external I/O; routes a request through core). |
| Inputs | `prompt`, `options?`, `multiline?`. |
| Output | `{ answer }` or `{ cancelled: true }`. |

---

## Flow

```mermaid
sequenceDiagram
    autonumber
    participant LLM
    participant Core
    participant Interactor
    actor User
    LLM->>Core: tool call AskUser(prompt)
    Core->>Interactor: Ask request (Interaction Protocol)
    Interactor->>User: display prompt
    User-->>Interactor: answer
    Interactor-->>Core: response
    Core-->>LLM: "{ answer }"
```

This is the canonical pattern where a tool delegates to the Interaction Protocol rather than inventing its own UI.

---

## Behavior

- Blocks until the user answers. Commands running serially will wait. See [Event and Command Ordering](../../core/Event-and-Command-Ordering).
- If no interactor is attached, returns `{ cancelled: true }` per the Interaction Protocol cancel path. An attached SM's stage cannot answer an `Ask` on behalf of the user — `Ask` is a free-form text request to a human, not a gated tool call.
- Multiline mode hints the interactor to render a larger input field; not all interactors honor it.

---

## Headless

`Ask` is a free-form text request that only a human can answer. In a headless session without an interactor, `AskUser` returns `{ cancelled: true }` with a typed cause — even when an SM is attached. A stage that invokes `AskUser` in a headless context should anticipate cancellation in its `Assert` and decide whether to retry, skip, or fail.

See [Headless and Interactor](../../runtime/Headless-and-Interactor).

---

## Security

- The user may type a secret into the answer. That is path A (user input) in [LLM Context Isolation](../../security/LLM-Context-Isolation) — permitted.
- The answer text is returned to the LLM. Loggers may redact per session policy, but primary responsibility is the user's.
- Audit records the **request** and the **decision to answer**, not the answer content.

---

## Related pages

- [Tools (contract)](../../contracts/Tools)
- [Interaction Protocol](../../core/Interaction-Protocol)
- [Headless and Interactor](../../runtime/Headless-and-Interactor)
- [LLM Context Isolation](../../security/LLM-Context-Isolation)
