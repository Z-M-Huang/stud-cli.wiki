# Conformance and Testing

What a conforming extension looks like and how extension authors verify they have one. This page is normative on conformance; it does not prescribe a specific test framework.

> **Meta-contract guidance.** This page describes conformance rules shared by every category contract. It is not itself a per-category contract and carries no independent `contractVersion`. Breaking changes to the conformance rules are recorded on the affected category contracts' changelogs.

**Harness version:** `contractVersion: 1.0.0` (initial release — see [Changelog](#changelog) below).

---

## Conformance checklist

A conforming extension:

- Declares every field the [Contract Pattern](Contract-Pattern) requires and every field its per-category contract adds.
- Declares a `contractVersion` that matches a version core accepts for the category.
- Declares a `requiredCoreVersion` range that the target core version falls within.
- Accepts its declared `configSchema` and rejects config that violates it.
- Implements the lifecycle entry points it advertises; omitted entries default to no-op (but `dispose` is always idempotent).
- Persists only declared state in its state slot, and declares no state slot if it holds none.
- Uses only the [Host API](../core/Host-API) for interaction with core.
- Audits the actions its contract requires (guard-hook denies, SM decisions, provider auth exchanges, commands that mutate session state).
- Respects the category's cardinality rules and reload behavior.
- Conforms to its category's security notes.

An extension that violates any of the above is **non-conformant**, regardless of whether it functionally runs.

---

## Test categories

```mermaid
flowchart LR
    Shape[shape tests] --> Config[config-schema tests] --> Life[lifecycle tests] --> Inter[interaction tests] --> Sec[security tests]
```

### Shape tests

Assert:

- The extension's declared `kind` matches the category it implements.
- Required fields are present and of the right type.
- `contractVersion` is a valid semver.
- `requiredCoreVersion` is a valid semver range.

### Config-schema tests

Assert:

- Valid configs load.
- Invalid configs produce diagnostics with field paths.
- Unknown keys in strict mode are rejected.
- Out-of-range values are rejected with useful errors.

### Lifecycle tests

Assert, for each declared phase:

- `init` validates and prepares without side effects outside the extension's declared surfaces.
- `activate` registers idempotently (calling twice is a harmless no-op).
- `deactivate` drains in-flight work and refuses new.
- `dispose` is idempotent and releases all resources.

And across phases:

- `deactivate` + `activate` returns to the post-`activate` state.
- `dispose` after `deactivate` is safe.
- Out-of-order calls (e.g., `dispose` before `deactivate`) are well-defined (typically harmless).

### Interaction tests

Assert:

- The extension reaches core only through the Host API.
- It does not read another extension's state slot.
- It does not resolve env values it did not declare.
- It does not drive the Interaction Protocol from contexts the contract forbids (e.g., a hook).
- Observer sub-kinds are pure (no mutation of stage data); transform sub-kinds do not mutate fields they should not.

### Security tests

Assert, per the category's security notes:

- Secrets are never persisted in a state slot.
- Secret-shaped fields never appear in emitted events.
- Declared behavior matches actual behavior: a tool declared `read` must not write; a Context Provider must not call `host.env.get(name)` (the API is not present in its Host API surface — see [Env Provider § Per-category Host-API scoping](../core/Env-Provider#per-category-host-api-scoping-the-actual-ban)).
- Audit records fire where the contract requires.

---

## The drift test

One additional test is universal and non-obvious: **the drift test**.

- Write the extension's state slot at slot version `N`.
- Manually bump the extension's slot version to `N+1`.
- Resume; invoke the extension's `migrate(from, to, payload)`.
- Assert `migrate` returns a valid `N+1` payload or fails with a meaningful diagnostic.

See [Extension State](Extension-State). A stateful extension without a drift test will bite at the first version bump.

---

## Fixtures

The wiki does not prescribe a specific fixture format. Extension authors should at minimum have:

- A **minimum-valid config** fixture that exercises the happy path.
- A **worst-plausible config** fixture with every optional field set.
- A **known-bad config** fixture per distinct validation error.
- For stateful extensions: a **pre-migration slot** and **post-migration slot** fixture.

Fixtures live with the extension's code; the wiki does not own them.

---

## Replay determinism

Extensions that advertise a deterministic profile must be replay-safe:

- Given the same session history and the same config, the same inputs produce the same outputs.
- Wall-clock, randomness, and environment reads outside the declared env references are not allowed.

Non-deterministic surfaces (compaction, LLM sampling, retries) are a core concern — see [Determinism and Ordering](../runtime/Determinism-and-Ordering). An extension that claims determinism but depends on a non-deterministic surface upstream is non-conformant.

---

## Pre-release checklist

Before releasing a contract-version bump or an extension version that changes declared surface:

- Shape tests pass on the full `contractVersion` matrix the extension supports.
- Config-schema tests cover every new config field.
- Lifecycle tests cover any new phase behaviors.
- Security tests still pass with redaction enabled and disabled.
- If the state-slot shape changed, slot-version bumped and drift test passes.
- The contract's changelog is updated.
- The [Deprecation Policy](Deprecation-Policy) is followed for any removed or renamed surface.

---

---

## Conformance check matrix

The following table is normative. Every check listed as **required** must pass before a conformance run is considered green. Category-specific checks run only when the extension's `kind` matches the listed categories.

| Check | Required | Applies to |
|---|---|---|
| `shape` | yes | all |
| `cardinality` | yes | all |
| `config-fixtures-valid` | yes | all |
| `config-fixtures-invalid` | yes | all |
| `config-fixtures-worst-plausible` | yes | all |
| `lifecycle-order` | yes | all |
| `idempotent-dispose` | yes | all |
| `capability-declarations` | no | Provider |
| `typed-error-semantics` | no | Tool |

### Idempotent dispose

Every contract's conformance test **must** call `dispose` twice consecutively and assert:

1. The second invocation completes without throwing.
2. No disposal event fires a second time.
3. The extension is not left in a partially disposed state.

This is the `idempotent-dispose` check. It applies to every extension category, is always required, and cannot be waived.

---

## Changelog

### 1.0.0 — initial

- Initial conformance harness: nine checks (the matrix above) and the idempotent-dispose assertion. Every contract's conformance test must run the required checks before a session is considered green.

---

## Related pages

- [Contract Pattern](Contract-Pattern)
- [Validation Pipeline](Validation-Pipeline)
- [Extension Lifecycle](../core/Extension-Lifecycle)
- [Extension State](Extension-State)
- [Deprecation Policy](Deprecation-Policy)
- [Host API](../core/Host-API)
- [Determinism and Ordering](../runtime/Determinism-and-Ordering)
