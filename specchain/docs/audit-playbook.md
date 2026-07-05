# Audit Playbook

What `spec-auditor` looks for, per category, when `/audit-spec` runs. Each dispatched auditor gets the relevant section(s) below plus **Finding format**. Adapt depth to repo size — a 2K-line CLI gets a lighter pass than a 500K-line monorepo.

A finding is only a finding with evidence. "Probably has N+1 queries somewhere" is not a finding; `orders/api.ts:142 issues one query per order item inside a loop` is.

**Grounding pass:** the orchestrator normally hands you a decided-tradeoffs list already distilled from `specchain/product/mission.md`, `specchain/product/roadmap.md`, and existing `specchain/specs/*/spec.md` — use that list, don't re-derive your own from these files. A tradeoff on that list is settled — not a finding. Only read these files directly yourself when no such list was supplied (e.g. auditing directly under `--solo`) or the supplied list looks incomplete for what you're seeing. Independent re-derivation across parallel auditors is how two auditors reach different verdicts on the same roadmap item — use the shared list so every category agrees.

---

## 1. Correctness / Bugs

The highest-trust category — real bugs found by reading, not speculation.

- Error handling: swallowed exceptions, empty catch blocks, `catch (e) { console.log(e) }` on critical paths, missing error states in UI code.
- Async hazards: unawaited promises, race conditions on shared state, missing cancellation/cleanup (stale closures in React effects, listeners never removed).
- Null/undefined flows: non-null assertions on values that can be null, optional chaining hiding a value that must exist, unchecked array indexing.
- Boundary conditions: off-by-one, empty-collection handling, timezone/locale assumptions, integer overflow in counters/IDs.
- State machines: impossible-state combinations representable in types, status enums with unhandled branches (`default:` that silently no-ops).
- Concurrency: check-then-act on shared resources, missing transactions around multi-write operations, idempotency of retried operations (webhooks, queues).
- Type escape hatches: `any` / `as` casts / `@ts-ignore` clusters — each one is a place the compiler was overruled.
- Resource leaks: unclosed handles, connections, subscriptions; missing `finally`.

## 2. Security

Review only what is directly supported by code evidence. Keep findings framed as defensive maintenance: identify the code pattern, explain the production impact, describe the remediation. Keep plans at the level of code/config changes and tests — no runnable demonstration strings, no step-by-step misuse details.

**Handling rule:** never copy a secret value into a finding, a requirements.md, or a spec — those files get committed. Reference the `file:line` and credential type only ("Stripe live key at `config.ts:12`"); the fix sketch always includes rotation, not just removal.

**By-design is not a finding:** standard platform conventions are intentional (honoring `https_proxy`, reading `~/.netrc`, a local dev tool shelling out to a configured package manager). A tradeoff recorded in a shipped spec is likewise settled. Flag these only when the implementation adds risk beyond the convention or the documented decision itself.

- Credential hygiene: hardcoded keys/tokens/passwords, credentials in committed `.env` files, credentials logged or persisted.
- Data crossing into interpreters or privileged APIs: SQL/shell assembled from request data, HTML sinks fed by user content, dynamic execution APIs with runtime input, filesystem paths from request data.
- Access control: endpoints lacking server-side identity checks, authorization enforced only client-side, object access by ID without ownership/tenant checks (IDOR), missing CSRF checks on state-changing routes.
- Input contracts: API boundaries trusting request bodies without schema validation, file upload handling without type/size/storage constraints, broad object assignment from request data (mass assignment).
- Dependency posture: run the ecosystem's audit command read-only (`npm audit`, `pip-audit`, `cargo audit`); report only critical/high advisories on reachable runtime paths.
- Production configuration: overly broad CORS with credentials allowed, missing hardening headers, cookies missing `HttpOnly`/`Secure`/`SameSite`, debug behavior enabled in production config.
- Data minimization: PII in logs, stack traces returned to clients, internal error detail in API responses.

## 3. Performance

Algorithmic and architectural wins, not micro-optimizations.

