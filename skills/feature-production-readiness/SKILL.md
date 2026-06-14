---
name: feature-production-readiness
description: >-
  Validates a newly built feature locally, fixes production gaps in code, wires
  CI (lint, typecheck, unit/integration tests on every push), orders tests before
  docker compose, writes feature documentation (DATABASE_TABLES.md,
  ENVIRONMENT_VARIABLES.md, feature .mdc rule), and outputs a manual deploy
  checklist. Use after a feature is built, before merge/deploy, or when the user
  asks to make a feature production-ready, add CI tests, document a feature, or
  prepare a ship checklist.
disable-model-invocation: true
---

# Feature Production Readiness

Run this workflow after implementation is functionally complete and before merge or deploy.

## Quick start

Copy this progress tracker and update as you go:

```
Production readiness:
- [ ] Phase 1: Discover project stack and existing CI
- [ ] Phase 2: Local verification (lint, typecheck, tests, manual flow)
- [ ] Phase 3: Production code fixes
- [ ] Phase 4: Add/update CI pipeline
- [ ] Phase 5: Verify CI locally
- [ ] Phase 6: Post-deploy checks (if deploy config exists)
- [ ] Phase 7: Feature documentation (DATABASE_TABLES, ENV, .mdc)
- [ ] Phase 8: Deliver manual checklist
```

---

## Phase 1: Discover

Inspect the repo before changing anything:

1. **Stack**: language, framework, package manager, test runner, linter, type checker
2. **Existing CI**: `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`, etc.
3. **Local dev**: `docker-compose.yml`, `Makefile`, `package.json` scripts, README
4. **Deploy**: env vars, migrations folder, seed scripts, infra config
5. **Feature scope**: files changed, new env vars, new APIs, DB changes, external integrations
6. **Existing docs**: locate `DATABASE_TABLES.md`, `ENVIRONMENT_VARIABLES.md`, and any `.cursor/rules/*` feature docs — note paths if the project uses `docs/` instead of repo root

Match existing conventions. Do not introduce new tools unless the project has none.

**Capture for Phase 7:** table names/columns from migrations and ORM models; env vars from `os.environ` / `process.env` / config modules; file paths from the feature diff; formulas and state machines from service layer code.

---

## Phase 2: Local verification

Run checks in this order (adapt commands to the stack):

| Step | Examples |
|------|----------|
| Install deps | `npm ci`, `pnpm install`, `pip install -r requirements.txt`, `go mod download` |
| Lint | `npm run lint`, `ruff check`, `eslint .`, `golangci-lint run` |
| Typecheck | `tsc --noEmit`, `mypy .`, `pyright`, `go vet` |
| Unit tests | `npm test`, `pytest`, `go test ./...`, `cargo test` |
| Integration tests | project-specific test target or `pytest tests/integration` |
| Manual feature flow | exercise the happy path and one failure path locally |

**Fix failures before proceeding.** Re-run the full check sequence after each fix.

**Docker rule:** Do not run `docker compose up` (or equivalent) until lint, typecheck, and tests pass locally. Integration tests that need services may use `docker compose up` only for the test job — see [ci-patterns.md](ci-patterns.md).

---

## Phase 3: Production code fixes

Audit the feature diff for production gaps. Fix in code when possible; otherwise note for the manual checklist.

| Area | Look for |
|------|----------|
| Config | Hardcoded localhost URLs, dev API keys, missing env var reads |
| Feature flags | Dev-only toggles left on |
| Error handling | Unhandled promise rejections, bare `except`, missing HTTP error responses |
| Logging | `console.log` / `print` left in hot paths; missing error context |
| Security | Secrets in code, permissive CORS, missing auth on new endpoints |
| Performance | N+1 queries, unbounded lists, missing pagination |
| Observability | Health endpoint still accurate; new deps need timeouts/retries |
| Assets | Build output paths, CDN URLs, cache headers |

Keep changes minimal and scoped to the feature.

---

## Phase 4: Add or update CI

