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
        capabilities : PromptCapabilities
    }
    class PromptCapabilities {
        surfacesEnvValues : bool
        surfacesSettingsValues : bool
    }
    PromptRegistry --> PromptEntry
    PromptEntry --> PromptCapabilities
```

| Field | Meaning |
|---|---|
| `id` | Globally unique within the session. |
| `source` | Where the prompt came from. |
| `ownerExtId` | For `mcp` or `contextProvider` sources, the extension that brought it. |
| `argsSchema` | Inputs the renderer expects. |
| `render` | Turns args + context into a rendered message list. |
| `capabilities` | Whether the prompt may surface env / settings values (see [LLM Context Isolation](../security/LLM-Context-Isolation)). |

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

## Capability flags

The registry distinguishes prompts that may surface env/settings values. A command rendering such a prompt still needs user confirmation for the surfacing — the rendered text may contain secrets.

- A prompt with `surfacesEnvValues: false` cannot be rendered with env-derived arguments.
- A prompt with `surfacesEnvValues: true` requires session-scoped opt-in (the same `allowSurfacingEnv` consent documented in [Context Providers](../contracts/Context-Providers) and [LLM Context Isolation](../security/LLM-Context-Isolation)).

---

## Host API

```
host.prompt.lookup(id) -> PromptEntry | null
host.prompt.render(id, args) -> RenderedMessages
```

- `lookup` is safe for any reader permitted to use the registry.
- `render` applies the renderer; core enforces capability flags before returning rendered text.

See [Host API](Host-API).

---

## Audit

Every render of a prompt that carries `surfacesEnvValues: true` is audited:

- `PromptRendered` audit record with `{ promptId, extId, argsReferences }`.
- The rendered **content** is never audit-inlined; only references/arguments are.

See [Audit Trail](../operations/Audit-Trail).

---

## Lifecycle and reload

A reload that removes a prompt (MCP server disappeared; Context Provider unloaded) produces a `PromptRegistryRevised` event and may make a previously-callable command fail — the command emits a `PromptMissing` typed error. See [Extension Reloading](../runtime/Extension-Reloading).

A reload that introduces a conflicting prompt ID is rejected at registry registration time (two sources claiming the same ID). Registration runs after the [Validation Pipeline](../contracts/Validation-Pipeline) accepts the extension and before it is announced as active. See [Extension Lifecycle](Extension-Lifecycle).

---

## Security notes

- **Prompts are data, not code.** Registered prompts render deterministically and cannot execute arbitrary work.
- **MCP-provided prompts are untrusted input.** Treat them the same as any MCP surface — gated by [Project Trust](../security/Project-Trust) for project-scope MCP servers and once-at-setup trust for global.
- **Context Provider prompts inherit the capability discipline.** A Context Provider without `surfacesEnvValues` cannot register a prompt that declares `surfacesEnvValues: true`.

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
