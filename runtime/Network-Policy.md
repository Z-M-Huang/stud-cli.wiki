# Network Policy

stud-cli gates every outbound network call through a layered allowlist.

---

## Allowlist entry shape

Each entry has these fields:

| Field | Required | Type | Meaning |
|---|---|---|---|
| `host` | yes | string | Exact host or leading-wildcard form (`*.example.com`). |
| `ports` | no | list of integers | Destination ports the match applies to (omitted = any). |
| `scope` | yes | `"bundled" \| "global" \| "project"` | The scope that contributed the entry. |

Rules:

- `host` must match `^[a-z0-9.-]+$`, with an optional leading `*.` wildcard.
- Exact hosts match only that hostname.
- Leading-wildcard hosts match subdomains only. `*.example.com` matches `api.example.com` but does not match `example.com`.
- `ports`, when present, restrict the match to those destination ports.
- Invalid entry shapes fail policy load with `Validation/PolicyInvalid`.

---

## Scope precedence

The effective network policy is loaded by layering scopes in this order:

1. `project`
2. `global`
3. `bundled`

Higher-precedence scopes win. The merged policy used at runtime is:

- ordered as `project > global > bundled`
- de-duped by the effective entry key
- exposed for inspection by the `/network-policy` reference command via `describe()`

`check(url)` returns the first matching entry in that merged order.

---

## Enforcement

Any code path that opens a network connection must check the target URL against the active policy before issuing the request.

- Allowed targets proceed.
- Blocked targets throw `ToolTerminal/NetworkDenied` with the rejected `host`, `port`, and `url` carried as context.

The denial is terminal and pure: the policy itself does not open connections or mutate runtime state.

---

## Inspection

The `/network-policy` reference command renders the merged allowlist returned by `describe()`, including the final precedence-resolved order and scopes.

---

## Related pages

- [Settings Shape](../contracts/Settings-Shape)
- [Security Modes](../security/Security-Modes)
- [OpenAI-Compatible](../providers/OpenAI-Compatible)
- [Protocol Adapters](../providers/Protocol-Adapters)