**Goal:** Every `push` runs lint, typecheck, unit tests, and integration tests (when applicable).

### Required CI job order

```
1. checkout + install dependencies
2. lint
3. typecheck (if project uses static types)
4. unit tests
5. integration tests (with service containers OR compose-for-tests only)
6. build (optional)
7. docker compose up / deploy (ONLY after steps 2–5 pass)
```

Never place `docker compose up` or deploy steps before test jobs.

### What to add if missing

- Workflow file triggered on `push` (all branches) and `pull_request`
- Caching for dependencies (lockfile-keyed)
- Fail fast: lint and typecheck before expensive test steps
- Integration tests: use GitHub Actions `services:` (Postgres, Redis, etc.) or a dedicated `docker compose -f docker-compose.test.yml up -d` step that **runs only inside the test job** and is torn down after tests
- Artifact upload on failure (logs, junit XML) when the stack supports it

For stack-specific workflow snippets, see [ci-patterns.md](ci-patterns.md).

### Tests to write

Add tests for the feature if coverage is missing:

| Type | Cover |
|------|-------|
| Unit | Pure logic, validators, serializers, hooks, utilities |
| Integration | API endpoints, DB queries, auth flows, message handlers |

Follow the project's existing test style, directory layout, and mocking rules. No flaky tests; mock external APIs.

---

## Phase 5: Verify CI locally

Before claiming done:

1. Run the same commands CI will run (from Phase 2)
2. If workflow syntax changed, validate YAML (`actionlint` if available, or dry-run mentally)
3. Confirm the workflow triggers on `push`
4. Optionally push to a branch and confirm CI starts (only if user approves push)

---

## Phase 6: Post-deploy checks

If the project has a deploy target or health URL configured:

1. **Health ping**: `GET /health` or project-specific health endpoint
2. **Smoke test**: minimal scripted check of the new feature against staging/production URL
3. **Canary**: watch error rates or logs if tooling exists

Add a `smoke` or `post-deploy` CI job only when deploy credentials and URLs are already in CI secrets. Otherwise list smoke steps in the manual checklist.

---

## Phase 7: Feature documentation

After code and tests are stable, create or **enhance** (never replace wholesale) three documentation artifacts. Run this phase **after Phase 3** so docs reflect final behavior.

### Output locations

| File | Default path | Action |
|------|--------------|--------|
| `DATABASE_TABLES.md` | Repo root, or same dir as existing copy | Create from template if missing; append/update feature section if present |
| `ENVIRONMENT_VARIABLES.md` | Repo root, or same dir as existing copy | Create from template if missing; append/update feature section if present |
| `<feature-name>.mdc` | `.cursor/rules/<feature-name>.mdc` | Always create or update for this feature |

Use **kebab-case** for `<feature-name>` (e.g. `hr-partner-candidates`, `platform-applicant-sync`).

If the repo spans multiple packages (monorepo), place shared docs at the monorepo root; put package-specific table/env sections under headings. One `.mdc` per feature is fine even when backend and frontend live in sibling repos — create the rule in the repo where most logic lives, and cross-link paths to the other repo.

### 1) DATABASE_TABLES.md

Template: [database-tables-template.md](database-tables-template.md)

**Discover tables from:**

- Migration files (`alembic/`, `prisma/migrations/`, SQL files)
- ORM models / schemas (SQLAlchemy, Prisma, TypeORM, Mongoose)
- Raw SQL in services and repositories touched by the feature

**For each new or modified table, document:**

- Column name, type, nullable, default
- Primary key, foreign keys, indexes
- Relationship diagram (ASCII or mermaid)
- Migration file path and model file path
- Business rules (soft delete, uniqueness, triggers)

**Enhancement rule:** Preserve existing sections. Add a dated `### [Feature Name] — [YYYY-MM-DD]` block under **Feature tables**. If the feature only reads existing tables, list them under **Shared / existing tables touched** with READ/UPDATE/INSERT.

### 2) ENVIRONMENT_VARIABLES.md

Template: [environment-variables-template.md](environment-variables-template.md)

