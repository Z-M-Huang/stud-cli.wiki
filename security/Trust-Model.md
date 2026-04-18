# Trust Model

The framework for deciding who is trusted to load code, read environment values, call tools, reach the network, and surface content to the LLM. The trust model is the spine that the rest of `security/` hangs off.

---

## The three tiers

```mermaid
flowchart TD
    B[bundled extensions] --> Tier1[tier 1<br/>package-trusted]
    G[global extensions<br/>~/.stud/] --> Tier2[tier 2<br/>install-trusted]
    P[project extensions<br/>cwd/.stud/] --> Tier3[tier 3<br/>prompt-trusted]
    Tier1 --> Runtime[in-process runtime]
    Tier2 --> Runtime
    Tier3 --> Gate{first-run<br/>trust?}
    Gate -->|yes| Runtime
    Gate -->|no| Rejected[not loaded]
```

| Tier | Source | Trust basis |
|---|---|---|
| Bundled | Ships inside the package | The user trusted the package at install. |
| Global | `~/.stud/` | The user placed it there; install-time acceptance is implicit. |
| Project | `<cwd>/.stud/` | The user must grant first-run trust. |

Higher tiers are never loaded without the consent of a lower tier's trust boundary. Project trust is the only runtime-prompted tier.

---

## What "trust" grants in v1

Trust in v1 is **binary and absolute**: a trusted extension runs in-process with full host API access. See [Extension Isolation](Extension-Isolation).

- Read any non-secret file the user can read.
- Call any tool registered with core.
- Reach the network (subject to [Security Modes](Security-Modes) for tool calls only; other network I/O is not gated).
- Request env values through the [Env Provider](../core/Env-Provider) (scoped by name).
- Register as any category (Providers, Tools, Hooks, UI, Loggers, SM, Commands, Session Store, Context Providers).

What trust **never** grants:

- Direct read of secrets the extension did not declare (the env provider enforces per-extension name scoping).
- Writing into other extensions' state slots.
- Replacing core surfaces (event bus, command bus, context assembly, etc.).
- Bypassing the session's SM authority or [Project Trust](Project-Trust) gate.

---

## Project scope is a trust boundary

Entering a new working directory may load code. That is a security event. Core treats project scope as the trust boundary:

- First discovery of a new `<cwd>/.stud/` prompts the user. See [Project Trust](Project-Trust).
- Trust decisions persist in a user-global trust list keyed by path.
- `mcp.json` inside a trusted project is covered by the project's trust (MCP servers declared there run without re-prompt). See [MCP Trust](MCP-Trust).
- A project's ordering-manifest rewrites are effectively control-plane actions; trusting a project implicitly trusts its ordering. See [Configuration Scopes](../runtime/Configuration-Scopes).

---

## Third-party extensions

Third-party extensions — not authored by the user or the core team — enter via global or project scope:

- **Global.** Installed deliberately by the user (copied into `~/.stud/`). No prompt; the install act is the consent.
- **Project.** Shipped inside a cloned repository. Requires the first-run prompt.

Third-party does **not** mean "lower privilege." Once trusted, a third-party extension has the same runtime access as a bundled one. Scrutiny happens at install and first-run, not at runtime.

---

## The "v1 is unsandboxed" invariant

v1 does **not** sandbox extensions. An accepted extension runs in the host process with full runtime capabilities. This is a deliberate v1 choice made to keep the kernel small and is called out in three places:

- [Extension Isolation](Extension-Isolation) — the canonical page.
- [Sandboxing](Sandboxing) — what core enforces (nothing at the process level in v1) and operational guidance for `yolo`.
- [Project Trust](Project-Trust) — the primary consent surface in place of a sandbox.

The practical implication: users must not trust a project or install a global extension they have not reviewed. The trust prompt is not a safety net — it is the decision point.

---

## Surfaces that layer on top

Trust is necessary but not sufficient; the following pages layer further controls:

| Page | Adds |
|---|---|
| [LLM Context Isolation](LLM-Context-Isolation) | Env / `settings.json` values never enter the LLM request by default, even for trusted extensions. |
| [Secrets Hygiene](Secrets-Hygiene) | Per-extension scoping of env reads, redaction defense in depth, session manifest ban on resolved secrets. |
| [Security Modes](Security-Modes) | `ask` / `yolo` / `allowlist` gate tool calls regardless of the extension's trust tier. |
| [Tool Approvals](Tool-Approvals) | SM, mode gate, and interactor sequence for approval-required tool calls. |
| [MCP Trust](MCP-Trust) | Server startup inherits project trust; global mcp.json is trusted once at setup. |
| [Extension Integrity](Extension-Integrity) | Optional signing, checksums, pinning — the user's opt-in hardening. |

---

## What trust does not replace

| Surface | Not replaced by trust |
|---|---|
| [Security Modes](Security-Modes) | A trusted tool still prompts in `ask` mode. |
| [State Machines](../contracts/State-Machines) | SM authority applies to trusted tools just as to untrusted ones. |
| [Capability Negotiation](../contracts/Capability-Negotiation) | A trusted Provider still must advertise the capabilities the session depends on. |
| [Validation Pipeline](../contracts/Validation-Pipeline) | Shape, version, schema checks run for every extension regardless of tier. |

---

## Revoking trust

The trust list can be edited. Removing a path causes the next entry into that directory to prompt again. There is no live "revoke at runtime" — an already-loaded project remains loaded for the session. Changing trust for a live session requires a new session.

---

## Related pages

- [Project Trust](Project-Trust)
- [Extension Isolation](Extension-Isolation)
- [Extension Integrity](Extension-Integrity)
- [LLM Context Isolation](LLM-Context-Isolation)
- [Secrets Hygiene](Secrets-Hygiene)
- [Security Modes](Security-Modes)
- [Tool Approvals](Tool-Approvals)
- [MCP Trust](MCP-Trust)
- [Sandboxing](Sandboxing)
- [Configuration Scopes](../runtime/Configuration-Scopes)
