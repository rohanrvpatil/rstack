# CI Patterns

Stack-agnostic patterns. Copy the section that matches the project; adapt job names and commands.

## Universal job order

```yaml
# Pseudostructure — adapt to GitHub Actions, GitLab CI, etc.
stages:
  - lint
  - typecheck
  - test-unit
  - test-integration
  - build          # optional
  - deploy         # only on main/tags; only if tests passed
```

**Rule:** `deploy` and `docker compose up` for runtime never run before `test-unit` (and `test-integration` when present).

---

## GitHub Actions — Node / TypeScript

```yaml
name: CI

on:
  push:
  pull_request:

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck   # or: npx tsc --noEmit
      - run: npm test -- --ci --coverage

  integration:
    runs-on: ubuntu-latest
    needs: quality
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    env:
      DATABASE_URL: postgresql://postgres:postgres@localhost:5432/postgres
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run test:integration

  # Deploy job — example; gate on tests
  deploy:
    if: github.ref == 'refs/heads/main'
    needs: [quality, integration]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # tests already passed; safe to build/deploy here
      - run: npm run build
```

---

## GitHub Actions — Python

```yaml
name: CI

on:
  push:
  pull_request:

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt -r requirements-dev.txt
      - run: ruff check .
      - run: mypy .          # or pyright
      - run: pytest tests/unit -q

  integration:
    runs-on: ubuntu-latest
    needs: quality
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
    env:
      DATABASE_URL: postgresql://postgres:postgres@localhost:5432/postgres
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt -r requirements-dev.txt
      - run: pytest tests/integration -q
```

---

## Docker Compose — test-only profile

Use when integration tests need multiple services. **Do not** use full `docker compose up` for lint/typecheck.

```yaml
# docker-compose.test.yml — minimal services for tests only
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
```

CI step (inside integration job only):

```bash
docker compose -f docker-compose.test.yml up -d --wait
npm run test:integration   # or pytest tests/integration
docker compose -f docker-compose.test.yml down -v
```

---

## Post-deploy smoke job (optional)

Only add when `STAGING_URL` or `PRODUCTION_URL` secrets exist.

```yaml
smoke:
  if: github.ref == 'refs/heads/main'
  needs: deploy
  runs-on: ubuntu-latest
  steps:
    - run: |
        curl -sf "${{ secrets.STAGING_URL }}/health" || exit 1
        curl -sf "${{ secrets.STAGING_URL }}/api/new-endpoint" -o /dev/null -w "%{http_code}" | grep -q 200
```

For browser-level smoke tests, use the project's existing e2e runner (Playwright, Cypress) in a separate job that also `needs: deploy`.

---

## Detecting stack commands

| Signal | Lint | Typecheck | Unit test |
|--------|------|-----------|-----------|
| `package.json` scripts | `npm run lint` | `npm run typecheck` | `npm test` |
| `pyproject.toml` / `requirements-dev.txt` | `ruff check` | `mypy` / `pyright` | `pytest` |
| `go.mod` | `golangci-lint run` | `go vet` | `go test ./...` |
| `Cargo.toml` | `cargo clippy` | (via clippy) | `cargo test` |
| `Makefile` | `make lint` | `make typecheck` | `make test` |

Prefer Makefile or package.json script names when they exist over inventing new commands.
