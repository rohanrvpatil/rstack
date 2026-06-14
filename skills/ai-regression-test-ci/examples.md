# Test Examples

Minimal patterns to copy and adapt. Replace paths, types, and assertions with project-specific values.

---

## Python — unit test (shared utility)

```python
# tests/unit/test_sort_utils.py
import pytest
from app.utils.sort import sort_by_date


class TestSortByDate:
    def test_sorts_ascending(self):
        items = [{"date": "2024-02-01"}, {"date": "2024-01-01"}]
        result = sort_by_date(items, descending=False)
        assert result[0]["date"] == "2024-01-01"

    def test_handles_empty_list(self):
        assert sort_by_date([], descending=False) == []

    def test_handles_none_dates_last(self):
        items = [{"date": None}, {"date": "2024-01-01"}]
        result = sort_by_date(items, descending=False)
        assert result[-1]["date"] is None
```

---

## Python — integration test (API contract + auth)

```python
# tests/integration/test_users_api.py
import pytest
from httpx import ASGITransport, AsyncClient
from app.main import app


@pytest.fixture
async def client():
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
        yield c


@pytest.mark.asyncio
async def test_list_users_requires_auth(client):
    response = await client.get("/api/users")
    assert response.status_code == 401


@pytest.mark.asyncio
async def test_list_users_returns_expected_shape(client, auth_headers):
    response = await client.get("/api/users", headers=auth_headers)
    assert response.status_code == 200
    body = response.json()
    assert "items" in body
    assert "pagination" in body
    if body["items"]:
        user = body["items"][0]
        assert "id" in user
        assert "email" in user


@pytest.mark.asyncio
async def test_list_users_empty_page(client, auth_headers):
    response = await client.get("/api/users?page=9999", headers=auth_headers)
    assert response.status_code == 200
    assert response.json()["items"] == []
```

---

## Python — smoke test

```python
# tests/smoke/test_health.py
import os
import httpx

BASE_URL = os.environ.get("SMOKE_BASE_URL", "http://localhost:8000")


def test_health():
    response = httpx.get(f"{BASE_URL}/health", timeout=10)
    assert response.status_code == 200


def test_login_returns_token():
    response = httpx.post(
        f"{BASE_URL}/auth/login",
        json={"email": os.environ["SMOKE_EMAIL"], "password": os.environ["SMOKE_PASSWORD"]},
        timeout=10,
    )
    assert response.status_code == 200
    assert "access_token" in response.json() or "token" in response.json()
```

---

## TypeScript — unit test (Vitest)

```typescript
// tests/unit/validateEmail.test.ts
import { describe, it, expect } from 'vitest';
import { validateEmail } from '@/utils/validateEmail';

describe('validateEmail', () => {
  it('accepts valid email', () => {
    expect(validateEmail('user@example.com')).toBe(true);
  });

  it('rejects empty string', () => {
    expect(validateEmail('')).toBe(false);
  });

  it('rejects missing domain', () => {
    expect(validateEmail('user@')).toBe(false);
  });
});
```

---

## Playwright — login E2E

```typescript
// e2e/login.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Login', () => {
  test('successful login redirects to dashboard', async ({ page }) => {
    await page.goto('/login');
    await page.getByLabel('Email').fill(process.env.E2E_TEST_EMAIL!);
    await page.getByLabel('Password').fill(process.env.E2E_TEST_PASSWORD!);
    await page.getByRole('button', { name: 'Sign in' }).click();
    await expect(page).toHaveURL(/dashboard/);
  });

  test('invalid credentials show error', async ({ page }) => {
    await page.goto('/login');
    await page.getByLabel('Email').fill('wrong@example.com');
    await page.getByLabel('Password').fill('wrongpassword');
    await page.getByRole('button', { name: 'Sign in' }).click();
    await expect(page.getByRole('alert')).toBeVisible();
  });
});
```

---

## Playwright — authenticated fixture

```typescript
// e2e/fixtures/auth.ts
import { test as base } from '@playwright/test';

export const test = base.extend({
  authenticatedPage: async ({ page }, use) => {
    await page.goto('/login');
    await page.getByLabel('Email').fill(process.env.E2E_TEST_EMAIL!);
    await page.getByLabel('Password').fill(process.env.E2E_TEST_PASSWORD!);
    await page.getByRole('button', { name: 'Sign in' }).click();
    await page.waitForURL(/dashboard/);
    await use(page);
  },
});
```

---

## Playwright — empty and error states

```typescript
// e2e/states.spec.ts
import { test, expect } from '@playwright/test';
import { test as authTest } from './fixtures/auth';

authTest('shows empty state when no results', async ({ authenticatedPage: page }) => {
  await page.goto('/items?search=__no_match_xyz__');
  await expect(page.getByText(/no results/i)).toBeVisible();
});

authTest('shows error on server failure', async ({ authenticatedPage: page }) => {
  await page.route('**/api/items', (route) => route.fulfill({ status: 500 }));
  await page.goto('/items');
  await expect(page.getByText(/something went wrong/i)).toBeVisible();
});
```

---

## API contract assertion helper (any stack)

Use schema validation instead of brittle full snapshots:

```python
# Python + pydantic
from pydantic import BaseModel

class UserListResponse(BaseModel):
    items: list
    pagination: dict

def test_contract(response_json):
    UserListResponse.model_validate(response_json)
```

```typescript
// TypeScript + zod
import { z } from 'zod';

const UserListSchema = z.object({
  items: z.array(z.object({ id: z.string(), email: z.string().email() })),
  pagination: z.object({ page: z.number(), total: z.number() }),
});

expect(UserListSchema.safeParse(body).success).toBe(true);
```
