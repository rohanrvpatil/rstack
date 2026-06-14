---
name: ai-regression-test-ci
description: >-
  Bootstraps comprehensive regression test coverage (unit, integration, smoke,
  Playwright E2E) and a CI gate that runs before deploy. Installs missing test
  tooling (pytest, vitest, jest, playwright, etc.). Maps tests to 20
  AI-regression categories (shared services, API contracts, auth, edge cases,
  etc.). Use when AI changes break other features, when adding test CI, setting
  up pytest/playwright, bootstrapping test coverage, or preventing regressions
  on login and critical flows.
disable-model-invocation: true
---

# AI Regression Test CI

Set up a regression safety net in any repo (frontend, backend, monorepo, any stack). Goal: **tests block bad merges before deploy**.

## Progress tracker

Copy and update as you go:

```
Regression test setup:
- [ ] Phase 1: Discover stack, existing tests, and CI
- [ ] Phase 2: Install missing test tooling
- [ ] Phase 3: Audit regression-prone areas
- [ ] Phase 4: Create test directory structure
- [ ] Phase 5: Write unit tests
- [ ] Phase 6: Write integration tests
- [ ] Phase 7: Write smoke tests
- [ ] Phase 8: Write Playwright E2E tests (if UI exists)
- [ ] Phase 9: Add/update CI workflow
- [ ] Phase 10: Verify locally — all jobs green
- [ ] Phase 11: Deliver summary
```

---

## Phase 1: Discover

Inspect before changing anything:

| Signal | Stack |
|--------|-------|
| `package.json` | Node / TS / JS |
| `pyproject.toml`, `requirements*.txt` | Python |
| `go.mod` | Go |
| `Cargo.toml` | Rust |
| `pom.xml`, `build.gradle` | Java / Kotlin |
| Both frontend + backend dirs | Monorepo or multi-repo — test each |

Also record:

1. **Existing tests** — `tests/`, `__tests__/`, `*.test.*`, `*.spec.*`
2. **Existing CI** — `.github/workflows/`, `.gitlab-ci.yml`, etc.
3. **Critical flows** — login, signup, search/filter/sort, CRUD, import/export, payment, sync jobs
4. **Shared modules** — services, utils, auth helpers, serializers
5. **External deps** — DB, Redis, email, OAuth, webhooks, payment APIs

Match existing conventions. Extend — do not replace — working test infrastructure.

---

## Phase 2: Install missing tooling

Install only what the stack needs and the project lacks. See [stack-tooling.md](stack-tooling.md) for install commands and config snippets.

**Minimum tooling per layer:**

| Layer | Default tool | When to skip |
|-------|--------------|--------------|
| Unit | pytest / vitest / jest / go test | Already configured |
| Integration | Same runner + HTTP/DB client | Pure frontend lib |
| Smoke | curl scripts or lightweight HTTP tests | No HTTP server |
| E2E | Playwright | No UI / API-only backend |

After install, add npm/pip/make scripts so CI and local dev use the same commands:

```
test:unit          # fast, mocked externals
test:integration   # real DB/services (containerized in CI)
test:smoke         # health + critical endpoints
test:e2e           # Playwright critical flows
test               # runs unit (+ integration if fast enough)
test:ci            # full suite CI runs (all of the above)
```

Run install commands. Confirm binaries exist (`pytest --version`, `npx playwright --version`, etc.).

---

## Phase 3: Audit regression-prone areas

Walk the codebase (or recent diffs) and list targets. Map each to categories from [coverage-categories.md](coverage-categories.md). **Only test categories that exist in this project.**

Priority order:

1. Shared services and utilities
2. Auth and authorization
3. API response contracts (backend) / API client types (frontend)
4. State transitions and business logic
5. Edge cases on the above
6. Everything else that applies

Produce a short audit table before writing tests:

```markdown
| Module / flow | Category | Test type | Priority |
|---------------|----------|-----------|----------|
| auth/login    | 4, 18    | integration + e2e | P0 |
| email_service | 1, 12    | unit (mocked)     | P0 |
```

P0 = must have before claiming done. P1 = add if time. Skip irrelevant rows.

---

## Phase 4: Test directory structure

Use project conventions when they exist. Default layout:

```
tests/
  unit/           # pure logic, mocked deps
  integration/    # API, DB, auth with real/test services
  smoke/          # health + critical path HTTP checks
e2e/              # Playwright specs (or tests/e2e/)
  fixtures/       # auth state, test data
  playwright.config.ts
```

Frontend-only:

```
src/
  **/*.test.ts    # colocated unit tests (if project prefers)
e2e/
  login.spec.ts
  critical-flows.spec.ts
```

---

## Phase 5–8: Write tests

Follow **AAA** (Arrange → Act → Assert). Mock all external APIs in unit tests. Use real DB/services only in integration (via CI containers).

### Unit tests (Phase 5)

Target: shared services, utilities, validators, serializers, hooks, pure business logic.

