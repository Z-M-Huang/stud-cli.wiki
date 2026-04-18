# Edit

Bundled reference tool. Replaces a unique substring in a file. Sensitivity: `mutate`.

Reference only. Contract in [Tools](../../contracts/Tools).

---

## Shape

| Field | Meaning |
|---|---|
| Name | `Edit` |
| Sensitivity | `mutate` |
| Inputs | `path`, `old`, `new`, `occurrence?` (default: require unique). |
| Output | `{ pathEdited, byteOffset, replacementCount }`. |

---

## Semantics

```mermaid
flowchart TD
    Invoke[invoke] --> Read[read file]
    Read --> Count[count occurrences of old]
    Count --> Check{unique?}
    Check -->|no| Fuzzy[fuzzy match fallback<br/>if allowed]
    Check -->|yes| Replace[replace]
    Fuzzy -->|confident match| Replace
    Fuzzy -->|ambiguous| Fail[InputInvalid / Ambiguous]
    Replace --> Write[write file]
    Write --> Done[return result]
```

- **Uniqueness check.** Default behavior requires `old` to appear exactly once. If not, a typed error steers the LLM to supply more context.
- **Fuzzy match.** Whitespace-normalized substring matching as a fallback when the caller passes `fuzzy: true`. Still requires unambiguous result.
- **Atomic write.** Writes through a temp file + rename to avoid partial writes.

---

## Failure modes

| Outcome | Class / code |
|---|---|
| `old` not found | `ToolTerminal` / `NotFound`. |
| Multiple matches without `occurrence` | `ToolTerminal` / `Ambiguous`. |
| File not readable / writable | `ToolTerminal` / `Forbidden` or `IO`. |
| Path traversal outside workspace | `ToolTerminal` / `Forbidden` (guard hook may apply). |

---

## Security

- `mutate` sensitivity — the prompt shows the path being mutated.
- Core does not enforce workspace-scoped writes in v1; a guard hook may (see [Hooks](../../contracts/Hooks)).
- Binary files are rejected with `InputInvalid` / `NotText`.

---

## Observability

- `ToolInvocationStarted` with `{ path, oldRef, newRef }` (sizes / hashes; not the strings themselves, to keep the audit light).
- `ToolInvocationSucceeded` with `replacementCount` and `byteOffset`.
- Post-tool hooks may read the diff if supplied in the payload.

---

## Related pages

- [Tools (contract)](../../contracts/Tools)
- [Hooks (contract)](../../contracts/Hooks)
- [Tool Approvals](../../security/Tool-Approvals)
