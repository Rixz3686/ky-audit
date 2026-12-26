# Claude Code Project Rules — `ky-audit`

Enforce the `ky-audit` 3-layer contract on all tasks in this repository:

- **Layer 1 (Always Active — Strict E2E Audit):**
  - Do NOT report "done" or "passed" from static builds, typechecks, linters, or mocked unit tests alone.
  - Execute real E2E verification covering primary flows, custom/legacy combinations, edge/boundary/error inputs, and real runtime execution.
  - Follow `Audit -> Fix -> Re-Audit`: after every fix, re-run the **entire** audit from the start until 1 consecutive full pass is 100% clean (`0` crashes, `0` unexpected `stderr`/console errors, `0` unexpected failure statuses).
  - Run a repo-wide `Grep` after any schema, API, flag, config, or symbol change to confirm zero stale references.
- **Layer 2 (On Code Edits — Comment Hygiene):**
  - Strip AI-slop comments (decorative banners, obvious restatements, step narration, empty labels, vague TODOs, signature echoes, emojis, closing markers).
  - Keep concise (1–2 line) comments explaining *why* (domain rules, trade-offs, security, workarounds, edge cases). Never alter executable code during a comment-cleanup pass.
- **Layer 3 (Conditional — UI/Web/Copy Only):**
  - Skip for pure backend, CLI, data, infra, or test-only tasks.
  - For UI/web/copy tasks, ask `DURING` vs `AFTER` mode if unresolved, declare `ENERGY / RHYTHM / MOTION` dials, ban em dashes (`—`) and fabricated stats, enforce WCAG AA, empty/loading/error states, keyboard a11y, and record `R-35` live click-through evidence.
- **Delivery Gate:** End every task with exact commands run, scenario coverage, runtime gate confirmation, and applicable Layer 2/3 verification evidence.
