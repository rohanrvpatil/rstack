# AI Regression Coverage Categories

Use this reference in Phase 3 (audit) and Phases 5–8 (writing tests). **Include only categories relevant to the project.**

For each applicable category, ensure at least one test exists. Mark N/A for categories with no corresponding code.

---

## 1. Shared services and utility functions

**What breaks:** Refactors rename exports, change signatures, alter return shapes.

**Test targets:** Email/sync services, auth helpers, sort/filter utils, date/time utils, validators.

| Test type | What to assert |
|-----------|----------------|
| Unit | Input → output for happy + edge cases; mocks for I/O |
| Integration | Service called end-to-end with test DB or sandbox |

---

## 2. API response contracts

**What breaks:** Field renames, missing keys, type changes break frontend/clients.

**Test targets:** Every endpoint the UI or external clients consume.

| Test type | What to assert |
|-----------|----------------|
| Integration | JSON schema or snapshot of required keys and types |
| Smoke | Critical endpoints return expected top-level shape |
| E2E | UI renders without undefined-field crashes |

Assert error responses use consistent `{ error, message, code }` (or project convention).

---

## 3. Edge cases

**What breaks:** AI handles happy path only; null/empty/boundary inputs crash.

**Always test when relevant:**

- `null` / `undefined` / missing optional fields
- Empty arrays, empty strings
- Pagination: page 0, page 1, last page, beyond last page
- First item, last item, single item
- Zero values, duplicate values, max-length strings

| Test type | Priority |
|-----------|----------|
| Unit | All pure functions |
| Integration | Query params and request bodies |
| E2E | Empty state UI |

---

## 4. Authentication and authorization

**What breaks:** New routes skip auth; role checks removed; tenant isolation broken.

| Test type | What to assert |
|-----------|----------------|
| Integration | 401 without token; 403 wrong role; 200 correct role |
| Integration | User A cannot access User B's resources (org/workspace isolation) |
| E2E | Login, logout, protected route redirect |
| Smoke | Login endpoint returns token/session |

Test unauthenticated, wrong-role, and correct-role for every protected endpoint.

---

## 5. Database behavior

**What breaks:** Query regressions, missing joins, broken ordering, ignored soft deletes.

| Test type | What to assert |
|-----------|----------------|
| Integration | Seed data → query → expected rows and order |
| Integration | Soft-deleted records excluded |
| Integration | Transaction rollback on failure (count unchanged) |

Optional: query-count assertion for N+1 detection if ORM supports it.

---

## 6. State transitions and business logic

**What breaks:** Invalid status jumps, non-idempotent actions, broken sync/retry.

| Test type | What to assert |
|-----------|----------------|
| Unit | Valid/invalid state machine transitions |
| Integration | Approve/reject/hire flows end in correct status |
| Integration | Duplicate submit → idempotent (no double side effect) |
| Integration | Retry/replay safe for background jobs |

---

## 7. Data validation

**What breaks:** Validation removed or loosened; bad data persisted.

| Test type | What to assert |
|-----------|----------------|
| Unit | Validator rejects invalid email, URL, date, enum, range |
| Integration | 422/400 on invalid payload; required fields enforced |
| Integration | Max length, numeric min/max |

---

## 8. Error handling

**What breaks:** Exceptions bubble as 500; errors swallowed; wrong status codes.

| Test type | What to assert |
|-----------|----------------|
| Unit | Custom exceptions mapped correctly |
| Integration | 4xx for client errors, 5xx only for server faults |
| Integration | Error body has message; no stack trace in production mode |
| Integration | Failed write rolls back (DB count unchanged) |

---

## 9. Backward compatibility

**What breaks:** Old clients break on new deploy; migrations corrupt existing rows.

| Test type | What to assert |
|-----------|----------------|
| Integration | Legacy API version or deprecated fields still work |
| Integration | Fixture of old-format data still readable after migration |
| Smoke | Health + one legacy endpoint on each deploy |

---

## 10. Frontend integration

**What breaks:** UI crashes on new API shape; broken loading/empty/error states.

| Test type | What to assert |
|-----------|----------------|
| E2E | Page loads with valid API response |
| E2E | Loading spinner/skeleton visible during fetch |
| E2E | Empty state when list is `[]` |
| E2E | Error banner on 4xx/5xx |
| E2E | Form submit success and validation errors |

---

## 11. Concurrency and race conditions

