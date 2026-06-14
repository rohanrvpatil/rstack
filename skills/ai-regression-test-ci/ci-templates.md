# CI Templates

Adapt to GitHub Actions, GitLab CI, or existing pipeline. **Deploy must `needs` test jobs.**

---

## Universal job order

```
lint → typecheck → test-unit → test-integration → test-smoke → test-e2e → build → deploy
```

Skip unused stages. Fail fast: cheap jobs first.

---

## GitHub Actions — Node + Playwright (full stack)

```yaml
name: CI

on:
  push:
  pull_request:

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck --if-present

  test-unit:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run test:unit

  test-integration:
    runs-on: ubuntu-latest
    needs: test-unit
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
      NODE_ENV: test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run test:integration

  test-smoke:
    runs-on: ubuntu-latest
    needs: test-integration
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run build --if-present
      - run: npm run start &
      - run: npx wait-on http://localhost:3000 --timeout 60000
      - run: npm run test:smoke
    env:
      E2E_BASE_URL: http://localhost:3000

  test-e2e:
    runs-on: ubuntu-latest
    needs: test-smoke
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npm run build --if-present
      - run: npm run start &
      - run: npx wait-on http://localhost:3000 --timeout 60000
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/

  deploy:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    needs: [lint, test-unit, test-integration, test-smoke, test-e2e]
    steps:
      - uses: actions/checkout@v4
      - run: echo "Deploy steps here — only after all tests pass"
```

Add `npm install -D wait-on` if using the smoke/e2e server wait pattern.

---

## GitHub Actions — Python (pytest + optional Playwright)

```yaml
name: CI

on:
  push:
  pull_request:

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt -r requirements-dev.txt
      - run: ruff check .
      - run: mypy . --ignore-missing-imports
        continue-on-error: true  # only if project uses mypy

  test-unit:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt -r requirements-dev.txt
      - run: pytest tests/unit -q --cov --cov-report=xml
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: pytest-unit-log
          path: pytest-report/

  test-integration:
    runs-on: ubuntu-latest
    needs: test-unit
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
      redis:
        image: redis:7
        ports:
          - 6379:6379
    env:
      DATABASE_URL: postgresql://postgres:postgres@localhost:5432/postgres
      REDIS_URL: redis://localhost:6379
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt -r requirements-dev.txt
      - run: pytest tests/integration -q

  test-smoke:
    runs-on: ubuntu-latest
    needs: test-integration
    env:
      DATABASE_URL: postgresql://postgres:postgres@localhost:5432/postgres
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt -r requirements-dev.txt
      - run: uvicorn app.main:app --host 0.0.0.0 --port 8000 &
      - run: pip install wait-for-it && wait-for-it localhost:8000 -t 60
      - run: pytest tests/smoke -q

  deploy:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    needs: [lint, test-unit, test-integration, test-smoke]
    steps:
      - uses: actions/checkout@v4
      - run: echo "Deploy only after tests pass"
```

---

## Gating an existing deploy-only workflow

If the project only has deploy today, **add** a `test` job and change deploy:

```yaml
# Before (bad):
jobs:
  deploy:
    runs-on: self-hosted
    steps:
      - run: docker compose up --build -d

# After (good):
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # ... install + pytest or npm test:ci

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: self-hosted
    steps:
      - run: docker compose up --build -d
```

---

## Monorepo matrix

```yaml
jobs:
  test:
    strategy:
      matrix:
        package: [frontend, backend]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Test ${{ matrix.package }}
        working-directory: ${{ matrix.package }}
        run: npm run test:ci  # or pytest, etc.
```

---

## Post-deploy smoke (optional)

Only when `STAGING_URL` secret exists:

```yaml
post-deploy-smoke:
  needs: deploy
  if: github.ref == 'refs/heads/main'
  runs-on: ubuntu-latest
  steps:
    - run: curl -sf "${{ secrets.STAGING_URL }}/health"
    - run: npx playwright test e2e/smoke --config=playwright.config.ts
    env:
      E2E_BASE_URL: ${{ secrets.STAGING_URL }}
      E2E_TEST_EMAIL: ${{ secrets.E2E_TEST_EMAIL }}
      E2E_TEST_PASSWORD: ${{ secrets.E2E_TEST_PASSWORD }}
```

---

## CI secrets checklist

Document for the user when tests need credentials:

| Secret | Used by |
|--------|---------|
| `DATABASE_URL` | Integration tests (or use CI service container) |
| `E2E_BASE_URL` | Playwright |
| `E2E_TEST_EMAIL` / `E2E_TEST_PASSWORD` | Login E2E |
| `STAGING_URL` | Post-deploy smoke |

Never hardcode secrets in tests or workflows.
