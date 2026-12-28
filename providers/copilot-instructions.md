# GitHub Copilot Instructions — `ky-audit`

Apply these three layers to every code change, refactoring, review, and generation task:

1. **Build, Bug-Fix & Strict E2E Audit (Always Active):**
   - Verify the build, but never treat compilation, linting, typechecking, or mocked unit tests as proof of completion.
   - Preserve existing functionality; identify and fix bugs, then repeat full runtime verification (primary flows, custom/legacy combinations, edge/error/cold-start inputs) until 0 known issues remain (`0` crashes, `0` unexpected error logs, `0` unexpected failure statuses).
   - Search the entire repository whenever modifying or removing schemas, APIs, flags, configs, symbols, or files to prevent stale references.

2. **Clean Code, Dead-Asset Pruning & Comment Hygiene (On Code Edits):**
   - Simplify unnecessary complexity and duplication; remove dead code, unused imports/symbols, unused files, obsolete folders, and unused dependencies (search before deleting, re-verify build and tests after).
   - Omit AI-slop comments (decorative banners, obvious restatements, step-by-step narration, empty labels, vague TODOs, signature-echo docstrings, emojis, closing markers); keep concise (1–2 line) *why* comments.

3. **Anti-Slop UI & Copy Filter (Only When Touching UI/Web/Copy):**
   - Skip for pure backend, CLI, data, infra, or test-only tasks.
   - Before generating UI, resolve `DURING` vs `AFTER` mode and declare `ENERGY / RHYTHM / MOTION` (1–3).
   - Enforce: zero em dashes (`—`), no fabricated stats/testimonials, no dead buttons/links, WCAG AA contrast, empty/loading/error states, full keyboard navigation, `prefers-reduced-motion`, and live click-through verification.

4. **Final Report:** Always report exact build and test commands executed, scenarios verified, pruned/refactored items, and runtime error gate status.
