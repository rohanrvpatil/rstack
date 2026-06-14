---
name: dead-code-cleanup
description: >-
  Safely removes dead code, unused exports, orphaned files, unused features,
  and empty directories without breaking functionality. Works on frontend, backend,
  or monorepos in any language. Use when the user asks to clean up dead code,
  remove unused files, delete orphaned modules, prune empty folders, or reduce
  codebase bloat.
disable-model-invocation: true
---

# Dead Code Cleanup

Remove only what is provably unused. When in doubt, keep it or flag it for review.

## Quick start

Copy this tracker and update as you go:

```
Dead code cleanup:
- [ ] Phase 1: Baseline (tests + build pass)
- [ ] Phase 2: Inventory candidates
- [ ] Phase 3: Verify each candidate (no false positives)
- [ ] Phase 4: Remove in small batches
- [ ] Phase 5: Re-verify after each batch
- [ ] Phase 6: Remove empty directories
- [ ] Phase 7: Report what was removed and what was skipped
```

Work in **small batches** (one module, one feature slice, or a handful of files). Re-run verification after every batch.

---

## Phase 1: Baseline

Before deleting anything:

1. Identify stack, test runner, build command, and linter from project config (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.)
2. Run existing **tests** and **build/typecheck/lint**. All must pass.
3. If no tests exist, note that risk in the final report and prefer conservative removals only.

Do not proceed with deletions until baseline is green (or the user accepts the no-test risk).

---

## Phase 2: Inventory candidates

Find removal candidates in this order (safest → riskiest):

| Category | What to look for |
|----------|------------------|
| Unused exports | Functions, classes, components, types exported but never imported |
| Dead code inside files | Unreachable branches, commented-out blocks, unused private helpers |
| Orphan files | Source files with zero inbound references from entry points or public API |
| Unused features | Feature flags off everywhere, deprecated routes/pages, stale API handlers |
| Unused assets | Images, fonts, locale files, fixtures not referenced anywhere |
| Empty directories | Folders left behind after file removal |

Use project-appropriate static analysis when available — see [stack-tooling.md](stack-tooling.md). Always supplement tools with **reference search** (exact symbol name, file path, dynamic import strings).

---

## Phase 3: Verify (mandatory)

**Never delete on tool output alone.** For each candidate, confirm:

### Reference checks

- Search for **imports**, **require**, **dynamic import**, **string literals** (route paths, config keys, template names)
- Check **framework entry points**: routers, `pages/`, `app/`, `main`, `index`, plugin registration, DI containers, cron/CLI commands, test files, Storybook, docs
- Check **cross-repo / monorepo** references if applicable

### Do not remove without explicit user approval

- Public API surface (exported packages, OpenAPI paths, shared libs)
- Files referenced only in **config** (webpack, vite, docker, CI, terraform, i18n manifests)
- Code loaded via **reflection**, **plugins**, **runtime strings**, or **env-based switches**
- `deprecated` items still referenced externally
- Generated files, vendored code, migration history, license files

Classify each candidate:

- **Safe** — zero references, not in public API, not config-adjacent
- **Likely** — tool says unused but one ambiguous reference exists → remove dead branches only, or ask user
- **Skip** — any dynamic/runtime/config usage uncertainty

---

## Phase 4: Remove in small batches

For each batch:

1. Delete unused symbols inside files first (exports, helpers, imports)
2. Delete orphan files second
3. Remove feature slices (route + handler + tests + assets) as a unit
4. Clean up imports and re-export barrels affected by removals
5. Do **not** mix unrelated areas in one batch

After editing:

- Fix broken imports and type errors caused by the removal
- Remove now-unused dependencies only if nothing else imports them (verify with lockfile-aware search)

---

## Phase 5: Re-verify

After **every** batch, re-run:

1. Linter / formatter (if present)
2. Typecheck (if present)
3. Test suite (or targeted tests for touched areas)
4. Build (if present)

If anything fails, **revert the batch** or fix forward before the next batch. Never stack deletions on a broken baseline.

---

## Phase 6: Empty directories

Remove empty folders **last**, only after all file deletions in that subtree are verified:

```bash
# Unix — preview first
find . -type d -empty -not -path './.git/*' -not -path './node_modules/*'

# Windows PowerShell — preview first
Get-ChildItem -Recurse -Directory | Where-Object { (Get-ChildItem $_.FullName -Force | Measure-Object).Count -eq 0 }
```

Exclude `.git`, dependency dirs (`node_modules`, `.venv`, `vendor`), and build output (`.next`, `dist`, `build`, `__pycache__`).

---

## Phase 7: Report

Deliver a concise summary:

```markdown
## Dead code cleanup summary

### Baseline
- Tests: [pass/fail/none]
- Build/typecheck: [pass/fail/none]

### Removed
- [file/symbol] — evidence: [no references found via X]

### Skipped (needs review)
- [item] — reason: [dynamic import / public API / config reference]

### Empty directories removed
- [count]

### Suggested follow-ups
- [optional: add tests, run dep audit, schedule deeper pass]
```

---

## Safety rules (non-negotiable)

1. **Evidence before deletion** — every removal needs a stated reason
2. **Small batches** — easier to bisect failures
3. **Tests are the guardrail** — no tests means slower, smaller removals
4. **Prefer internal dead code over deleting whole modules** when unsure
5. **Never delete secrets, migrations, licenses, or user data paths**
6. **Do not commit** unless the user explicitly asks

---

## Additional resources

- Stack-specific analyzers and commands: [stack-tooling.md](stack-tooling.md)
