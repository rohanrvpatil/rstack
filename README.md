# RStack

Cursor plugin: **ponytail** (short-code rule) plus three dev-quality skills for any stack.

## Components

### Rules

| Rule | Description |
|:-----|:------------|
| `ponytail` | Lazy senior dev mode — minimum code, YAGNI, stdlib first (`alwaysApply: true`) |

### Skills

| Skill | Description |
|:------|:------------|
| `ai-regression-test-ci` | Bootstrap unit/integration/smoke/Playwright tests and CI gates before deploy |
| `feature-production-readiness` | Post-feature validation, CI wiring, docs, and manual deploy checklist |
| `dead-code-cleanup` | Safely remove unused code, exports, orphans, and empty directories |

### Commands

| Command | Skill |
|:--------|:------|
| `/ai-regression-test-ci` | `ai-regression-test-ci` |
| `/feature-production-readiness` | `feature-production-readiness` |
| `/dead-code-cleanup` | `dead-code-cleanup` |

## Install (Cursor marketplace)

After publishing:

```text
/add-plugin rstack
```

Or search **RStack** in the Cursor plugin marketplace.

## Install (local / GitHub — before marketplace publish)

### 1. Push repo to GitHub

```bash
cd D:\Rohan\Coding\Projects\rstack
git init
git add .
git commit -m "feat: initial rstack plugin"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USER/rstack.git
git push -u origin main
```

### 2. Register marketplace in Cursor Agent chat

```text
/plugin marketplace add YOUR_GITHUB_USER/rstack
```

### 3. Install plugin

```text
/add-plugin rstack
```

Or:

```text
/plugin install rstack@rstack-marketplace
```

## Publish to Cursor plugin marketplace

### Prerequisites

1. Public GitHub repo: `https://github.com/YOUR_GITHUB_USER/rstack`
2. Valid `.cursor-plugin/plugin.json` at repo root (included)
3. `README.md` and `LICENSE` (included)
4. Cursor account with plugin publishing access

### Steps

1. **Update metadata** in `.cursor-plugin/plugin.json`:
   - Replace `YOUR_GITHUB_USER` in `homepage` and `repository`
   - Set your real `author.email`

2. **Tag a release** (marketplaces often pin versions from tags):

```bash
git tag v1.0.0
git push origin v1.0.0
```

3. **Submit to Cursor marketplace** (pick the path that matches your Cursor version):

   - **In Cursor:** Settings → Plugins → **Publish plugin** (or **Submit to marketplace**)
   - **Or:** Open [https://cursor.com/plugins](https://cursor.com/plugins) and follow **Submit your plugin**
   - **Or:** Contact Cursor at `plugins@cursor.com` with:
     - Plugin name: `rstack`
     - GitHub repo URL
     - Short description and category (`developer-tools`)

4. **Wait for review.** Once approved, users install with:

```text
/add-plugin rstack
```

### After approval — update versions

1. Bump `version` in `.cursor-plugin/plugin.json` and `.claude-plugin/marketplace.json`
2. Commit, tag (`v1.0.1`), push tag
3. Marketplace usually picks up the new tag automatically; re-submit if required

## Local test without publishing

From any project, after step 2–3 in **Install (local)** above, verify:

- **Rules:** ponytail appears under plugin rules
- **Skills:** `/ai-regression-test-ci`, `/feature-production-readiness`, `/dead-code-cleanup` in the `/` menu

Reload Cursor (`Ctrl+Shift+P` → **Developer: Reload Window**) if skills do not appear immediately.

## License

MIT
