# LLM Context Isolation

The core rule that keeps credentials, environment values, and `settings.json` internals out of the LLM request by default. This is the single most load-bearing security invariant for a coding-assistant CLI — the model has no business seeing your API keys.

---

## The invariant

**Env values, credentials, and `settings.json` internals do not enter the LLM request by default. Two sanctioned paths in:**

1. **The user types them directly** into the input box or an approved prompt.
2. **A Context Provider that has declared the `surfacesEnvValues` or `surfacesSettingsValues` capability** routes them through an explicit, user-visible mechanism with user confirmation.

There is **no bulk-read-env API** that would let an extension dump the environment into context. The [Env Provider](../core/Env-Provider) is name-scoped per extension.

---

## The two sanctioned paths

```mermaid
flowchart LR
    Env[env values<br/>settings.json]
    Ext[extensions]
    User[user input]
    LLM[LLM request]

    Env -.->|read by name| Ext
    Ext -.->|never, by default| LLM
    User -->|typed, visible| LLM
    Ext -->|only via capability-declaring<br/>Context Provider with confirmation| LLM
```

- **Path A — user input.** The user types a secret into the prompt. They have done so deliberately. The input is audited like any other user message.
- **Path B — Context Provider with capability.** A Context Provider declares `surfacesEnvValues: true` or `surfacesSettingsValues: true` in its contract. Its contributions that include env/settings values are subject to session-scoped user consent (`allowSurfacingEnv`) and emit `PromptRendered` / context-surfacing audit events.

No other path is valid. A hook, tool, provider, UI, logger, session store, SM, or command that tries to inline env/settings values into the LLM request is non-conformant.

---

## Why the defaults are strict

The coding-assistant CLI is a sensitive position: it holds the user's OS env, their `settings.json` (which may include `api_key`s for providers), and whatever the shell happened to have in scope. An assistant-shaped process casually sending that to an LLM is a leak. The defaults must err on the side of not leaking.

The decision to carve out **two** sanctioned paths rather than one is pragmatic:

- **User input** — because users will often paste a specific token deliberately, and blocking that would break the product.
- **Capability-declared Context Provider** — because structured project workflows (e.g., a CI-integration provider that wants to mention the account it is targeting) sometimes legitimately need to surface a value. The capability flag makes this auditable.

---

## What is blocked

| Would-be path | v1 posture |
|---|---|
| Hook inlines `process.env.API_KEY` into a transformed request | Non-conformant; hook contract does not grant this. |
| Tool returns `{secret: envValue}` in its output | Non-conformant; tools must not blend env reads into outputs unless the tool explicitly advertises that behavior and the user has consented. |
| Session manifest stores resolved secret values | Forbidden; the manifest stores **references**, never values. See [Session Manifest](../core/Session-Manifest). |
| A "bulk read all env" Host API call | Does not exist. The [Env Provider](../core/Env-Provider) is name-scoped per extension. |
| Logger writes the full environment to disk | Permitted only if the logger advertises un-redacted writes **and** is not the session's audit sink. Redaction is defense in depth — see below. |

---

## Defense in depth

Log redaction is **not** the primary control. It is a backstop for the case where an extension unexpectedly emits secret-shaped content:

- Loggers with `redactSecrets: true` apply default redaction (env names known to the env provider, obvious token shapes).
- The primary duty is on the emitter: tools, hooks, and Context Providers must not produce secret content unless they advertise it.
- A logger detecting what looks like a secret emits a `SuspectedSecretInLogStream` diagnostic so the emitter can be found.

---

## The `allowSurfacingEnv` consent

A Context Provider that declares `surfacesEnvValues: true` does not automatically get to surface values. Per session:

1. Core asks the user once: "This provider may include env values in your LLM request. Allow for this session?"
2. If declined, the provider's contributions that include env values are dropped (the provider's contract must return a safe fallback).
3. If accepted, subsequent surfacings emit `PromptRendered` audit records with argument **references** — the rendered content is never inlined into audit records.

This mirrors the pattern for `allowSurfacingSettings` and keeps the consent session-scoped so the user's answer does not bleed across days.

---

## What the session manifest stores

The [Session Manifest](../core/Session-Manifest) **never** stores resolved secret values. It stores:

- The env **name** an extension declared (e.g., `ANTHROPIC_API_KEY`).
- A reference indicating the name resolved to a value (or did not) at session start.
- Never the bytes.

This is repeated across [Secrets Hygiene](Secrets-Hygiene) and [Session Manifest](../core/Session-Manifest) because a reader arriving at either cold must not miss it.

---

## Interaction Protocol and secrets

The user may paste a secret into an [Interaction Protocol](../core/Interaction-Protocol) answer (e.g., to answer an `Ask` request). That is Path A (user input). The answer:

- Does enter the LLM request if the SM / hook that received the answer uses it.
- Is **not** inlined into the audit trail by default; the audit record references the request and the user's decision, not the answer content.

A tool that needs a secret should prefer Path A (ask the user through the Interaction Protocol) over declaring a capability to surface env. User input is the least ambiguous consent signal.

---

## Related pages

- [Env Provider](../core/Env-Provider)
- [Secrets Hygiene](Secrets-Hygiene)
- [Session Manifest](../core/Session-Manifest)
- [Context Providers (contract)](../contracts/Context-Providers)
- [Context Providers (concept)](../context/Context-Providers)
- [Prompt Registry](../core/Prompt-Registry)
- [Audit Trail](../operations/Audit-Trail)
- [Trust Model](Trust-Model)
