---
description: Mandatory Final Delivery Gate & Report templates for Layer 1, Layer 2, and Layer 3 evidence.
metadata:
  tags: [delivery, report, audit, build, pruning, gate, template]
---

# Mandatory Final Delivery Gate & Report

Never close a task with a bare claim like *"Fixed and done."* If any check fails, fix the root cause and re-run the build and full audit before delivering.

## Template (Include All Applicable Layers)

### 1. Layer 1 — Build, Bug-Fix & Strict E2E Audit Evidence (Always Required)
```markdown
## Audit Report
- **Build Verification:** `<exact build command> -> PASS`
- **Commands Executed:** `<exact test/CLI/API/E2E commands>`
- **Scenario Coverage:**
  - Primary/default flow: <result>
  - Custom/legacy combinations (behavior preservation): <result>
  - Edge/boundary cases & artifacts: <result>
  - Cross-layer grep sync: `<grep query> -> 0 stale refs`
- **Zero-Error Runtime Gate:** `0` crashes, `0` unexpected `stderr`/console errors, `0` unexpected failure statuses on the final consecutive full pass (0 known issues remaining).
```

### 2. Layer 2 — Clean Code, Dead-Asset Pruning & Comment Hygiene (When Code Was Edited)
```markdown
- **Clean Code & Pruning:** <complexity/duplication simplified; dead code / unused files / folders / dependencies removed, or "none found"> — verified existing behavior preserved.
- **Comment Hygiene:** Verified comments explain *why* (not *what*), 0 AI-slop banners/narration/emojis/vague TODOs, concise (1–2 lines max).
```

### 3. Layer 3 — Anti-Slop UI & Copy Gate (Only When UI/Web/Copy Was Touched)
```markdown
- **Design Read:** `Reading this as: <page kind> for <audience>, in a <visual language> style, dial ENERGY <1-3> / RHYTHM <1-3> / MOTION <1-3>.`
- **Hard Gates:** PASS (`R-02` no em dashes, `R-03` mobile/44px, `R-17/18/36/38` real content, `R-24/26` controls, `R-25` contrast, `R-27` empty/loading/error, `R-32/39` keyboard/a11y, `R-34` themes, `R-40` perf)
- **R-35 Live Click-Through:**
  - `<element/route 1>` (desktop + mobile, light/dark): `<observed behavior>`
  - `<element/route 2>`: `<observed behavior>`
- **Purpose-Gate Reasons:** `<R-XX: one-line justification>`
- **Liveliness & Quality Locks:** PASS (`C-1`–`C-5`, `R-05/11/15/16/20/21/29/30/31`)
```
