# Tools

Tool extensions are **callable units** the LLM can invoke: read a file, run a shell command, fetch a URL, edit a document, ask the user a clarifying question. Tools follow the `ai-sdk` `tool()` shape.

> `contractVersion`: **1.0.0**

---

## Intent

Tools are the work plane. The LLM decides to call a tool; core (under state-machine and security-mode precedence) authorizes and executes it; the result flows back to the LLM.

Tools are extensions because the useful set is open-ended and user-specific. Bundled tools cover common cases (Bash, Edit, Read, Write, Glob, Grep, Ask-User, Web-Fetch, Web-Search, Http-Request, Diff); third parties add their own. Remote tools arrive through MCP and route into the same contract.

---

## Contract shape

```mermaid
classDiagram
    class ToolContract {
        kind : "Tool"
        contractVersion : SemVer
        requiredCoreVersion : SemVerRange
        configSchema : JSONSchema
        loadedCardinality : unlimited
        activeCardinality : unlimited
        stateSlot : optional
        validationSeverity : optional-by-default
        discoveryRules : DiscoveryRules
        reloadBehavior : between-turns
        name : string
        inputSchema : JSONSchema
        outputSchema : JSONSchema
        executor : local | remote
        sensitivity : read | mutate | network | shell
    }
```

See [Contract Pattern](Contract-Pattern).

---

## Tool identity

Tools use **flat names** — no origin prefix, no scope qualifier. Allowlist entries match on the flat name. Projects may **shadow** a bundled or global tool by declaring a tool with the same name.

The [session manifest](../core/Session-Manifest) records each loaded tool's origin layer. `/tools` inspection is how a user or operator sees which implementation is bound to which name. Shadowing is an intentional tradeoff: simplicity for users, responsibility for the trust model.

**The primary guards** against malicious shadowing are:

1. First-run [Project Trust](../security/Project-Trust) prompt.
2. Hard-fail on validation errors in critical categories.
3. Audit trail of every tool invocation with its origin layer.

See [Tool Approvals](../security/Tool-Approvals) for how shadowing interacts with allowlists.

---

## Executor variants

A tool's `executor` is one of:

| Variant | Where it runs |
|---|---|
| `local` | In the host process. |
| `remote` | Proxied to an MCP server via the core MCP client. See [MCP](../integrations/MCP). |

Remote tools are declared by the MCP client at registration time; extension authors do not write `remote` tool contracts by hand. Both variants appear in the same tool registry and are callable through the same contract.

---

## Configuration schema

A tool contract's `configSchema` is **tool-specific**. Bundled tools document their options in [reference-extensions/tools/](../reference-extensions/tools/Catalog). Every tool config schema, however, must accept at minimum:

| Field | Meaning |
|---|---|
| `enabled` | Whether this tool is visible in the session. |
| `timeoutMs` | Default execution timeout. Tools may override per-call. |

---

## Input and output schemas

| Schema | Purpose |
|---|---|
| `inputSchema` | Validated before execution. Malformed input fails the call with a typed error. |
| `outputSchema` | Declared so the LLM can be told what to expect. Core does not validate tool output against the schema; tools declare it for the model's benefit. |

---

## Sensitivity

Every tool declares a `sensitivity` level:

| Level | Meaning | Default approval posture |
|---|---|---|
| `read` | Observes local state (file read, glob, grep). | Auto-allow in all modes. |
| `mutate` | Changes local state (file write, edit, diff application). | Prompt in `ask` and `allowlist-miss`. |
| `network` | Reaches the network (fetch, search, remote API). | Prompt unless in `yolo` or explicitly allowlisted. |
| `shell` | Executes arbitrary shell (Bash, subprocess). | Prompt unless in `yolo` or explicitly allowlisted. |

Sensitivity is advisory for prompting; it is not a sandbox. See [Extension Isolation](../security/Extension-Isolation) for the v1 isolation posture.

---

## Lifecycle

