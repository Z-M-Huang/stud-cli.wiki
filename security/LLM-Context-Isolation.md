# LLM Context Isolation

> `contractVersion`: **1.1.0**

The core rule that keeps credentials, environment values, and `settings.json` internals out of the LLM request. This is the single most load-bearing security invariant for a coding-assistant CLI — the model has no business seeing your API keys.

---

## The invariant (Q-6 hard ban)

**Env values, `settings.json` content, provider credentials, and secrets must not enter the LLM request under any condition.** This is a hard ban enforced at Context Assembly — not a configurable default, not an opt-in, and not a capability flag.

**One sanctioned path for user-typed values:**

1. **The user types a value directly** into the input box or an approved prompt. The input is audited like any other user message.

There is **no** Context Provider capability path for env surfacing. The legacy capability flags described in earlier versions of this page and the [Context Providers contract](Context-Providers) have been removed by Q-6 resolution. Any extension that attempts to include env, settings, credential, or secret material in a context fragment receives a `Validation/ContextContainsForbiddenSource` error at assembly time.

There is **no bulk-read-env API** that would let an extension dump the environment into context. The [Env Provider](Env-Provider) is name-scoped per extension.

---

## The one sanctioned path

```mermaid
flowchart LR
    Env[env values<br/>settings.json<br/>credentials<br/>secrets]
    Ext[extensions]
    User[user input]
    LLM[LLM request]

    Env -.->|read by name only| Ext
    Ext -.->|NEVER — hard ban| LLM
    User -->|typed, visible, audited| LLM
```

- **Path A — user input.** The user types a value into the prompt deliberately. The input is audited like any other user message. This is the only sanctioned path. Extensions do not have a second path.

No other path is valid. A hook, tool, provider, UI, logger, session store, SM, command, or Context Provider that inlines env/settings/credential/secret values into the LLM request is non-conformant.

---

## Why the ban is unconditional

The coding-assistant CLI is a sensitive position: it holds the user's OS env, their `settings.json` (which may include `apiKeyRef`s pointing at provider credentials), and whatever the shell happened to have in scope. An assistant-shaped process sending that to an LLM is a leak.

Earlier designs explored a capability-declared Context Provider path with session-scoped user consent (`allowSurfacingEnv`). That path was removed (Q-6) because:

1. The consent UX is easily overlooked; users consent once and forget.
2. A capability flag on the extension contract is self-reported; it does not prevent an extension from including secret material without declaring the flag.
3. The audit surface for "what values actually reached the model" is weaker with a consent-gated path than with an unconditional ban.

The result: if structured project workflows need to reference an account name or environment, they must do so through user-typed input (Path A) or through a resource reference that does not resolve to secret bytes.

---

## Worked examples

Three concrete traces that illustrate where the ban applies and where it does not.

### Example 1 — A tool that reads env never passes the resolved value into a follow-up LLM request

A `db-query` tool declares `DB_PASSWORD` in its config schema. Its executor calls `host.env.get("DB_PASSWORD")`, opens a connection, runs the query, and returns the result rows.

What the LLM sees in the next turn's tool result: the **rows** (or a summary of them). What the LLM never sees: the resolved password, the connection string with the password substituted, or any string containing the resolved value. The tool's executor must not include the resolved env value in the tool's output payload, in error messages, or in any field the assembler can reach. A test that asserts non-leakage greps the assembled request body for the value and fails on a hit.

### Example 2 — A Context Provider that reads `settings.json` for its own config emits zero env-derived text

A `repo-tree` Context Provider reads its own config from `settings.json` (e.g., `excludePatterns`, `maxDepth`). Its `provide(host)` returns a `prompt-fragment` describing the directory tree.

What is allowed: the provider reads its own config to **decide what to do**. What is forbidden: the provider including env values, `settings.json` content, credentials, or secrets in the returned fragment's `content` field. Context Assembly enforces this — a fragment whose content matches an env-resolved value or a `settings.json` reachable string is rejected with `Validation/ContextContainsForbiddenSource`.

### Example 3 — A bash tool's stdout must never include env substitutions

A `bash` tool runs `echo "key is $API_KEY"`. The shell substitutes `$API_KEY` server-side. The tool's output payload is now a string containing the resolved key.

This is a non-conformant emission: the tool returned a payload containing a known env-resolved value. The defense-in-depth backstop is logger redaction (the logger sees a `SuspectedSecretInLogStream` diagnostic and redacts the value), but the **primary fix** is on the bash tool: it must not let user-typed argv shape into a substituted env read whose result is then surfaced as tool output. A bash tool that needs to be safe scrubs known env names from its output stream before returning to the loop.

The general rule: **a source-to-sink trace from `process.env` or `settings.json` to the assembled LLM request is a conformance-test failure.** No path is sanctioned. The only allowed env-in-prompt path is **explicit user input typed into the interactor**.

---

## What is blocked

| Would-be path | v1 posture |
|---|---|
| Context Provider fragment includes an env value | Rejected at assembly: `Validation/ContextContainsForbiddenSource`. |
| Hook inlines `process.env.API_KEY` into a transformed request | Non-conformant; hook contract does not grant this. |
| Tool returns `{secret: envValue}` in its output | Non-conformant; tools must not blend env reads into outputs. |
| Session manifest stores resolved secret values | Forbidden; the manifest stores **references**, never values. See [Session Manifest](Session-Manifest). |
| A "bulk read all env" Host API call | Does not exist. The [Env Provider](Env-Provider) is name-scoped per extension. |
| Logger writes the full environment to disk | Permitted only if the logger advertises un-redacted writes **and** is not the session's audit sink. |
| Capability-flagged env surfacing on a Context Provider contract | Field does not exist. The Q-6 resolution removed any such opt-in entirely. |
| `allowSurfacingEnv` session config | Config field does not exist. The consent path was removed with the capability enum. |

