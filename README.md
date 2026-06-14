# RStack

Cursor plugin: **ponytail** rule plus three dev-quality skills for any stack.

## Setup

```text
/add-plugin rstack
```

## Plugin entities

### ponytail

**Name:** ponytail  
**Type:** .mdc  
**Purpose:** Lazy senior dev mode — pick the simplest solution that works. Enforces YAGNI, stdlib-first, no unrequested abstractions, deletion over addition, and minimal code with intentional `ponytail:` comments where shortcuts have known ceilings.  
**When to use?:** Always active (`alwaysApply: true`). Applies to every agent session after the plugin is installed.

### ai-regression-test-ci

**Name:** ai-regression-test-ci  
**Type:** skill  
**Purpose:** Bootstraps regression test coverage (unit, integration, smoke, Playwright E2E) and a CI gate that runs before deploy. Installs missing test tooling and maps tests to 20 AI-regression categories.  
**When to use?:** When AI changes break other features, when adding test CI, setting up pytest/playwright, bootstrapping test coverage, or preventing regressions on login and critical flows. Invoke with `/ai-regression-test-ci`.

### feature-production-readiness

**Name:** feature-production-readiness  
**Type:** skill  
**Purpose:** Validates a newly built feature locally, fixes production gaps, wires CI (lint, typecheck, tests on every push), writes feature documentation, and outputs a manual deploy checklist.  
**When to use?:** After a feature is built, before merge or deploy, or when you need to make a feature production-ready, add CI tests, document a feature, or prepare a ship checklist. Invoke with `/feature-production-readiness`.

### dead-code-cleanup

**Name:** dead-code-cleanup  
**Type:** skill  
**Purpose:** Safely removes dead code, unused exports, orphaned files, unused features, and empty directories without breaking functionality. Works on frontend, backend, or monorepos in any language.  
**When to use?:** When you want to clean up dead code, remove unused files, delete orphaned modules, prune empty folders, or reduce codebase bloat. Invoke with `/dead-code-cleanup`.

## Acknowledgements

This project includes work based on Ponytail by Dietrich Gebert.

- Source: [https://github.com/DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
- License: MIT

