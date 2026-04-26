# Prompt Registry

The core registry of **prompt surfaces** — named, typed prompts that extensions can reference and insert into the LLM request. Sources include bundled prompts, MCP-provided prompts, and prompts contributed by Context Providers.

The Prompt Registry is a core-only surface. Extensions contribute prompts **through their contracts**, not by writing the registry directly.

---

## Intent

A "prompt" in this registry is a named, parameterizable string (or structured message list) that belongs to a catalog. It gives a stable identity and shape to:

- Bundled prompts that commands use (e.g., `/review` invokes a `code-review` prompt).
- MCP-provided prompts from remote servers.
- Context-Provider-contributed prompt templates that Commands or other Context Providers compose.

Extensions resolve prompts by **registry ID**, not by copy-pasting text. That keeps prompts visible, auditable, and replaceable.

---

## Shape

```mermaid
classDiagram
    class PromptRegistry {
        prompts : Map~PromptId, PromptEntry~
    }
    class PromptEntry {
        id : PromptId
        source : bundled | mcp | contextProvider
        ownerExtId : ExtId
        name : string
        description : string
        argsSchema : JSONSchema
        render : Renderer
    }
    PromptRegistry --> PromptEntry : "indexes"
```

| Field | Meaning |
|---|---|
| `id` | Globally unique within the session. |
| `source` | Where the prompt came from. |
| `ownerExtId` | For `mcp` or `contextProvider` sources, the extension that brought it. |
| `argsSchema` | Inputs the renderer expects. |
| `render` | Turns args + context into a rendered message list. |

---

## Sources

```mermaid
flowchart LR
    B[bundled prompts] --> Reg[Prompt Registry]
    MCPClient[core MCP client] --> Reg
    CP[Context Providers] --> Reg
    Reg --> Cmd[Commands]
    Reg --> CP2[Context Providers assembling<br/>a larger request]
```

- **Bundled.** Ship with the package. Available to every session.
- **MCP.** The core MCP client registers every prompt exposed by a trusted MCP server. See [MCP](../integrations/MCP).
- **Context Providers.** A Context Provider may register prompts for other Commands / Providers to compose. Useful for project-defined templates.

---

## Who reads the registry

| Reader | Purpose |
|---|---|
| Commands | A `/review` command looks up `review` and renders it for the current input. |
| Context Providers | A Context Provider that composes a larger request may include a registered prompt by ID. |
| Core context assembly | When a Context Provider contributes a `prompt-fragment` by ID, context assembly resolves through the registry. |

An extension **outside** these readers cannot consume the registry directly — Tools, Hooks, UIs, and Loggers have no `host.prompt.lookup` call.

---

## Identity

Prompt IDs are **namespaced by source**:

| Source | ID scheme |
|---|---|
| Bundled | `bundled:<name>` |
| MCP | `mcp:<serverId>:<name>` |
| Context Provider | `cp:<extId>:<name>` |

A rename of a prompt is a breaking change for its source and follows [Deprecation Policy](../contracts/Deprecation-Policy). Scope layering at the config level can disable a bundled prompt but not rename it.

---

## No env-surfacing capability

The registry **does not** distinguish prompts that surface env or settings values — there is no such capability flag. Per [LLM Context Isolation](../security/LLM-Context-Isolation), env / `settings.json` / credentials / secrets cannot enter the LLM request via any prompt; the only sanctioned path is the user typing the value into the input. A prompt whose rendered output would contain forbidden material is rejected at assembly with `Validation/ContextContainsForbiddenSource`, the same way a Context Provider fragment would be.

---

## Host API

```
host.prompt.lookup(id) -> PromptEntry | null
host.prompt.render(id, args) -> RenderedMessages
```

- `lookup` is safe for any reader permitted to use the registry.
- `render` applies the renderer; core checks the rendered output against the same forbidden-source rule that gates Context Provider fragments.

See [Host API](Host-API).

---

## Audit

Every render is audited:

- `PromptRendered` audit record with `{ promptId, extId, argsReferences }`.
- The rendered **content** is never audit-inlined; only references / arguments are.

See [Audit Trail](../operations/Audit-Trail).

---

## Lifecycle and reload

A reload that removes a prompt (MCP server disappeared; Context Provider unloaded) produces a `PromptRegistryRevised` event and may make a previously-callable command fail — the command emits a `PromptMissing` typed error. See [Extension Reloading](../runtime/Extension-Reloading).

A reload that introduces a conflicting prompt ID is rejected at registry registration time (two sources claiming the same ID). Registration runs after the [Validation Pipeline](../contracts/Validation-Pipeline) accepts the extension and before it is announced as active. See [Extension Lifecycle](Extension-Lifecycle).

---

## Security notes

- **Prompts are data, not code.** Registered prompts render deterministically and cannot execute arbitrary work.
- **MCP-provided prompts are untrusted input.** Treat them the same as any MCP surface — gated by [Project Trust](../security/Project-Trust) for project-scope MCP servers and once-at-setup trust for global.
- **Context Provider prompts inherit the env hard ban.** A Context Provider does not have `host.env.get()` access, so it cannot register a prompt whose rendered output contains env material — the failure mode is structurally impossible.

---

## Related pages

- [Host API](Host-API)
- [Commands](../contracts/Commands)
- [Context Providers (contract)](../contracts/Context-Providers)
- [Context Providers (concept)](../context/Context-Providers)
- [MCP](../integrations/MCP)
- [Resource Registry](Resource-Registry)
- [LLM Context Isolation](../security/LLM-Context-Isolation)
- [Audit Trail](../operations/Audit-Trail)
