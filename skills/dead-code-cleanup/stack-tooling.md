# Stack Tooling Reference

Use these tools to **find candidates**. Always run Phase 3 verification from SKILL.md before deleting.

## JavaScript / TypeScript

| Tool | Purpose | Example |
|------|---------|---------|
| `tsc --noEmit` | Catch broken imports after removal | `npx tsc --noEmit` |
| ESLint unused rules | Unused vars/imports | `eslint .` with `@typescript-eslint/no-unused-vars` |
| `knip` | Unused files, exports, dependencies | `npx knip` |
| `ts-prune` | Unused exports | `npx ts-prune` |
| `depcheck` | Unused npm dependencies | `npx depcheck` |
| Framework build | Dead route detection | `next build`, `vite build` |

Search: import paths, lazy `import()`, route strings, `pages/` and `app/` file conventions.

## Python

| Tool | Purpose | Example |
|------|---------|---------|
| `ruff check --select F401,F841` | Unused imports / variables | `ruff check .` |
| `vulture` | Dead code | `vulture app/` |
| `pytest` | Regression guard | `pytest` |
| `mypy` / `pyright` | Type-level unused | project-specific |

Search: `__init__.py` re-exports, Celery tasks, FastAPI/Flask route decorators, `entry_points`, string-based imports.

## Go

| Tool | Purpose | Example |
|------|---------|---------|
| `go test ./...` | Regression guard | required after changes |
| `staticcheck` | Unused code hints | `staticcheck ./...` |
| `go mod tidy` | Unused modules (after safe removal) | run only after verification |

Search: blank imports, `init()` side effects, generated `*_gen.go`, build tags.

## Java / Kotlin

| Tool | Purpose | Example |
|------|---------|---------|
| IDE / `mvn` / `gradle` test | Regression guard | project test task |
| SpotBugs / IntelliJ inspections | Dead code hints | IDE-driven |

Search: Spring `@Component` scanning, reflection, XML/Java config beans, Android manifest entries.

## Ruby

| Tool | Purpose | Example |
|------|---------|---------|
| `rubocop` | Unused vars | `rubocop` |
| `debride` | Dead methods | `debride app/` |
| `rspec` / `minitest` | Regression guard | project test command |

Search: Rails routes, `autoload`, initializers, ActiveJob classes.

## Rust

| Tool | Purpose | Example |
|------|---------|---------|
| `cargo test` | Regression guard | required |
| `cargo clippy` | Unused warnings | `cargo clippy` |
| `cargo udeps` | Unused deps | optional, after verification |

Search: `mod` tree, `include!`, macro-generated code, feature flags in `Cargo.toml`.

## PHP

| Tool | Purpose | Example |
|------|---------|---------|
| PHPUnit | Regression guard | project test command |
| PHPStan / Psalm | Unused symbols | level-appropriate run |

Search: Laravel route files, service provider bindings, Blade `@include` strings.

## CSS / assets

Search for filename, class name, and CSS module hash across source and config. Check `public/`, bundler asset pipelines, and email templates.

## Monorepos

- Run analysis **per package**, not only at root
- Check workspace dependencies (`workspace:*`, path imports) before removing shared packages
- Verify CI jobs still reference valid paths after folder cleanup