**What breaks:** Double submit, lost updates, duplicate records.

| Test type | What to assert |
|-----------|----------------|
| Integration | Parallel identical POSTs → one resource or deduped |
| Integration | Optimistic lock conflict → 409 or retry prompt |
| Integration | Concurrent updates — last-write-wins or conflict per spec |

Skip if project has no concurrent write paths.

---

## 12. External integrations

**What breaks:** Changed API client code, missing timeouts, broken webhooks.

| Test type | What to assert |
|-----------|----------------|
| Unit | Client builds correct request; parses response (mocked HTTP) |
| Integration | Webhook signature validation; invalid sig rejected |
| Unit | Timeout and rate-limit retry logic (mocked) |

Never hit real third-party APIs in CI.

---

## 13. Caching

**What breaks:** Stale data after update; wrong cache keys; invalidation missed.

| Test type | What to assert |
|-----------|----------------|
| Integration | Write → read returns fresh data (not stale cache) |
| Unit | Cache key includes tenant/user/version as required |

Skip if project has no cache layer.

---

## 14. Performance regressions

**What breaks:** N+1 queries, unbounded lists, huge payloads.

| Test type | What to assert |
|-----------|----------------|
| Integration | List endpoint respects pagination limit |
| Integration | Response size under threshold for list endpoints |
| Optional | Query count budget for hot paths |

Keep perf tests lightweight in CI; mark slow ones optional.

---

## 15. Configuration and environment differences

**What breaks:** Missing env var crashes startup; dev-only flags in prod.

| Test type | What to assert |
|-----------|----------------|
| Unit | Config loader fails fast with clear message on missing required var |
| Integration | Feature flag off → feature hidden/disabled |
| Smoke | App starts with minimal test env |

---

## 16. Serialization and data transformation

**What breaks:** Timezone bugs, float precision, enum mapping, field rename in serializer.

| Test type | What to assert |
|-----------|----------------|
| Unit | Date UTC ↔ local; ISO format stable |
| Unit | Enum serializes to stable string values |
| Integration | Round-trip: DB → API JSON → matches contract |

---

## 17. Input/output boundaries

**What breaks:** Upload size limits, unicode corruption, import parse failures.

| Test type | What to assert |
|-----------|----------------|
| Integration | Oversized file rejected |
| Unit | Unicode/special chars preserved |
| Integration | Malformed CSV/JSON import → error, no partial corrupt state |

---

## 18. Regression-prone user workflows

**What breaks:** Multi-step flows break when one step changes.

**Minimum E2E/smoke flows (adapt to project):**

- Signup → verify → login
- Login → dashboard
- Create → update → delete (CRUD)
- Search → filter → sort
- Import → process → export

| Test type | Priority |
|-----------|----------|
| E2E | P0 — full happy path |
| Smoke | P0 — login + one CRUD read |
| Integration | P1 — each step's API in isolation |

---

## 19. Feature interactions

**What breaks:** New feature breaks old; combined filters wrong; flag interactions.

| Test type | What to assert |
|-----------|----------------|
| Integration | Multiple filters/sorts combined → correct result set |
| Integration | Feature A enabled + Feature B → no conflict |
| E2E | Existing flow still passes after new feature merged |

---

## 20. Observability

**What breaks:** Errors no longer logged; metrics dropped; monitoring blind.

| Test type | What to assert |
|-----------|----------------|
| Unit | Logger called on error path (spy/mock) |
| Integration | Health endpoint exposes dependency status |
| Optional | Trace/metric middleware still invoked |

Keep lightweight — assert side effects exist, not log content verbatim.

---

## Audit checklist template

Copy into the session when auditing:

```
Category coverage:
- [ ]  1. Shared services/utilities
- [ ]  2. API response contracts
- [ ]  3. Edge cases
- [ ]  4. Auth/authz
- [ ]  5. Database behavior
- [ ]  6. State transitions
- [ ]  7. Data validation
- [ ]  8. Error handling
- [ ]  9. Backward compatibility
- [ ] 10. Frontend integration
- [ ] 11. Concurrency
- [ ] 12. External integrations
- [ ] 13. Caching
- [ ] 14. Performance
- [ ] 15. Configuration/env
- [ ] 16. Serialization
- [ ] 17. I/O boundaries
- [ ] 18. User workflows
- [ ] 19. Feature interactions
- [ ] 20. Observability
```

Mark N/A with reason for skipped categories.
