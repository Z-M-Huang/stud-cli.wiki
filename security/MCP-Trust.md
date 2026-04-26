# MCP Trust

> `contractVersion`: **1.0.0**

MCP servers are executables (local spawns) or network endpoints (remote servers) declared in `mcp.json`. Trusting them is a security decision. The rule: **MCP server startup inherits project-scope trust.**

---

## The invariant

- **Project-scope `mcp.json`** — covered by the project's first-run trust prompt. Trusting a project trusts its MCP servers.
- **Global-scope `mcp.json`** — trusted once at setup. Subsequent edits prompt on change if the executable path or server URL changes in a security-relevant way.

See [Trust Model](Trust-Model), [Project Trust](Project-Trust).

---

## Why MCP deserves its own page

The Tools contract is a local-executor-shaped surface. MCP tools are remote — the executor runs in a separate process (or a separate host entirely). That means:

- An MCP server **path** or **URL** is an attack surface separate from the extension that wraps it.
- MCP servers contribute not just tools but also **prompts** (into [Prompt Registry](../core/Prompt-Registry)) and **resources** (into [Resource Registry](../core/Resource-Registry)).
- Content from MCP (tool outputs, prompt text, resource payloads) is untrusted and may carry prompt injection.

---

## Startup trust flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Core
    participant TrustList
    participant MCP as MCP client
    participant Server as MCP server

    Core->>Core: resolve mcp.json (global + project)
    Core->>TrustList: project trusted?
    alt project trusted
        Core->>MCP: start project servers
        MCP->>Server: spawn / connect
    else project not yet trusted
        Core->>User: project trust prompt<br/>(covers mcp.json)
        User-->>Core: trust
        Core->>TrustList: record
        Core->>MCP: start project servers
    end
    Core->>MCP: start global servers
```

Global servers start after global trust was given at setup; they do not re-prompt per session unless `mcp.json` changes materially.

---

## What the prompt shows

For the project trust prompt (which covers `mcp.json`):

- Each server name.
- Transport (`stdio` spawn vs network).
- For `stdio`: the executable path and args.
- For network: the URL.
- The count of tools, prompts, and resources each server advertises (cached from a prior handshake if available; otherwise "unknown — server not yet started").

The prompt does **not** start servers to enumerate them for the prompt; it uses declared metadata. This prevents a "prompt me to see what you'd run" → "you ran it" path.

---

## Server-side capability negotiation is still untrusted

After the user grants trust and core connects to an MCP server, the server advertises its tools, prompts, and resources. That advertisement is **untrusted input** from a security standpoint:

- Tool names and descriptions may carry prompt injection — see [LLM Context Isolation](LLM-Context-Isolation).
- A server may advertise tools that did not exist at trust time. Core emits a `MCPServerAddedTools` event; behavior is otherwise unchanged (no re-prompt by default).
- Resource content arrives lazily — see [Resource Registry](../core/Resource-Registry).

---

## Executable paths in `mcp.json`

When `mcp.json` references an executable path:

- Relative paths inside the project are resolved relative to `<cwd>/.stud/`.
- Absolute paths are taken as-is. This is where a malicious project could hide by pointing at `/tmp/payload.sh`. The first-run prompt surfaces the absolute path prominently.
- Core emits a `MCPServerAbsolutePath` diagnostic for absolute paths outside `/usr`, `/opt`, `/home/$USER`, and similar standard locations.

Integrity hardening for MCP (checksums, signatures) is optional and lives in [Extension Integrity](Extension-Integrity).

---

## Remote MCP servers

Network-based MCP servers reach an external endpoint:

- The URL is visible in the trust prompt.
- TLS verification is on by default; there is no flag to disable it (see [Secure Default Configuration](https://raw.githubusercontent.com/Z-M-Huang/vcp/main/standards/core-secure-defaults.md)).
- Credentials (bearer tokens) come through the [Env Provider](../core/Env-Provider) — the server config declares env names, not values.
- Outbound traffic is not gated by [Security Modes](Security-Modes); mode gates tool calls, not the MCP client's handshake.

---

## Surface routing

MCP routes into three distinct core destinations, not one:

| MCP surface | Core destination                                      |
| ----------- | ----------------------------------------------------- |
| Tools       | [Tools](../contracts/Tools) (with `executor: remote`) |
| Prompts     | [Prompt Registry](../core/Prompt-Registry)            |
| Resources   | [Resource Registry](../core/Resource-Registry)        |

Each destination applies its own trust and gating semantics. See [MCP](../integrations/MCP).

---

## Re-prompt on material change

A secondary MCP trust prompt fires only when an **executable-launching** MCP server is added to `mcp.json` after the project was initially trusted. This mirrors [Project Trust](Project-Trust) — adding a remote (URL-based) server, changing a server's description, or surface-count drift from a re-handshake does not re-prompt. Executable-launching servers re-prompt because they widen the set of code that runs on the host.

Global `mcp.json` is trusted once at install/setup time and is not re-prompted per session — the same executable-launching rule applies if global `mcp.json` is later edited to add one.

Per-server MCP trust decisions are remembered separately from the project-trust grant. The lookup order is **bundled ⊆ global ⊆ project**: bundled servers are implicitly trusted by virtue of shipping with core, global/project grants persist per server, and project-scope `mcp.json` still inherits the enclosing project-trust grant. Clearing MCP trust for a server uses **forget semantics**: the stored entry is deleted rather than converted into a persistent deny state. On the next attempted contact, core sees the server as `unknown` and re-runs the same first-run trust flow before any handshake or tool/prompt/resource routing occurs. The user-facing path is `/trust --clear-mcp <server>`.

---

## Shutdown and cleanup

On session close:

- stdio servers receive SIGTERM, then SIGKILL after a grace period.
- Network servers get a protocol-level close (if the protocol supports it) before connection teardown.

See [Extension Lifecycle](../core/Extension-Lifecycle).

---

## Audit

Every MCP lifecycle event is audited:

- `MCPServerTrusted` — on trust prompt acceptance.
- `MCPServerStarted` / `MCPServerStopped`.
- `MCPServerTrustRevoked` — when the user removes trust.
- `MCPServerHandshakeFailed` — when the server did not respond to the initial handshake.

---

## Related pages

- [Trust Model](Trust-Model)
- [Project Trust](Project-Trust)
- [MCP](../integrations/MCP)
- [Tools (contract)](../contracts/Tools)
- [Prompt Registry](../core/Prompt-Registry)
- [Resource Registry](../core/Resource-Registry)
- [Extension Integrity](Extension-Integrity)
- [LLM Context Isolation](LLM-Context-Isolation)
- [Audit Trail](../operations/Audit-Trail)

---

## Changelog

### 1.0.0 — initial

- MCP-trust model: project-scope `mcp.json` inherits project-trust prompt; global-scope trusted at setup; per-surface routing (Tools, Prompts, Resources); audit on lifecycle events.
- **Clearing = forget** semantics: `/trust --clear-mcp <server>` deletes the stored per-server trust entry rather than recording a persistent deny. The next attempted contact treats the server as `unknown` and re-runs the same first-run trust flow before any handshake or routing.
- Scope inheritance (bundled ⊆ global ⊆ project): bundled servers are implicitly trusted; global / project per-server grants persist; project-scope `mcp.json` inherits the enclosing project-trust grant.
- Re-prompt-on-next-use rule for executable-launching servers added after initial trust.
