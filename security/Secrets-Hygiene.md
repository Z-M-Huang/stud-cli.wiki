# Secrets Hygiene

The operational rules for handling credentials and sensitive config values across the session. Builds on [Env Provider](../core/Env-Provider) and [LLM Context Isolation](LLM-Context-Isolation).

---

## The four rules

1. **Extensions read secrets by name, never by dump.** The [Env Provider](../core/Env-Provider) resolves a declared name to a value; there is no bulk-read API.
2. **The session manifest never stores resolved secret values.** It stores declared names and reference markers only. See [Session Manifest](../core/Session-Manifest).
3. **Secrets don't enter the LLM request.** Hard ban; exactly one sanctioned path: user-typed input. No capability flag, no Context Provider escape, no consent-gated opt-in. See [LLM Context Isolation](LLM-Context-Isolation).
4. **Log redaction is defense in depth, not the primary control.** Emitters are responsible for not producing secret content. Loggers redact as a backstop.

---

## Where secrets may live

```mermaid
flowchart LR
    OS[OS env vars] --> EnvP[Env Provider]
    Settings[settings.json env section] --> EnvP
    EnvP --> Ext[extension requests<br/>by declared name]
    Ext -.->|never by default| LLM[LLM request]
    Ext -.->|never| Manifest[Session Manifest]
    Ext --> Log[logger output]
    Log -->|redacted by default| Sink[log sink]
```

Secrets enter the process through:

- **OS environment variables.** Preferred.
- **`settings.json`'s `env` section.** Supported, but carries commit risk in project scope.

Everything else (a database, a keychain, a remote vault) is out of v1 scope. Extensions that need other sources ship their own Context Provider or Tool that reads from them, and must not store the resulting secret in the session manifest or inline it into LLM context.

---

## The project-scope `env` footgun

Putting a real secret into `<cwd>/.stud/settings.json` under `env` commits it to the repository. This is a documented footgun:

- `settings.json` is human-editable and often tracked by `git`.
- Project-scope overrides global-scope `env` by design (see [Configuration Scopes](../runtime/Configuration-Scopes)).
- The convenience of "this repo uses that key" is precisely the convenience that leaks the key.

**Guidance:**

- Prefer OS env vars for any value that is actually secret.
- If you must use project `env`, reference a non-secret indirection (e.g., a value that lets the project declare "this env name is what I expect" without committing the actual value).
- Project `env` is fine for non-secret overrides (e.g., a URL prefix, a feature flag).

Core emits a `ProjectEnvValueLooksSecret` diagnostic when a project `env` value matches common secret shapes (long base64-ish strings, bearer-token patterns). That is heuristic, not complete.

---

## Per-extension name scoping

An extension declares the env names it reads in its contract. The [Env Provider](../core/Env-Provider) rejects lookups for undeclared names.

Why this matters:

- A tool that reads `SLACK_WEBHOOK` cannot also read `ANTHROPIC_API_KEY` on a whim.
- The declared set is visible in the session manifest, so a reviewer can see what a loaded extension will read.
- The manifest stores the names, not the values.

---

## Secrets in the Interaction Protocol

When a user types a secret in response to an `Ask` or an `Auth.DeviceCode` flow, that input:

- Does reach the requesting code (that's the point).
- Is **not** audit-inlined — the audit record logs the request and the user's decision to answer, not the answer content.
- Should not be forwarded to the LLM unless it is explicitly for that purpose (e.g., a provider API key being pasted because the user asked the model to propose a new one).

See [Interaction Protocol](../core/Interaction-Protocol).

---

## Loggers and secrets

Loggers have a per-logger flag:

| Flag | Meaning |
|---|---|
| `redactSecrets: true` (default) | Apply default redaction heuristics (env names the env provider knows about, obvious token shapes). |
| `redactSecrets: false` | Pass content through unredacted. |

A logger with `redactSecrets: false` is dangerous and the user must have opted in deliberately (typically a debug logger writing to a session-scoped file). The manifest records this setting in the extension's origin entry so a reviewer sees it.

**Sinks are responsible for their own redaction.** The Env Provider returns raw resolved values to the code that requested them; it does not strip values before they enter record payloads. Each logger sink must apply its own redaction pipeline — core does not guarantee that observability event payloads are secret-free before reaching sinks. `redactSecrets: true` is the default, and conforming sinks must honour it.

Loggers do **not** make the system safe on their own. If a tool emits a secret in its output, the right fix is the tool, not the logger.

---

## Secrets in the event bus

Events may carry **references** to secrets, never content. Examples:

- `ProviderRequestStarted` includes `apiKeyRef: "env.ANTHROPIC_API_KEY"`, never the value.
- `CapabilityNegotiated` includes model IDs, not keys.
- `EnvResolved` is a metadata event — fires when an env name is resolved to a value, payload contains the name and a presence boolean.

A subscriber that receives a `payload.apiKeyValue` field should treat it as a bug and emit a diagnostic. Core does not produce such a field.

---

## Secrets in tool outputs

A tool **must not** blend secrets into its outputs. If a tool executes a command that echoes a secret (e.g., `env`), the tool is expected to redact before returning. Default redaction rules:

- Known env names from the env provider.
- Tokens matching common patterns (bearer tokens, base64 of certain lengths).
- The session's configured provider `api_key` value (looked up by reference).

A tool that cannot promise this (e.g., the shell tool running arbitrary commands) declares `mayOutputSensitive: true` in its contract, and core warns the user on install / trust.

---

## Secrets at rest

The [Session Store](../contracts/Session-Store) persists session state including the manifest. The manifest cannot contain resolved secrets; therefore session files at rest are free of secret values by construction.

If a logger writes to disk, that file is the user's problem — by opting into a disk logger with `redactSecrets: false`, the user has accepted the outcome.

---

## What "secret" means for redaction

Loggers and the [Env Provider](../core/Env-Provider) apply default redaction on:

- Any env name known to the env provider.
- Values matching common token shapes.
- Values passing a Shannon-entropy threshold combined with a length threshold.

Redaction is heuristic, which is why it is defense in depth. The real line is at the emitter, where the code knows semantically what it is producing.

---

## Related pages

- [Env Provider](../core/Env-Provider)
- [LLM Context Isolation](LLM-Context-Isolation)
- [Session Manifest](../core/Session-Manifest)
- [Loggers (contract)](../contracts/Loggers)
- [Tools (contract)](../contracts/Tools)
- [Configuration Scopes](../runtime/Configuration-Scopes)
- [Audit Trail](../operations/Audit-Trail)
