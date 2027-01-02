---
name: ky-audit
description: Use when implementing, modifying, refactoring, reviewing, or auditing any code, feature, bugfix, CLI, API, pipeline, infrastructure, UI, web page, or user-facing copy before declaring work complete.
license: GPL-3.0
compatibility: Universal — Agent Skills Open Standard (Claude Code, Antigravity, Codex, Cursor, Gemini CLI, OpenCode, Windsurf, GitHub Copilot, Cline, Roo Code)
metadata:
  version: "1.2.0"
  category: discipline
  triggers: audit, verification, e2e, done, ready, refactor, clean code, dead code, unused, prune, bugfix, architecture, monorepo, microservices, boundary, ipc, ffi, comments, ui, frontend, landing page, copywriting, anti-slop
---

# Universal Strict Audit, Architecture & Anti-Slop Contract (`ky-audit`)

**Violating the letter of these rules is violating the spirit of these rules.** Never close a task with *"Fixed and done"* or claim pass from static checks alone.

## Layer Routing (Token-Saving Progressive Disclosure)

| Layer | Scope | When to Load / Apply | Reference |
|---|---|---|---|
| **Layer 1** | Architecture Mapping, E2E Audit, Bug-Fix Loop & Build Gate | **ALWAYS ACTIVE** on every programming task | [layer-1-e2e-audit.md](references/layer-1-e2e-audit.md) |
| **Layer 2** | Clean Code, Boundary-Safe Pruning & Comment Hygiene | **ACTIVE ON CODE EDITS** in any language | [layer-2-clean-code-hygiene.md](references/layer-2-clean-code-hygiene.md) |
| **Layer 3** | Anti-Slop UI, Web & Copy Filter | **CONDITIONAL** — load *only* when UI, web pages, or user-facing copy are touched | [layer-3-ui-antislop.md](references/layer-3-ui-antislop.md) |
| **Gate** | Mandatory Final Delivery Report | **ALWAYS REQUIRED** before final response | [delivery-report-template.md](references/delivery-report-template.md) |

> **Strict Skip Rule:** For pure backend, CLI, data/ML, infrastructure, or test-only tasks, **DO NOT load or apply `references/layer-3-ui-antislop.md`**.

---

## LAYER 1: Architecture Mapping, E2E Audit & Build Gate (Always Active)

1. **Pre-Flight Architecture Mapping (Before Any Edit):** Inspect the entire repository first to map its architecture & topology (monorepos, microservices, monoliths, layered/clean/hexagonal, MVC/MVVM, event-driven flows, CLI/libraries, cross-language IPC/FFI bridges), tech stack, conventions, entry points, build systems, package managers, configuration files, and architectural boundaries.
2. **Full-Stack Verification & Build Gate:** Run **all** relevant checks for the detected stack (`typecheck`, `lint`, `unit`/`integration`/`e2e` tests, and `full build`). **STRICTLY PROHIBITED** from declaring "done" from static checks, builds, or happy-path mocks alone.
3. **Behavior Preservation & Iterative Bug-Fix Loop (`Audit -> Fix -> Re-Audit`):**
   - Identify and fix bugs without altering existing behavior or public contracts (zero regressions).
   - **Re-run all detected-stack checks from the beginning** after fixes (never only the edited slice).
   - Iterate until **all checks pass with zero known issues remaining**.
4. **4-Dimension Matrix, Runtime Gate & Grep Sync:** Cover primary, custom/legacy, edge/boundary, and real project-type execution ([layer-1-e2e-audit.md](references/layer-1-e2e-audit.md)); enforce `0` crashes, `0` unexpected `stderr`/console errors, and `0` unexpected failure statuses; run repo-wide `grep` after any schema/API/flag/config/symbol/file change.

### Anti-Rationalization & Red Flags

| Excuse | Reality |
|---|---|
| "I'll just edit the file without mapping the repo" | Blind edits violate architectural boundaries and miss IPC/FFI/DI entry points. |
| "`tsc` / `go build` / `vite build` passed" | Build proves syntax/types, not runtime behavior. Run full detected-stack tests. |
| "I only refactored / deleted unused code" | Pruning breaks dynamic imports, reflection, DI, routing, CI, or IPC/FFI. Re-verify all. |
| "I'll skip re-running unrelated checks" | Iterate full verification until zero known issues remain. |

**Red Flags — STOP and Re-Audit:** editing before mapping architecture, skipping edge/error cases, ignoring `stderr`/console errors, or declaring done without full build + test evidence.

---

## LAYER 2: Clean Code, Boundary-Safe Pruning & Comment Hygiene (Active on Code Edits)

- **Boundary-Respecting Clean Code:** Refactor using clean code principles while **strictly respecting existing architectural boundaries and design patterns**. Remove unnecessary complexity, deep nesting, over-abstraction, and duplication without altering behavior.
- **8-Vector Dead-Asset Pruning Gate:** Remove dead code, unused imports/symbols, unused files, obsolete folders, and unused dependencies **only after** verifying zero references across: (1) static imports, (2) dynamic imports, (3) reflection, (4) dependency injection, (5) routing tables, (6) build scripts, (7) CI/CD workflows, and (8) cross-language bridges (IPC/FFI). Re-run full Layer 1 verification after pruning.
- **Code Comment Hygiene:** Remove AI-slop comments (decorative `====` banners, obvious restatements, step narration, empty labels, vague TODOs, signature echoes, emojis, `} // end if`, multi-line essays). Preserve concise (1–2 line) *why* comments. During a dedicated comment-cleanup pass, *only* modify comments.

Full rules & safety checklist: [layer-2-clean-code-hygiene.md](references/layer-2-clean-code-hygiene.md).

---

## LAYER 3: Anti-Slop UI, Web & Copy Filter (Conditional)

If and only if the task generates, edits, or reviews UI, web pages, or user-facing copy:
1. **Load [references/layer-3-ui-antislop.md](references/layer-3-ui-antislop.md) immediately.**
2. **Resolve Usage Mode first** (`DURING` execution vs `AFTER` audit) if not already specified in the session.
3. Enforce Craftsmanship Standards (`C-1`–`C-5`), all rules (`R-01`–`R-40`), and the Liveliness Toolkit (`ENERGY / RHYTHM / MOTION` + Design Read).

---

## Mandatory Final Delivery Gate

Never close with a bare completion claim. Report using [references/delivery-report-template.md](references/delivery-report-template.md):
- **Detected Architecture:** Topology, tech stack, entry points, build/package tools, and boundaries.
- **Layer 1 & 2:** Summary of refactors, removed items, fixed bugs, behavior-preservation confirmation, final build & test results (`typecheck`, `lint`, `unit/integration/e2e`, `full build`), and comment hygiene confirmation.
- **Layer 3 (Only when UI/web/copy touched):** Declared Design Read & dials + PASS/FAIL evidence (including R-35 click-through verification).
