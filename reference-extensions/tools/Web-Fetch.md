# Web-Fetch

Bundled reference tool. Fetches a URL, converts HTML to Markdown, truncates if oversize. Sensitivity: `network`.

Reference only. Contract in [Tools](../../contracts/Tools).

---

## Shape

| Field | Meaning |
|---|---|
| Name | `WebFetch` |
| Sensitivity | `network` |
| Inputs | `url`, `maxBytes?`, `method?` (default `GET`), `headers?`. |
| Output | `{ content, contentType, truncated, status, finalUrl? }`. |

---

## Behavior

```mermaid
flowchart TD
    Invoke[invoke] --> Validate[validate URL]
    Validate --> Fetch[HTTP fetch]
    Fetch --> Type{content type?}
    Type -->|html| MD["HTML -> Markdown"]
    Type -->|text/*| Pass[pass through]
    Type -->|binary / other| Fail[InputInvalid / Unsupported]
    MD --> Limit{within maxBytes?}
    Pass --> Limit
    Limit -->|yes| Return[return content]
    Limit -->|no| Truncate[truncate with marker]
    Truncate --> Return
```

- TLS enforced; no opt-out.
- Redirects followed with a declared cap; `finalUrl` populated if redirects occurred.
- Non-HTML types fail with `InputInvalid` / `Unsupported` unless explicitly supported (plain text).

---

## Security

- Sensitivity `network` — in `ask` mode the prompt shows the URL.
- In `allowlist`, `WebFetch` on the list means the model can fetch freely; operators usually pair this with a guard hook that restricts to a URL allowlist.
- Response content is **untrusted** — web pages may carry prompt injection. See [LLM Context Isolation](../../security/LLM-Context-Isolation).

---

## Failure modes

| Outcome | Class / code |
|---|---|
| Non-2xx response | `ToolTerminal` / `HTTPError` (status in payload). |
| DNS / network error | `ToolTransient` / `NetworkTimeout`. |
| Invalid URL | `ToolTerminal` / `InputInvalid`. |
| Unsupported content type | `ToolTerminal` / `Unsupported`. |
| Truncated | Not an error — `truncated: true` flagged in output. |

---

## Observability

- `ToolInvocationStarted` with `{ url, method }`.
- `ToolInvocationSucceeded` with `{ status, contentType, truncated, finalUrl }`.
- Body content size / hash referenced, not inlined into audit.

---

## Related pages

- [Tools (contract)](../../contracts/Tools)
- [Tool Approvals](../../security/Tool-Approvals)
- [LLM Context Isolation](../../security/LLM-Context-Isolation)
- [Sandboxing](../../security/Sandboxing)
