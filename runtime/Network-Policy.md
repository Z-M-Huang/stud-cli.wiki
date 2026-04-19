# Network Policy

The v1 posture on network reachability and local models. Short page on purpose — the policy is short.

---

## stud-cli is online-only

v1 of stud-cli is an **online-only** CLI. Core composes LLM requests by dispatching through a [Provider](../contracts/Providers) adapter, and every bundled provider makes an outbound HTTPS call to a model backend. There is no offline mode, no cached-answer fallback, no "local first" option.

**Why:** the product's reason for existing is to orchestrate a conversation with a capable LLM. A degraded mode that silently produces worse output — or no output — is not worth the complexity. A user who wants deterministic offline work uses a different tool.

---

## Local model servers

A "local model" in stud-cli is any server that exposes an OpenAI-compatible HTTP API on a loopback or LAN address. The bundled [OpenAI-Compatible](../providers/OpenAI-Compatible) adapter reaches it the same way it reaches a hosted provider — via HTTPS (or HTTP, for explicit localhost) at the configured `baseURL`.

| Server | How stud-cli reaches it |
|---|---|
| Ollama (`http://localhost:11434/v1`) | [OpenAI-Compatible](../providers/OpenAI-Compatible) provider with that `baseURL`. |
| LM Studio | Same. |
| vLLM | Same. |
| Any OpenAI-compatible deployment | Same. |

There is no dedicated "Ollama provider" or "local provider" — the adapter speaks a protocol, not a hosting model. See [Protocol Adapters](../providers/Protocol-Adapters).

### Plaintext exception

The default for all network I/O is TLS. Loopback (`http://localhost`, `http://127.0.0.1`, `http://[::1]`) is the only URL class stud-cli accepts over plaintext HTTP. Non-loopback plaintext is a shape error and the provider fails validation.

---

## Network-failure behavior

| Condition | stud-cli behavior |
|---|---|
| DNS failure | The session fails the request with `ProviderTransient / NetworkTimeout`; retry per [Error Model § Retry policy](../core/Error-Model#retry-policy). |
| Connection refused | Same. |
| TLS validation failure | Terminal; `ProviderTerminal / AuthFailure`-style error. No "skip TLS" knob. |
| Rate limit (429) | See [core default on `RateLimited`](../core/Error-Model#core-default-on-ratelimited). |
| Network partition mid-stream | The provider adapter aborts the stream; the [Message Loop](../core/Message-Loop) surfaces the class error and the SM or user decides next. |
| Offline at session start | Provider adapter `init` fails; session does not start (or, for auth-needed providers, falls through to the [First Run flow](../flows/First-Run)'s retry loop). |

No local buffering, no eventual-send. A dropped request is a dropped request.

---

## Tools that hit the network

Tool-declared network calls follow the Tool's own sensitivity tier (see [Tools](../contracts/Tools)). The session's [security mode](../security/Security-Modes) gates approval, not reachability. A tool whose runtime requires the network is responsible for surfacing its own network errors as typed results.

---

## MCP transports

MCP servers declared in [`mcp.json`](../integrations/MCP#mcpjson-shape) reach network-transport servers over TLS; `stdio` transport is local subprocess. The same online-only posture applies — a network MCP server that is unreachable at startup produces a `MCPServerHandshakeFailed` diagnostic. See [MCP](../integrations/MCP).

---

## What stud-cli does not do

- No request coalescing or offline queueing.
- No automatic fallback from a hosted provider to a local one on failure.
- No "airplane mode" that synthesizes responses from a cache.
- No DNS-over-HTTPS rebranding or network-stack substitution — stud-cli uses the OS resolver.

---

## Related pages

- [Providers (contract)](../contracts/Providers)
- [OpenAI-Compatible](../providers/OpenAI-Compatible)
- [Anthropic](../providers/Anthropic)
- [Protocol Adapters](../providers/Protocol-Adapters)
- [Error Model](../core/Error-Model)
- [MCP](../integrations/MCP)
- [Security Modes](../security/Security-Modes)
