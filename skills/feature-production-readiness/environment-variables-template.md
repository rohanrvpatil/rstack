# Environment Variables

> Living reference for configuration used across the project. Update when a feature introduces or changes env vars.

**Last updated:** [YYYY-MM-DD] — [Feature name or change summary]

---

## How to use this file

- **New variable:** Add under the appropriate section (Required / Optional / Feature-specific).
- **Changed behavior:** Update purpose and default; note breaking changes.
- **Removed variable:** Move to [Deprecated](#deprecated) with removal date and migration note.

**Convention:** Names in `SCREAMING_SNAKE_CASE`. Never commit secret values — document purpose and where to obtain them.

---

## Required (application won't start without these)

| Variable | Purpose | Example / format | Used by |
|----------|---------|------------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://user:pass@host:5432/db` | Backend startup, migrations |
| `JWT_SECRET` | Signs auth tokens | Random 32+ char string | Auth middleware |

---

## Optional (sensible defaults or feature toggles)

| Variable | Purpose | Default | Used by |
|----------|---------|---------|---------|
| `LOG_LEVEL` | Logging verbosity | `info` | All services |
| `PORT` | HTTP listen port | `8000` / `3000` | Server entrypoint |

---

## Feature-specific — [Feature Name] — [YYYY-MM-DD]

Variables introduced or required by this feature.

| Variable | Purpose | Required | Default | Example | Used by |
|----------|---------|----------|---------|---------|---------|
| `FEATURE_API_KEY` | Authenticates outbound calls to [service] | Yes (prod) | — | `sk-...` | `[path/to/client.py]` |
| `FEATURE_ENABLED` | Kill switch for rollout | No | `false` | `true` | `[path/to/handler.ts]` |
| `FEATURE_WEBHOOK_URL` | Callback URL for async events | Staging/prod only | — | `https://api.example.com/webhooks/feature` | `[path/to/webhook.py]` |

### Local development

```bash
# .env.example snippet — copy to .env and fill in
FEATURE_API_KEY=your-dev-key
FEATURE_ENABLED=true
```

### CI / GitHub Actions

| Secret name | Maps to env | Notes |
|-------------|-------------|-------|
| `FEATURE_API_KEY` | `FEATURE_API_KEY` | Add in repo Secrets → Actions |

### Production / hosting platform

- [ ] Set on staging: [platform path, e.g. Render → Environment]
- [ ] Set on production: [platform path]
- [ ] Documented in `PRODUCTION_CHECKLIST.md`

---

## Deprecated

| Variable | Deprecated | Removed | Replacement | Notes |
|----------|------------|---------|-------------|-------|
| — | — | — | — | — |
