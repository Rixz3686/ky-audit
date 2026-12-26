# GitHub Copilot Instructions — `ky-audit`

Apply these three layers to every code change, review, and generation task:

1. **Strict E2E Audit (Always Active):**
   - Never treat compilation, linting, typechecking, or mocked unit tests as proof of completion.
   - Verify real runtime behavior across primary flows, custom/legacy combinations, and edge/error/cold-start inputs.
   - After fixing any issue, re-run the full verification suite from the start until 1 consecutive full pass yields `0` crashes, `0` unexpected error logs, and `0` unexpected failure statuses.
   - Search the entire repository whenever modifying schemas, APIs, flags, configs, or symbols to prevent stale references.

2. **Code Comment Hygiene (On Code Edits):**
   - Omit AI-slop comments (decorative banners, obvious restatements, step-by-step narration, empty labels, vague TODOs, signature-echo docstrings, emojis, closing markers).
   - Keep only concise (1–2 line) comments explaining *why* (business rules, trade-offs, security, workarounds, edge cases).

3. **Anti-Slop UI & Copy Filter (Only When Touching UI/Web/Copy):**
   - Skip for pure backend, CLI, data, infra, or test-only tasks.
   - Before generating UI, resolve `DURING` vs `AFTER` mode and declare `ENERGY / RHYTHM / MOTION` (1–3).
   - Enforce: zero em dashes (`—`), no fabricated stats/testimonials, no dead buttons/links, WCAG AA contrast, empty/loading/error states, full keyboard navigation, `prefers-reduced-motion`, and live click-through verification.

4. **Final Report:** Always summarize exact commands executed, scenarios verified, and runtime error gate status.
