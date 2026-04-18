# Sandboxing

What core enforces at the process, file, and network level — and what it does not. In v1, core enforces **nothing at the process level**. Sandboxing is an operational concern handled outside the CLI, chiefly by running in a container when running in `yolo` mode or against untrusted input.

---

## The invariant

**v1 extensions run in-process with full runtime capabilities.** Core does not sandbox extensions at the OS level. See [Extension Isolation](Extension-Isolation).

What core does instead:

- [Project Trust](Project-Trust) — consent gate at load time.
- [Security Modes](Security-Modes) — work-plane gate at tool-call time.
- [Validation Pipeline](../contracts/Validation-Pipeline) — shape, version, schema checks at register time.

These are consent and gating surfaces, not process-level boundaries.

---

## What v1 does not enforce

| Boundary | v1 posture |
|---|---|
| Process isolation per extension | Not enforced. Every extension runs in the host process. |
| Filesystem jail | Not enforced. Extensions may read any file the user can. |
| Network egress allowlist | Not enforced. Extensions may reach any network the user can. |
| Subprocess spawn restrictions | Not enforced. Extensions may spawn arbitrary processes. |
| System-call filtering | Not enforced. No seccomp / syscall filter applied. |
| Memory caps | Not enforced. An extension may exhaust memory. |
| CPU caps | Not enforced. An extension may block the event loop. |

The operational answer is: run the CLI inside a container when the session's security posture demands these boundaries. The wiki is explicit about this because it matters for `yolo`.

---

## The `yolo` container recommendation

Safety-critical operational guidance. Repeated here and on [Security Modes](Security-Modes) because a reader may arrive at either cold:

- **`yolo` suppresses tool-call prompts.** Combined with v1's lack of extension sandboxing, a malicious tool, hook, or MCP server can act with the user's privileges.
- **Recommended posture:** run `yolo` only inside a container with a restricted filesystem, capped network egress, and no persistent credentials beyond what the session needs.
- Operators running `yolo` in CI should tie the session lifetime to the container's lifetime (`yolo` session per container, no carry-over).

---

## Container guidance (informational)

The wiki does not prescribe a specific container runtime. The shape of a reasonable baseline:

```mermaid
flowchart LR
    Host[host OS] --> C[container]
    C --> Proc[stud-cli process]
    Proc --> FS[writable scratch dir<br/>/work]
    Proc --> Net[network egress<br/>allowlist]
    Proc --> Creds[session-scoped<br/>credentials]
    C -->|no mount| HostFS[host filesystem]
    C -->|no share| HostEnv[host env vars]
```

Operational hints:

- Mount only the working directory read-write; keep `~` outside the container.
- Inject credentials as container env vars scoped to the session.
- Restrict outbound network to the LLM provider and any MCP servers the session needs.
- Do not share the user's global `~/.stud/` into the container unless the session depends on it.

---

## What core does enforce

| Surface | Enforced at |
|---|---|
| Tool-call approval | Runtime, per call (see [Security Modes](Security-Modes), [Tool Approvals](Tool-Approvals)). |
| Extension load gate | Session start (see [Project Trust](Project-Trust), [Validation Pipeline](../contracts/Validation-Pipeline)). |
| LLM context isolation | Context assembly (see [LLM Context Isolation](LLM-Context-Isolation)). |
| Env read scoping | Per-lookup (see [Env Provider](../core/Env-Provider)). |
| Audit of sensitive actions | Every approval, trust decision, switch, override (see [Audit Trail](../operations/Audit-Trail)). |

These are correct-by-construction invariants inside the process. They do not prevent an in-process extension from doing something evil once trusted — they make the trust decision the point where it was catchable.

---

## Future sandboxing

Enumerated so the wiki reflects the direction without over-committing:

| Model | What it would add |
|---|---|
| Worker per extension | Prevents event-loop blocking; partial memory isolation. |
| Out-of-process for project scope | True process boundary for the tier most likely to be untrusted. |
| OS-level sandbox (seccomp / AppArmor / macOS sandbox) | System-call / filesystem restriction on the host process. |
| Wasm extension host | Serializable-only API; syscall-free execution. |

v1 picks none of these. The combination of trust + consent + mode + audit is the v1 answer.

See [Extension Isolation](Extension-Isolation) for the full enumeration.

---

## Tool sensitivity and operator awareness

Tools declare sensitivity (`read` / `mutate` / `network` / `shell`) so operators running in `yolo` can review what a session is capable of through [Tools](../contracts/Tools).

A tool's declared sensitivity is not a runtime boundary. It is operator-facing information to inform the `yolo`-vs-`ask` decision and the container-vs-no-container decision.

---

## What "sandbox" does **not** mean here

- It does **not** refer to a JavaScript/TypeScript sandbox primitive within the runtime (VM contexts, worker threads as a security boundary, etc.). Those are not v1 controls.
- It does **not** refer to an extension-specific manifest of permissions (e.g., "this tool may only read `src/`"). v1 has no such per-extension permission mechanism.
- It does **not** refer to Project Trust itself — Project Trust is a consent gate, not a sandbox.

The wiki is careful with vocabulary because "sandbox" is an easy word to overuse. See [Glossary](../overview/Glossary).

---

## Related pages

- [Extension Isolation](Extension-Isolation)
- [Trust Model](Trust-Model)
- [Project Trust](Project-Trust)
- [Security Modes](Security-Modes)
- [Tool Approvals](Tool-Approvals)
- [MCP Trust](MCP-Trust)
- [Env Provider](../core/Env-Provider)
- [Audit Trail](../operations/Audit-Trail)