---

## How env material can (and cannot) reach the LLM

The hard ban is enforced by per-category Host-API scoping. Context Providers do not have `host.env.get()` at all; categories that do have it use the value for non-LLM-bound purposes.

| Extension category | Has `host.env.get()`? | Allowed use of the value | Forbidden |
|---|---|---|---|
| Provider | yes | HTTP `Authorization` / `x-api-key` headers to the LLM backend. | Including the value in any emitted `ProviderStreamEvent`, error string, or audit payload. |
| Tool | yes | Talking to a sub-system (DB, cloud API, subprocess env) on the LLM's behalf. | Returning raw env values as part of `result`, `stdout`, error messages, or any field the assembler can reach. |
| MCP | yes | Passing credentials to the MCP server out of band. | Same as Tool. |
| Logger | yes | Webhook secrets for the logger's own sink. | Writing env values into the audit / event sink. |
| Context Provider | **no** | — (no env access at all) | — (the failure mode is structurally impossible). |
| Hook | no on `COMPOSE_REQUEST` transform; yes for guards / observers that don't author content | Observe / guard. | Inject env values into the composed request body. |

**Exactly one sanctioned env-in-prompt path: the user types the value into the input box.** Tool approval (Q-8) is permission to *invoke* a tool, not permission for that tool to leak env into its output. Examples 1 and 3 above are the conformance traces — a tool whose output contains a known env value fails the conformance test.

---

## Defense in depth

Log redaction is **not** the primary control. It is a backstop for the case where an extension unexpectedly emits secret-shaped content:

- Loggers with `redactSecrets: true` apply default redaction (env names known to the env provider, obvious token shapes).
- The primary duty is on the emitter: extensions must not produce secret content.
- A logger detecting what looks like a secret emits a `SuspectedSecretInLogStream` diagnostic so the emitter can be found.

---

## What the session manifest stores

The [Session Manifest](Session-Manifest) **never** stores resolved secret values. It stores:

- The env **name** an extension declared (e.g., `ANTHROPIC_API_KEY`).
- A reference indicating the name resolved to a value (or did not) at session start.
- Never the bytes.

This is repeated across [Secrets Hygiene](Secrets-Hygiene) and [Session Manifest](Session-Manifest) because a reader arriving at either cold must not miss it.

---

## Interaction Protocol and secrets

The user may paste a secret into an [Interaction Protocol](Interaction-Protocol) answer (e.g., to answer an `Ask` request). That is Path A (user input). The answer:

- Does enter the LLM request if the SM / hook that received the answer uses it.
- Is **not** inlined into the audit trail by default; the audit record references the request and the user's decision, not the answer content.

A tool that needs a secret should use Path A (ask the user through the Interaction Protocol). There is no extension-side path for env surfacing.

## Subagent sessions

The hard ban applies unchanged inside a [subagent session](Subagent-Sessions). The child session has its own LLM transcript and its own [Context Assembly](Context-Assembly) pass, both subject to the same `Validation/ContextContainsForbiddenSource` enforcement. The orchestrator-supplied `prompt` argument (the only thing the parent's LLM controls about the child's transcript) is treated as **untrusted user-source material** crossing into the child — it is the orchestrator LLM's text, not trusted code, and is not allowed to reach for env / settings / credential / secret material on the child's behalf.

A subagent that needs a secret follows Path A: it raises an `Ask` through the [Interaction Protocol](Interaction-Protocol), the user types the value into the dialog, and the value enters the **child session's** transcript. The interactor MUST attribute the prompt to the subagent so the user understands which agent's model context will see the answer. See [Subagent Sessions § Interaction Protocol routing](Subagent-Sessions#interaction-protocol-routing).

---

## MCP resource content

MCP resource content flows via MCP trust (Q-10). It is not exempt from the hard ban: MCP resources that resolve to secret material must not be included in context fragments. The MCP trust model governs which remote resources may be fetched; it does not override the ban on secret material in the LLM request.

---

## Related pages

- [Env Provider](Env-Provider)
- [Secrets Hygiene](Secrets-Hygiene)
- [Session Manifest](Session-Manifest)
- [Context Providers (contract)](Context-Providers)
- [Context Providers (concept)](Context-Providers-Overview)
- [Prompt Registry](Prompt-Registry)
- [Audit Trail](Audit-Trail)
- [Trust Model](Trust-Model)

---

## Changelog

### 1.0.0 — initial

- Invariant: env / `settings.json` / credentials / secrets cannot enter the LLM request. Hard ban with **exactly one sanctioned path: the user types the value directly into the interactor**.
- No capability flag, no Context Provider escape, no consent-gated session opt-in.
- `Validation/ContextContainsForbiddenSource` is the assembly-time rejection for any fragment containing env / settings / credential / secret material.
- Worked examples: db-query tool that reads env never returns the resolved value; Context Provider that reads its own config emits zero env-derived text; bash tool that lets `$VAR` substitution leak into stdout is non-conformant.

### 1.1.0 — Subagent sessions

- New "Subagent sessions" subsection extends the hard ban into [child sessions](Subagent-Sessions). The child has its own LLM transcript and its own Context Assembly pass, both subject to the same `Validation/ContextContainsForbiddenSource` enforcement.
- The orchestrator-supplied `prompt` argument crossing into the child is treated as untrusted user-source material — it cannot reach for env / settings / credential / secret material on the child's behalf.
- Subagent `Ask` requests follow the same Path-A rule: the user's typed answer is the only sanctioned channel for credential-shaped material into the child's transcript. Interactor MUST attribute the prompt to the subagent so the user knows which model context will see the answer.
- No removal or relaxation of the existing ban; additive enforcement at the child-session boundary.
