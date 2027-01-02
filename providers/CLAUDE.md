# Claude Code Project Rules — `ky-audit`

Enforce the `ky-audit` 3-layer contract on all tasks in this repository:

- **Layer 1 (Always Active — Architecture Mapping, Full-Stack Gate & Bug-Fix Loop):**
  - Before any edit, inspect the entire repo to map topology (monorepo, microservice, monolith, layered/clean/hexagonal, MVC/MVVM, event-driven, CLI/library, IPC/FFI bridges), tech stack, entry points, build/package tools, configs, and architectural boundaries.
  - Run all detected-stack checks (`typecheck`, `lint`, `unit`/`integration`/`e2e` tests, `full build`); never declare "done" from static checks or mocks alone.
  - Fix bugs without altering existing behavior or public contracts; repeat full verification until **0 known issues remain** (`0` crashes, `0` unexpected `stderr`/console errors, `0` unexpected failure statuses).
- **Layer 2 (On Code Edits — Boundary-Safe Clean Code, 8-Vector Pruning & Comment Hygiene):**
  - Refactor using clean code principles while strictly respecting mapped architectural boundaries and design patterns.
  - Remove dead code, unused files, folders, and dependencies **only after** `Grep` verifies zero references in static/dynamic imports, reflection, DI, routing tables, build scripts, CI/CD, and IPC/FFI; re-verify build + tests after.
  - Strip AI-slop comments; keep concise (1–2 line) *why* comments. Never alter executable code during a comment-cleanup pass.
- **Layer 3 (Conditional — UI/Web/Copy Only):**
  - Skip for pure backend, CLI, data, infra, or test-only tasks.
  - For UI/web/copy tasks, ask `DURING` vs `AFTER` mode if unresolved, declare `ENERGY / RHYTHM / MOTION` dials, ban em dashes (`—`) and fabricated stats, enforce WCAG AA, empty/loading/error states, keyboard a11y, and record `R-35` live click-through evidence.
- **Delivery Gate:** Report Detected Architecture, Summary of Refactors, Removed Items, Fixed Bugs, Final Build & Test Results, and applicable Layer 2/3 evidence.
