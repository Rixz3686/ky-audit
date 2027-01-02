# Universal Strict Audit, Architecture & Anti-Slop Contract (`ky-audit`)

Follow this three-layer contract on every programming task:

1. **Layer 1 — Pre-Flight Architecture Mapping, Bug-Fix Loop & Full-Stack Gate (Always Active):**
   - **Map First (Before Any Edit):** Inspect the entire repository to map architecture/topology (monorepos, microservices, monoliths, layered/clean/hexagonal, MVC/MVVM, event-driven, CLI/libraries, IPC/FFI bridges), tech stack, conventions, entry points, build systems, package managers, configs, and architectural boundaries.
   - **Full-Stack Verification:** Run **all** relevant checks for the detected stack (`typecheck`, `lint`, `unit`/`integration`/`e2e` tests, `full build`). Never claim pass from static checks or happy-path mocks alone.
   - **Behavior Preservation & Iterative Bug-Fix Loop:** Identify and fix bugs without altering existing behavior or public contracts; repeat full verification across primary, custom/legacy, edge/boundary, and real runtime flows until **0 known issues remain** (`0` crashes, `0` unexpected `stderr`/console errors, `0` unexpected failure statuses).

2. **Layer 2 — Boundary-Respecting Clean Code, 8-Vector Pruning & Comment Hygiene (Active on Code Edits):**
   - **Clean Code & Pruning:** Refactor while **strictly respecting existing architectural boundaries and design patterns**. Remove unnecessary complexity, dead code, unused imports/symbols, unused files, obsolete folders, and unused dependencies **only after** verifying zero references across: static imports, dynamic imports, reflection, DI, routing tables, build scripts, CI/CD workflows, and IPC/FFI bridges. Re-run Layer 1 checks after pruning.
   - **Comment Hygiene:** Remove AI slop (decorative banners, obvious restatements, step narration, empty labels, vague TODOs, signature echoes, emojis, closing markers). Preserve concise (1–2 line) *why* comments. On dedicated comment-cleanup passes, modify *only* comments.

3. **Layer 3 — Anti-Slop UI, Web & Copy Filter (Conditional):**
   - **Skip entirely** for pure backend, CLI, data/ML, infra, or test-only work.
   - When UI, web pages, or user-facing copy are touched, load `skills/ky-audit/references/layer-3-ui-antislop.md` (if installed), resolve `DURING` vs `AFTER` mode first, declare `Design Read` (`ENERGY <1-3> / RHYTHM <1-3> / MOTION <1-3>`), and enforce `C-1`–`C-5` and `R-01`–`R-40`.

4. **Mandatory Final Delivery Gate:**
   - Report: **Detected Architecture**, **Summary of Refactors**, **Removed Items**, **Fixed Bugs**, **Final Build & Test Results** (`typecheck`, `lint`, `unit/integration/e2e`, `full build`, `0` runtime errors), comment hygiene confirmation, and (if applicable) UI Design Read + PASS/FAIL evidence.
