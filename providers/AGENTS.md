# Universal Strict Audit, Clean Code & Anti-Slop Contract (`ky-audit`)

Follow this three-layer contract on every programming task:

1. **Layer 1 — Strict E2E Audit, Bug-Fix Loop & Build Verification (Always Active):**
   - **Verify the build**, but **never claim pass from static checks alone** (`tsc`, `go build`, `cargo check`, `vite build`, partial unit tests). Build is a minimum prerequisite, not runtime proof.
   - **Preserve Existing Functionality:** Every refactor, cleanup, or bugfix must preserve existing behavior and public contracts (zero regressions).
   - **Audit -> Fix -> Re-Audit Loop:** Identify and fix bugs at the root cause, then repeat full testing across (a) primary/default flow, (b) custom/backward-compatible combinations, (c) edge/boundary/cold-start/error cases, and (d) real execution for the project type until **0 known issues remain** and **1 consecutive full pass is 100% clean**.
   - **Zero-Error Runtime Gate & Cross-Layer Sync:** `0` crashes/panics, `0` unexpected error logs (`console`/`stderr`), `0` unexpected failure statuses; run repo-wide `grep`/`ripgrep` after any schema/type/API/flag/config/symbol/file change.

2. **Layer 2 — Clean Code, Dead-Asset Pruning & Comment Hygiene (Active on Code Edits):**
   - **Clean Code & Pruning:** Simplify unnecessary complexity/duplication; remove dead code, unused imports/symbols, unused files, obsolete folders, and unused dependencies. Before deleting any file/folder/dep, run repo-wide `grep` (including configs, scripts, dynamic imports); after deleting, re-verify the build and full Layer 1 suite.
   - **Comment Hygiene:** Remove AI slop (decorative banners, obvious restatements, step-by-step narration, empty labels, vague TODOs, signature-echo docstrings, emojis, closing markers). Preserve concise (1–2 line) *why* comments. On dedicated comment-cleanup passes, modify *only* comments—never executable code.

3. **Layer 3 — Anti-Slop UI, Web & Copy Filter (Conditional):**
   - **Skip entirely** for pure backend, CLI, data/ML, infra, or test-only work.
   - When UI, web pages, or user-facing copy are touched, load `skills/ky-audit/references/layer-3-ui-antislop.md` (if installed), resolve `DURING` vs `AFTER` mode first, declare a one-line `Design Read` (`ENERGY <1-3> / RHYTHM <1-3> / MOTION <1-3>`), and enforce `C-1`–`C-5` and `R-01`–`R-40`.

4. **Mandatory Final Delivery Gate:**
   - Never close with *"Fixed and done."* Report exact build & E2E commands executed, 4-dimension scenario coverage, grep sync result, behavior-preservation & Zero-Error Runtime Gate status, clean-code/pruning & comment hygiene summary, and (if applicable) UI Design Read + PASS/FAIL evidence.
