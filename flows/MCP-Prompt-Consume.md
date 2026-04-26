# MCP Prompt Consume

A Command that looks up an MCP-contributed prompt and renders it for the LLM. The prompt surface is one of three MCP routes into core (the others being tools and resources); this flow shows how prompt content reaches a turn without ever becoming a tool call.

---

## Setup

- Session has an MCP server `s1` that advertises a prompt `"review-checklist"`.
- The prompt registered as `mcp:s1:review-checklist` in the [Prompt Registry](../core/Prompt-Registry).
- A Command named `/review` is configured to render that prompt into the next LLM request.

See [MCP § Prompt usage](../integrations/MCP#prompt-usage).

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant UI as TUI
    participant Cmd as /review command
    participant Reg as Prompt Registry
    participant MCP as MCP client
    participant Srv as s1 server
    participant Assem as Context Assembly
    participant LLM as provider

    User->>UI: /review src/foo.ts
    UI->>Cmd: dispatch
    Cmd->>Reg: "lookup mcp:s1:review-checklist"
    Reg->>MCP: fetch prompt content
    MCP->>Srv: prompts/get
    Srv-->>MCP: rendered prompt text
    MCP-->>Reg: content bytes
    Reg-->>Cmd: prompt content
    Cmd->>Assem: contribute as<br/>prompt-fragment<br/>(via a Context Provider)
    Assem->>Assem: apply budget, priority
    Assem-->>LLM: assembled request<br/>(prompt fragment included)
    LLM-->>UI: response
```

---

## Who contributes the prompt content

A Command **cannot** mutate the LLM request directly — it is outside the turn pipeline. To land a prompt in the next turn's request, the Command uses one of two patterns:

| Pattern | When |
|---|---|
| Command invokes a Context Provider that reads the prompt on next `COMPOSE_REQUEST`. | Typical for prompts that should apply to **one** subsequent turn. |
| Command injects the prompt as user input for the next turn. | When the prompt should be visible to the user as what they "said". |

Either way, the content ends up in message history or the system-prompt layer per the [Context Assembly](../context/Context-Assembly) rules. The Command itself is a [control-plane action](../core/Command-Model), not a content source.

---

## Capability flags

MCP prompts may declare metadata about what their content references:

| Hint | Meaning for stud-cli |
|---|---|
| References env values | The prompt content references env names. The hard ban applies — env values cannot enter the LLM via any prompt path (see [LLM Context Isolation](../security/LLM-Context-Isolation)). The CP that consumes the prompt is responsible for ensuring no env material lands in a fragment; if it does, assembly rejects the fragment with `Validation/ContextContainsForbiddenSource`. |
| References resource content | The prompt may reference a resource by id; the CP resolves the binding through the [Resource Registry](../core/Resource-Registry). |

A prompt that arrives without declared hints is treated as **opaque content** — text that enters the LLM. Prompt-injection attacks are a known risk for any content sourced from an external server; see [MCP § Untrusted content](../integrations/MCP#untrusted-content).

---

## Arguments

Commands that render MCP prompts often accept arguments. The Command:

1. Gathers arguments from the user (positional, flags).
2. Sends arguments to the prompt-get request on the MCP server.
3. Server renders the prompt with substitutions.
4. The rendered text is what reaches core.

The server is responsible for argument handling; core does not interpose. A malformed argument results in a `PromptRenderFailed` event from the MCP client.

---

## Reload / re-handshake

A server whose advertised prompts change (added, removed, renamed) triggers [MCP § Reload and re-handshake](../integrations/MCP#reload-and-re-handshake). A Command that referenced a removed prompt surfaces `PromptMissing` at invocation time; the user sees a diagnostic rather than a silent no-op.

---

## Audit

| Event | When |
|---|---|
| `PromptFetched` | MCP prompt retrieved. Records `promptId`, `byteCount`. |
| `ContextContributionMade` | CP contributed the prompt to assembly. |
| `PromptRenderFailed` | Server returned an error or the arguments were invalid. |
| `PromptMissing` | Prompt id does not exist at lookup time. |

The prompt's **content** is not duplicated into the audit record — the audit signals "this prompt was used"; the content is in the turn's message history.

---

## What this flow is not

- **Not a tool call.** No tool body runs. No mode gate. No `allowedTools` check.
- **Not a resource binding.** A prompt is rendered text; a resource is addressable content. See [MCP-Resource-Bind](MCP-Resource-Bind).
- **Not a new turn.** The prompt lands in **the next** turn's assembly; it does not cause a turn to start. The user still has to type something or the SM has to advance.

---

## Related pages

- [MCP](../integrations/MCP)
- [Prompt Registry](../core/Prompt-Registry)
- [Context Providers](../contracts/Context-Providers)
- [Context Assembly](../context/Context-Assembly)
- [Command Model](../core/Command-Model)
- [MCP Remote Tool Call](MCP-Remote-Tool-Call)
- [MCP-Resource-Bind](MCP-Resource-Bind)
- [Audit Trail](../operations/Audit-Trail)
