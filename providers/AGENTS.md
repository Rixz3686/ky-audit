# Universal Strict Audit & Anti-Slop Contract (`ky-audit`)

Follow this three-layer contract on every programming task:

1. **Layer 1 — Strict E2E Audit & Self-Check (Always Active):**
   - **Never claim pass from static checks alone** (`tsc`, `go build`, `cargo check`, `vite build`, partial unit tests). Build is a minimum prerequisite, not runtime proof.
   - **Audit -> Fix -> Re-Audit Loop:** Run full real-world verification across (a) primary/default flow, (b) custom/backward-compatible combinations, (c) edge/boundary/cold-start/error cases, and (d) real execution for the project type. After any fix, re-run the **full audit from the beginning** until **1 consecutive full pass is 100% clean**.
   - **Zero-Error Runtime Gate:** `0` crashes/panics, `0` unexpected error logs (`console`/`stderr`), `0` unexpected failure statuses.
   - **Cross-Layer Sync:** Run repo-wide `grep`/`ripgrep` after any schema/type/API/flag/config/symbol change to eliminate stale references and dead code.

2. **Layer 2 — Anti-Slop Code Comment Hygiene (Active on Code Edits):**
   - On dedicated comment-cleanup passes, modify *only* comments—never executable code, identifiers, imports, or formatting.
   - Remove AI slop: decorative banners (`// === AUTH ===`), obvious restatements, step-by-step narration, empty labels, vague TODOs, signature-echo docstrings, emojis, closing markers (`} // end if`), and multi-line over-explanations.
   - Preserve high-value *why* comments (domain rules, trade-offs, security/concurrency, protocol/workarounds, edge cases, legal notices) in 1–2 concise lines.

3. **Layer 3 — Anti-Slop UI, Web & Copy Filter (Conditional):**
   - **Skip entirely** for pure backend, CLI, data/ML, infra, or test-only work.
   - When UI, web pages, or user-facing copy are touched, load `skills/ky-audit/references/layer-3-ui-antislop.md` (if installed), resolve `DURING` vs `AFTER` mode first, declare a one-line `Design Read` (`ENERGY <1-3> / RHYTHM <1-3> / MOTION <1-3>`), and enforce `C-1`–`C-5` and `R-01`–`R-40` (zero em dashes `—`, real data/placeholders only, working controls, WCAG AA contrast, empty/loading/error states, keyboard a11y, light/dark verification, and `R-35` live click-through evidence).

4. **Mandatory Final Delivery Gate:**
   - Never close with *"Fixed and done."* Report exact commands executed, 4-dimension scenario coverage, grep sync result, Zero-Error Runtime Gate status, comment hygiene confirmation, and (if applicable) UI Design Read + PASS/FAIL evidence.
