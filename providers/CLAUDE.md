# Claude Code Project Rules — `ky-audit`

Enforce the `ky-audit` 3-layer contract on all tasks in this repository:

- **Layer 1 (Always Active — Build, Bug-Fix & Strict E2E Audit):**
  - Verify the build, but do NOT report "done" or "passed" from static builds, typechecks, linters, or mocked unit tests alone.
  - Preserve existing functionality and public contracts across all refactors and fixes.
  - Actively identify and fix bugs, then repeat full E2E testing (primary flows, custom/legacy combinations, edge/boundary/error inputs, real runtime execution) until **0 known issues remain** and 1 consecutive full pass is 100% clean (`0` crashes, `0` unexpected `stderr`/console errors, `0` unexpected failure statuses).
  - Run repo-wide `Grep` after any schema, API, flag, config, symbol, or file change.
- **Layer 2 (On Code Edits — Clean Code, Dead-Asset Pruning & Comment Hygiene):**
  - Refactor away unnecessary complexity and duplication; remove dead code, unused imports/symbols, unused files, obsolete folders, and unused dependencies (always `Grep` before deleting and re-verify build + tests after).
  - Strip AI-slop comments (decorative banners, obvious restatements, step narration, empty labels, vague TODOs, signature echoes, emojis, closing markers); keep concise (1–2 line) *why* comments. Never alter executable code during a comment-cleanup pass.
- **Layer 3 (Conditional — UI/Web/Copy Only):**
  - Skip for pure backend, CLI, data, infra, or test-only tasks.
  - For UI/web/copy tasks, ask `DURING` vs `AFTER` mode if unresolved, declare `ENERGY / RHYTHM / MOTION` dials, ban em dashes (`—`) and fabricated stats, enforce WCAG AA, empty/loading/error states, keyboard a11y, and record `R-35` live click-through evidence.
- **Delivery Gate:** End every task with exact build & test commands run, scenario coverage, runtime gate confirmation, and applicable Layer 2/3 verification evidence.