- N+1 patterns: query/fetch per item inside loops or per list-row render; missing batching/dataloader.
- Wrong complexity: nested scans over the same collection where a Map lookup belongs.
- Caching gaps: identical expensive computations repeated per request/render; missing memoization at clear boundaries; no HTTP/data-layer caching on stable data.
- Payload size: over-fetching, missing pagination on unbounded lists, large JSON shipped to clients.
- Frontend: heavyweight deps for trivial use, missing code-splitting, unoptimized images/fonts, client-side fetching for data available at render time.
- Backend: synchronous work that belongs in a queue, missing indexes implied by query patterns (flag for verification, don't claim without schema evidence).
- Build/CI: slow CI from missing caching, redundant pipeline steps, unparallelized test suites.

## 4. Test Coverage

Not a percentage — *which untested code is dangerous*.

- Map critical paths (money, auth, data mutation, the feature the repo exists for) and check which have zero/trivial coverage.
- High-churn modules (git log) + no tests = top refactor risk; flag as "characterization tests first."
- Existing test quality: tests asserting nothing meaningful, heavy mocking that tests the mocks, snapshot tests nobody reads, flaky patterns (real timers, real network).
- Missing layers: unit-only suites with zero integration coverage on API boundaries, or slow E2E for what a unit test would catch.
- Verification infrastructure: no one-command way to know the codebase works is finding #1 — a prerequisite spec for any risky change.

## 5. Tech Debt & Architecture

- Duplication: the same logic in 3+ places; divergent copies that have drifted.
- Layering violations: UI importing data-layer internals, circular dependencies, "utils" grab-bags with high fan-in.
- Dead code: unexported-and-unused modules, fully-rolled-out flags still branching, commented-out blocks, unused manifest deps.
- God objects: files an order of magnitude larger than the repo median; functions with double-digit params or deep nesting.
- Inconsistent patterns: three ways of doing data fetching/error handling/styling — name the winner and plan the consolidation.
- Abstraction mismatches: premature abstractions with one implementation, or missing abstractions where the same change always touches N files in lockstep.

## 6. Dependencies & Migrations

- Major-version lag with real cost to staying behind (EOL, security-fix cutoff, ecosystem incompatibility) — not every minor bump.
- Deprecated APIs in use with announced removal timelines.
- Abandoned dependencies (no release in years, archived) on critical paths.
- Duplicate dependencies solving the same problem (two date libs, two HTTP clients).
- Lockfile/manifest drift, inconsistent version pinning across a monorepo.
- Estimate blast radius (files touched) for each migration candidate — drives effort and whether to recommend it at all.

## 7. DX & Tooling

- Missing/broken: typecheck script, lint config, formatter, pre-commit hooks.
- Slow feedback loops: dev-server or test startup in minutes, no watch mode, uncached CI.
- Onboarding friction: wrong/incomplete README setup steps, undocumented env vars, no `.env.example`.
- Missing `CLAUDE.md`/`AGENTS.md` — high-leverage since SpecChain agents will read it; recommend one and include its outline as a spec.
- Error messages/logging: unstructured logs, missing correlation IDs, debugging requiring code changes.

## 8. Docs

Lowest default priority — only flag where absence has a concrete cost:

- Public API surface without reference docs.
- Architectural decisions nobody can reconstruct, for actively-contested areas.
- Stale docs that are actively wrong (worse than missing) — setup instructions, API examples that no longer compile.

## 9. Direction — features & where to take this next

Forward-looking: not what's broken, but what this codebase wants to become. **Grounding rule:** every suggestion must cite evidence from the repo itself — "add dark mode" fits any project and is noise, not a finding. Sources of grounded signal:

- **Unfinished intent**: TODO/FIXME clusters around one theme, flags never rolled out, stubbed modules, abandoned mid-feature work in git history.
- **Stated-but-undelivered**: `specchain/product/roadmap.md` items with no corresponding code, README/docs promises with no implementation, config options that are no-ops. `specchain/product/mission.md` naming users or use cases the code hasn't caught up to is the strongest signal — prefer it over inferred intent, and never propose something a shipped spec already rejected.
- **Surface asymmetries**: one-directional pairs (export without import, create without bulk-create), entities with CRUD minus one.
- **The adjacent possible**: capabilities the existing architecture makes disproportionately cheap — a plugin system one interface away, an integration the data model already supports.
- **Friction worth productizing**: things users evidently do by hand around the project (visible in docs/examples/issues) that it could absorb.

Direction findings use the standard format with two adaptations: **Impact** is product/user value (who wants this and why now), **Confidence** reflects how grounded the evidence is, not certainty it's the right call. Effort estimates here are coarser — say so. A selected direction finding becomes a spec scoped as *investigate/define the API*, not *build everything*.

---

## Finding format

Every finding, from every category and every auditor, comes back in this shape:

```markdown
### [CATEGORY-NN] Short imperative title

- **Evidence**: `path/file.ts:123` — one-sentence description of what's there. (2-5 strongest locations; note "and ~N similar sites" if widespread.)
- **Impact**: What goes wrong / what's being paid because of this. Concrete: "every order-list render issues 1+N queries," not "suboptimal."
- **Effort**: S (hours) / M (a day-ish) / L (multi-day) — for the fix, including tests.
- **Risk**: What the fix could break; LOW/MED/HIGH plus one line why.
- **Confidence**: HIGH (read the code, certain) / MED (strong signal, needs verification) / LOW (smell, needs investigation).
- **Fix sketch**: 1-3 sentences. Not the spec — just enough to judge effort honestly.
```

## Prioritization rubric

Order findings by **leverage = impact ÷ effort, discounted by confidence and fix-risk**. Tiebreakers:

1. Anything that unblocks other findings (verification baseline, characterization tests) floats up.
2. Security findings with HIGH confidence float above equivalent-leverage non-security findings.
3. Prefer findings whose fix has a clean verification story — SpecChain's implementer/verifier pipeline succeeds fastest on those.
4. "Not worth doing" is a valid verdict; record it with one line of reasoning in the audit's rejected list so it isn't re-surfaced next run.
