# Stack Tooling — Install & Configure

Install only what the project lacks. Pin versions in lockfiles. Add dev dependencies, not production, unless the project convention differs.

---

## Detection quick reference

| File | Stack | Unit | E2E |
|------|-------|------|-----|
| `package.json` | Node/TS | vitest or jest | Playwright |
| `requirements.txt` / `pyproject.toml` | Python | pytest | Playwright (if UI) or httpx |
| `go.mod` | Go | `go test` | Playwright or chromedp |
| `Cargo.toml` | Rust | `cargo test` | Playwright (separate) |
| `Gemfile` | Ruby | rspec/minitest | Capybara/system specs |

Check existing config before installing: `pytest.ini`, `vitest.config.ts`, `jest.config.js`, `playwright.config.ts`.

---

## Node / TypeScript / JavaScript

### Detect missing tooling

```bash
# package.json scripts or devDependencies missing: vitest/jest, @playwright/test
grep -E '"vitest"|"jest"|"@playwright/test"' package.json
```

### Install (prefer vitest for Vite/modern; jest for existing CRA/Next without vitest)

**Vitest + Playwright:**

```bash
npm install -D vitest @vitest/coverage-v8
npm install -D @playwright/test
npx playwright install --with-deps
```

**Jest + Playwright (if project already uses Jest):**

```bash
npm install -D jest @types/jest ts-jest
npm install -D @playwright/test
npx playwright install --with-deps
```

### Add scripts to `package.json`

```json
{
  "scripts": {
    "test": "vitest run",
    "test:unit": "vitest run tests/unit",
    "test:integration": "vitest run tests/integration",
    "test:smoke": "vitest run tests/smoke",
    "test:e2e": "playwright test",
    "test:ci": "npm run test:unit && npm run test:integration && npm run test:smoke && npm run test:e2e"
  }
}
```

Replace `vitest` with `jest` if using Jest.

### Minimal `vitest.config.ts`

```typescript
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',
    include: ['tests/**/*.test.ts', 'src/**/*.test.ts'],
    coverage: { reporter: ['text', 'lcov'] },
  },
});
```

### Minimal `playwright.config.ts`

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  use: {
    baseURL: process.env.E2E_BASE_URL ?? 'http://localhost:3000',
    trace: 'on-first-retry',
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
  webServer: process.env.CI
    ? undefined
    : { command: 'npm run dev', url: 'http://localhost:3000', reuseExistingServer: true },
});
```

---

## Python

### Detect missing tooling

```bash
grep -E 'pytest|httpx|playwright' requirements*.txt pyproject.toml 2>/dev/null
```

### Install

```bash
pip install pytest pytest-asyncio pytest-cov httpx
# If UI E2E needed:
pip install playwright pytest-playwright
playwright install --with-deps
```

Add to `requirements-dev.txt` or `[project.optional-dependencies] dev` in `pyproject.toml`.

### Minimal `pytest.ini`

```ini
[pytest]
testpaths = tests
asyncio_mode = auto
markers =
    unit: fast unit tests
    integration: tests requiring services
    smoke: smoke tests
```

### Add scripts (Makefile or `pyproject.toml`)

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]

[project.scripts]
# or use Makefile targets:
# test-unit = pytest tests/unit -m unit
# test-integration = pytest tests/integration -m integration
```

**Makefile example:**

```makefile
test-unit:
	pytest tests/unit -q

test-integration:
	pytest tests/integration -q

test-smoke:
	pytest tests/smoke -q

test-ci: test-unit test-integration test-smoke
```

### FastAPI integration test pattern

```python
from httpx import ASGITransport, AsyncClient
from app.main import app

async def test_health():
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as client:
        response = await client.get("/health")
    assert response.status_code == 200
```

---

## Go

Go includes testing built-in. Add optional tools:

```bash
go install github.com/golang/mock/mockgen@latest  # if mocking needed
go install github.com/playwright-community/playwright-go/cmd/playwright@latest  # E2E only
```

Scripts via Makefile:

```makefile
test-unit:
	go test ./... -short

test-integration:
	go test ./tests/integration/... -tags=integration

test-ci: test-unit test-integration
```

---

## Rust

Built-in: `cargo test`. Add dev-deps in `Cargo.toml` as needed (`mockall`, `tokio-test`).

```bash
cargo test --lib          # unit
cargo test --test integration  # integration test binary
```

---

## Ruby (Rails)

```bash
bundle add rspec-rails --group "development, test"
bundle add capybara selenium-webdriver --group "test"
rails generate rspec:install
```

System specs cover E2E. Add `:smoke` tag for fast subset.

---

## Java / Kotlin

**Maven:** JUnit 5 + Mockito + Rest Assured (API) + Selenium/Playwright (E2E).

**Gradle:** `test` task for unit; separate `integrationTest` source set.

---

## Monorepo

Install per package. Root `package.json` scripts:

```json
{
  "scripts": {
    "test:ci": "npm run test:ci --workspaces --if-present"
  }
}
```

Or use Turborepo/Nx pipeline: `test` → `integration` → `e2e`.

---

## Shared test utilities to create

When bootstrapping from scratch, add minimal helpers:

| File | Purpose |
|------|---------|
| `tests/conftest.py` / `tests/setup.ts` | Fixtures, global mocks, test DB setup |
| `e2e/fixtures/auth.ts` | Playwright storageState for logged-in tests |
| `tests/factories/` | Test data builders |
| `.env.test` | Test env vars (never commit secrets) |
| `docker-compose.test.yml` | Postgres/Redis for integration CI |

---

## Verify install

Run after every install phase:

```bash
# Node
npx vitest --version || npx jest --version
npx playwright --version

# Python
pytest --version
python -c "import httpx; print('httpx ok')"

# Go/Rust
go test ./... -run=^$   # compile only
cargo test --no-run
```
