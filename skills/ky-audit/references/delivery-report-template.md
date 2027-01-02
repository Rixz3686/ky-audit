---
description: Mandatory Final Delivery Gate & Report templates for Detected Architecture, Refactors, Removed Items, Fixed Bugs, Build/Test Results, and Layer 3 UI Gate.
metadata:
  tags: [delivery, report, architecture, audit, build, pruning, gate, template]
---

# Mandatory Final Delivery Gate & Report

Never close a task with a bare claim like *"Fixed and done."* If any check fails, fix the root cause and re-run all detected-stack checks before delivering.

## Template (Include All Applicable Layers)

### 1. Detected Architecture & Layer 1/2 Audit Report (Always Required)
```markdown
## Audit Report
- **Detected Architecture:**
  - Topology & Pattern: `<e.g. monorepo / microservice / monolith / layered / hexagonal / MVC / event-driven / CLI>`
  - Tech Stack & Package/Build Tools: `<languages, frameworks, package manager, build system>`
  - Entry Points & Boundaries: `<entry points, IPC/FFI bridges, key config files, architectural boundaries>`
- **Summary of Refactors:** `<clean-code simplifications respecting architectural boundaries, or "none">`
- **Removed Items (8-Vector Verified):** `<dead code, unused files, folders, dependencies removed, or "none">`
- **Fixed Bugs:** `<root-cause fixes preserving existing behavior/contracts, or "none">`
- **Final Build & Test Results:**
  - Typecheck: `<cmd -> PASS / N/A>`
  - Lint: `<cmd -> PASS / N/A>`
  - Unit / Integration / E2E: `<cmd -> PASS (4-dimension coverage: primary, custom/legacy, edge/boundary, real execution)>`
  - Full Build: `<cmd -> PASS>`
  - Cross-layer grep sync: `<grep query -> 0 stale refs>`
  - Zero-Error Runtime Gate: `0` crashes, `0` unexpected `stderr`/console errors, `0` unexpected failure statuses (0 known issues remaining).
- **Comment Hygiene (if code edited):** Verified comments explain *why* (not *what*), 0 AI-slop banners/narration/emojis/vague TODOs, concise (1–2 lines max).
```

### 2. Layer 3 — Anti-Slop UI & Copy Gate (Only When UI/Web/Copy Was Touched)
```markdown
- **Design Read:** `Reading this as: <page kind> for <audience>, in a <visual language> style, dial ENERGY <1-3> / RHYTHM <1-3> / MOTION <1-3>.`
- **Hard Gates:** PASS (`R-02` no em dashes, `R-03` mobile/44px, `R-17/18/36/38` real content, `R-24/26` controls, `R-25` contrast, `R-27` empty/loading/error, `R-32/39` keyboard/a11y, `R-34` themes, `R-40` perf)
- **R-35 Live Click-Through:**
  - `<element/route 1>` (desktop + mobile, light/dark): `<observed behavior>`
  - `<element/route 2>`: `<observed behavior>`
- **Purpose-Gate Reasons:** `<R-XX: one-line justification>`
- **Liveliness & Quality Locks:** PASS (`C-1`–`C-5`, `R-05/11/15/16/20/21/29/30/31`)
```
