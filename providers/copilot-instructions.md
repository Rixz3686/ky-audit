# GitHub Copilot Instructions — `ky-audit`

Apply these three layers to every code change, refactoring, review, and generation task:

1. **Architecture Mapping, Full-Stack Gate & Bug-Fix Loop (Always Active):**
   - Before making changes, inspect the entire repository to map architecture/topology (monorepo, microservice, monolith, layered/clean/hexagonal, MVC/MVVM, event-driven, CLI/library, IPC/FFI), tech stack, entry points, build/package tools, configs, and boundaries.
   - Run all detected-stack checks (`typecheck`, `lint`, `unit`/`integration`/`e2e` tests, `full build`); never treat static checks or mocks as proof of completion.
   - Fix bugs without altering existing behavior or public contracts; repeat full verification until 0 known issues remain (`0` crashes, `0` unexpected error logs, `0` unexpected failure statuses).

2. **Boundary-Safe Clean Code, 8-Vector Pruning & Comment Hygiene (On Code Edits):**
   - Refactor using clean code principles while strictly respecting architectural boundaries and design patterns.
   - Remove dead code, unused files, folders, and dependencies only after verifying zero references in static/dynamic imports, reflection, DI, routing tables, build scripts, CI/CD, and IPC/FFI; re-verify build and tests after.
   - Omit AI-slop comments; keep concise (1–2 line) *why* comments.

3. **Anti-Slop UI & Copy Filter (Only When Touching UI/Web/Copy):**
   - Skip for pure backend, CLI, data, infra, or test-only tasks.
   - Before generating UI, resolve `DURING` vs `AFTER` mode and declare `ENERGY / RHYTHM / MOTION` (1–3).
   - Enforce: zero em dashes (`—`), no fabricated stats/testimonials, no dead buttons/links, WCAG AA contrast, empty/loading/error states, full keyboard navigation, `prefers-reduced-motion`, and live click-through verification.

4. **Final Report:** Always report Detected Architecture, Summary of Refactors, Removed Items, Fixed Bugs, and Final Build & Test Results.