**Discover env vars from:**

- `os.environ`, `os.getenv`, `settings`, `config.py`, `.env.example`
- `process.env`, `next.config`, `import.meta.env`
- CI workflow `env:` blocks and deploy platform config references

**For each new or changed variable, document:**

- Name, purpose (one clear sentence), required vs optional
- Default value (if any)
- Example format (never real secrets)
- File(s) that read it
- CI secret name mapping (if applicable)

**Enhancement rule:** Preserve existing sections. Add a dated **Feature-specific — [Feature Name]** block. Move removed vars to **Deprecated** with replacement notes.

### 3) `<feature-name>.mdc`

Template: [feature-doc-template.mdc](feature-doc-template.mdc)

Cursor rule that teaches future agents (and humans) how the feature works.

**Must include:**

- YAML frontmatter: `description`, `globs` (patterns covering all feature files), `alwaysApply: false`
- **User / system flow** — sequence diagram + numbered steps from entry point to outcome
- **Error paths** — table of conditions and handlers
- **Related files** — backend, frontend, config, tests (paths from the diff)
- **Business logic & formulas** — calculations, thresholds, status machines, algorithms; cite implementing functions
- **External dependencies** — third-party APIs, queues, webhooks
- **Testing notes** — what to mock, manual QA steps
- Cross-links to `DATABASE_TABLES.md` and `ENVIRONMENT_VARIABLES.md` sections

**Enhancement rule:** If `<feature-name>.mdc` already exists, merge new flow/logic/files into it and append to the change log. Do not delete prior feature history unless the user asks.

### Documentation quality bar

- Every table and env var in the feature diff appears in the docs (or is explicitly marked N/A with reason)
- Formulas match code — verify against the implementation, not assumptions
- File paths are real and relative to repo root
- No secret values in any doc file
- Update **Last updated** date on each touched file

---

## Phase 8: Deliver manual checklist

Always end by writing `PRODUCTION_CHECKLIST.md` in the repo root (or path the user prefers). Use the template in [checklist-template.md](checklist-template.md).

Populate every section with concrete items discovered in Phases 1–7. Mark items the agent already completed as `[x]`. Leave genuinely manual steps as `[ ]`.

Present a short summary to the user:

- What was fixed in code
- What CI was added/changed
- What documentation was created or updated (`DATABASE_TABLES.md`, `ENVIRONMENT_VARIABLES.md`, `.cursor/rules/<feature-name>.mdc`)
- What still requires human action (secrets, migrations, seeds, DNS, etc.)

---

## Decision rules

| Situation | Action |
|-----------|--------|
| Project already has CI | Extend existing workflow; do not duplicate |
| No test runner configured | Add the stack-default runner and one smoke test |
| Integration tests need DB | Use CI service containers; avoid full compose in PR checks |
| User has not asked to commit | Do not commit; still write docs and `PRODUCTION_CHECKLIST.md` |
| Deploy platform unknown | Skip deploy automation; checklist only |
| `DATABASE_TABLES.md` exists | Enhance only — add/update feature section, preserve rest |
| `ENVIRONMENT_VARIABLES.md` exists | Enhance only — add/update feature section, preserve rest |
| Feature has no new DB tables | Still update `DATABASE_TABLES.md` shared/touched section, or note "no schema changes" |
| Feature has no new env vars | Still verify; note "no new env vars" in env doc or skip feature section with one-line note |
| Monorepo (backend + frontend) | One doc set at root preferred; `.mdc` globs may span both trees |
| User asks docs-only | Run Phase 1 (discover) + Phase 7 only; skip CI/deploy phases unless requested |

---

## Additional resources

- CI workflow patterns: [ci-patterns.md](ci-patterns.md)
- Manual checklist template: [checklist-template.md](checklist-template.md)
- Database tables template: [database-tables-template.md](database-tables-template.md)
- Environment variables template: [environment-variables-template.md](environment-variables-template.md)
- Feature rule template: [feature-doc-template.mdc](feature-doc-template.mdc)