| Phase | Tool responsibilities |
|---|---|
| `init` | Validate config; prepare idempotent resources (subprocess pool, HTTP client). |
| `activate` | Register name and schemas with the tool registry. |
| `deactivate` | Drain in-flight invocations; refuse new calls. |
| `dispose` | Release resources. Idempotent. |

A tool that needs to prompt during `init` (e.g., an OAuth-guarded remote tool) drives the [Interaction Protocol](../core/Interaction-Protocol). Tools never prompt outside the Interaction Protocol.

---

## Cardinality

Loaded: **unlimited**. Any number of tools may load.

Active: **unlimited**. Every loaded tool is callable. The allowlist restricts only which **proceed without prompt**, not which exist.

---

## State slot

Optional. Typical uses:

- Retry counters for idempotent tools.
- Cached expensive-to-recompute data (e.g., repository indexing state).
- Ratchet values for tools that must refuse certain sequences.

Tools that are stateless across turns and resumes declare `stateSlot: none`. See [Extension State](Extension-State).

---

## Validation severity

**Optional by default.** A failing tool skips with a warning; the session continues without it.

Config may escalate a specific tool to critical (useful when a workflow depends on a specific editor or runner). An escalated tool's validation failure aborts the session.

---

## Discovery path

Tools live in a `tools/` folder under each [configuration scope](../runtime/Configuration-Scopes) layer:

| Layer | Location |
|---|---|
| Bundled | Ships with the package. |
| Global | `~/.stud/tools/…` |
| Project | `<cwd>/.stud/tools/…` |

Scope layering applies; later layers shadow earlier ones by name.

---

## Ordering

Tools are an **unordered** category. Tools do not have an order of invocation — the LLM chooses which tool to call. There is no ordering manifest for tools.

---

## Reload behavior

`reloadBehavior: between-turns`. A tool may be reloaded only when no turn is active. The in-flight guard in [Extension Reloading](../runtime/Extension-Reloading) holds reloads until the current turn completes or is cancelled.

---

## Interaction with core

A tool reads and writes only through the [Host API](../core/Host-API):

- Input validation and output emission.
- Cancellation tokens (`host.cancel.tool`) — a turn-level cancel aborts running tools.
- Audit events (`ToolInvocationStarted`, `ToolInvocationSucceeded`, `ToolInvocationFailed`).
- [Interaction Protocol](../core/Interaction-Protocol) for tools that must prompt (e.g., Ask-User).
- [Env Provider](../core/Env-Provider) for credentials declared in their config schema — no bulk read.

A tool never reads another tool's state slot, another extension's config, or env values it did not declare.

---

## Security notes

- A tool's **`sensitivity` declaration is load-bearing.** Misdeclaring a `shell` tool as `read` circumvents the default prompting posture. The [Project Trust](../security/Project-Trust) prompt gates review of project-scoped tools precisely because of this.
- **Tool input is untrusted.** The LLM produces arguments; a tool that dispatches to a subprocess or URL must validate its own input, not trust the model.
- **Tool output is untrusted context.** A tool that returns the contents of a network fetch may carry injected LLM instructions. See [LLM Context Isolation](../security/LLM-Context-Isolation).
- **Flat-name shadowing is a real risk.** See [Tool Approvals](../security/Tool-Approvals) for the approval interaction, [Project Trust](../security/Project-Trust) for first-entry guarding, and `/tools` for post-hoc inspection.

---

## Related pages

- [Tool Approvals](../security/Tool-Approvals)
- [Security Modes](../security/Security-Modes)
- [State Machines](State-Machines) — SM precedence on tool calls.
- [Project Trust](../security/Project-Trust)
- [MCP](../integrations/MCP)
- [Tool Call Cycle flow](../flows/Tool-Call-Cycle)
- [Parallel Tool Approvals flow](../flows/Parallel-Tool-Approvals)
- Bundled tools: see [Catalog](../reference-extensions/tools/Catalog).

---

## Changelog

### 1.0.0 — initial
- Tool contract as documented above. Local + remote executor variants. Flat-name identity with origin tracking in the session manifest.