- One describe/context per module
- Happy path + edge cases + failure cases per public function
- Cover categories 1, 3 (partial), 7, 8, 16 from [coverage-categories.md](coverage-categories.md)

### Integration tests (Phase 6)

Target: API endpoints, DB queries, auth middleware, background job handlers.

- Use test DB or in-memory equivalent; reset between tests
- Test auth required / forbidden / allowed for each protected route
- Assert response shape (required fields, types, error format)
- Cover categories 2, 4, 5, 6, 8, 9, 11, 12 (mocked), 15

### Smoke tests (Phase 7)

Target: app starts, health endpoint, login, one read + one write on critical resource.

- Fast (< 60s total)
- Run against local server or CI-started app
- Cover categories 18 (happy path subset), 9 (backward compat spot-check)

Example smoke checklist (adapt paths):

```
- GET /health → 200
- POST /auth/login → 200 + token
- GET /api/critical-resource → 200 + expected keys
- POST /api/critical-resource → 201 or expected error
```

### Playwright E2E (Phase 8)

Skip only if project has no UI. Minimum specs:

| Spec | Covers |
|------|--------|
| `login.spec.ts` | Login happy path, invalid credentials, logout |
| `critical-flows.spec.ts` | Top 2–3 user workflows (search/filter, CRUD, form submit) |
| `states.spec.ts` | Loading, empty, error UI states |

Use `storageState` fixture for authenticated tests. Never commit real credentials — use env vars or test accounts.

Cover categories 10, 18, 19 from [coverage-categories.md](coverage-categories.md).

**Comprehensiveness rule:** For each P0 module, at minimum:
- 1 happy path
- 2+ edge cases (null, empty, boundary)
- 1 failure/unauthorized case (if applicable)

---

## Phase 9: Add/update CI

**Rule:** Deploy and `docker compose up` for runtime **never** run before tests pass.

Required job order:

```
lint → typecheck → test:unit → test:integration → test:smoke → test:e2e → build → deploy
```

Skip jobs the stack doesn't use (no UI → skip e2e; no types → skip typecheck).

See [ci-templates.md](ci-templates.md) for GitHub Actions templates (Node, Python, monorepo, Playwright).

When extending an existing deploy-only workflow: **add a `test` job that `deploy` depends on**. Do not duplicate deploy logic.

CI must:

- Trigger on `push` and `pull_request`
- Cache dependencies (lockfile-keyed)
- Use service containers for Postgres/Redis in integration jobs
- Upload test reports on failure (JUnit, Playwright HTML) when supported
- Set `PLAYWRIGHT_BROWSERS_PATH` or run `npx playwright install --with-deps` in e2e job

---

## Phase 10: Verify locally

Run the exact commands CI will run:

```bash
# Example — adapt to project scripts
npm run lint && npm run typecheck
npm run test:unit
npm run test:integration    # may need docker compose -f docker-compose.test.yml up -d
npm run test:smoke
npm run test:e2e
```

Fix failures. Re-run full sequence after each fix. **Do not claim done until all pass.**

---

## Phase 11: Deliver summary

Report to the user:

```markdown
## Regression test setup complete

### Tooling added
- [list packages and scripts added]

### Tests added
- Unit: N files, M tests — [modules covered]
- Integration: N files, M tests — [endpoints/flows covered]
- Smoke: [checks covered]
- E2E: [specs covered]

### CI
- Workflow: [path]
- Jobs: lint → typecheck → unit → integration → smoke → e2e → deploy
- Deploy gated on tests: yes/no

### Coverage categories addressed
- [list category numbers from coverage-categories.md that apply]

### Manual follow-up
- [ ] Add CI secrets (test DB URL, E2E credentials)
- [ ] Seed test data script
- [ ] Expand P1 tests for [modules]
```

---

## Decision rules

| Situation | Action |
|-----------|--------|
| Tests already exist | Extend; fill gaps from audit — don't rewrite |
| Deploy-only CI | Add test jobs; make deploy `needs: test` |
| No UI | Skip Playwright; add API smoke tests |
| Flaky E2E | Fix selectors/waits; use `data-testid`; no `sleep()` |
| Slow integration suite | Split: PR runs unit+smoke; merge to main runs full |
| User didn't ask to commit | Don't commit; still run local verification |
| Monorepo | Separate test jobs per package; matrix or parallel jobs |

---

## Anti-patterns

- Do not refactor production code while adding tests unless required for testability
- Do not test implementation details — test behavior and contracts
- Do not call real third-party APIs in CI — mock or use sandbox keys
- Do not add tests that depend on execution order
- Do not skip auth tests on "internal" endpoints

---

## Additional resources

- [coverage-categories.md](coverage-categories.md) — 20 AI-regression categories with test mapping
- [stack-tooling.md](stack-tooling.md) — install commands per stack
- [ci-templates.md](ci-templates.md) — GitHub Actions workflow templates
- [examples.md](examples.md) — copy-paste test patterns (unit, integration, smoke, Playwright)
