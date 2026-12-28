---
name: ky-audit
description: Use when implementing, modifying, refactoring, reviewing, or auditing any code, feature, bugfix, CLI, API, pipeline, infrastructure, UI, web page, or user-facing copy before declaring work complete.
license: GPL-3.0
compatibility: Universal — Agent Skills Open Standard (Claude Code, Antigravity, Codex, Cursor, Gemini CLI, OpenCode, Windsurf, GitHub Copilot, Cline, Roo Code)
metadata:
  version: "1.1.0"
  category: discipline
  triggers: audit, verification, e2e, done, ready, refactor, clean code, dead code, unused, prune, bugfix, comments, ui, frontend, landing page, copywriting, anti-slop
---

# Universal Strict Audit, Clean Code & Anti-Slop Contract (`ky-audit`)

**Violating the letter of these rules is violating the spirit of these rules.** Never close a task with *"Fixed and done"* or claim pass from static checks alone.

## Layer Routing (Token-Saving Progressive Disclosure)

| Layer | Scope | When to Load / Apply | Reference |
|---|---|---|---|
| **Layer 1** | Strict E2E Audit, Bug-Fix Loop & Build Verification | **ALWAYS ACTIVE** on every programming task | [layer-1-e2e-audit.md](references/layer-1-e2e-audit.md) |
| **Layer 2** | Clean Code, Dead-Asset Pruning & Comment Hygiene | **ACTIVE ON CODE EDITS** in any language | [layer-2-clean-code-hygiene.md](references/layer-2-clean-code-hygiene.md) |
| **Layer 3** | Anti-Slop UI, Web & Copy Filter | **CONDITIONAL** — load *only* when UI, web pages, or user-facing copy are touched | [layer-3-ui-antislop.md](references/layer-3-ui-antislop.md) |
| **Gate** | Mandatory Final Delivery Report | **ALWAYS REQUIRED** before final response | [delivery-report-template.md](references/delivery-report-template.md) |

> **Strict Skip Rule:** For pure backend, CLI, data/ML, infrastructure, or test-only tasks, **DO NOT load or apply `references/layer-3-ui-antislop.md`**.

---

## LAYER 1: Strict E2E Audit, Bug-Fix Loop & Build Verification (Always Active)

1. **Verify the Build (Prerequisite, Never Proof Alone):** Run and verify the project build (`tsc`, `go build`, `cargo build`, `vite build`, etc.), but **STRICTLY PROHIBITED** from declaring work "done", "all passed", or "ready" from static checks, linters, builds, or happy-path mocks alone.
2. **Preserve Existing Functionality:** Every refactor, cleanup, or bugfix must preserve existing behavior and public contracts (zero regressions).
3. **Iterative Bug-Fix & Audit Loop (`Audit -> Fix -> Re-Audit`):**
   - Actively identify and fix bugs/root causes (never patch symptoms or skip tests).
   - **Re-run the full verification suite from the beginning** after fixes (never only the edited slice).
   - Repeat testing until **zero known issues remain** and **one consecutive full pass is 100% clean**.
4. **4-Dimension Verification Matrix:** Cover (a) Primary/default flow, (b) Custom flows & backward-compatible combinations, (c) Edge cases & boundary conditions, and (d) Real execution for the project type ([layer-1-e2e-audit.md](references/layer-1-e2e-audit.md)).
5. **Zero-Error Runtime Gate & Exhaustive Grep:** `0` crashes/panics, `0` unexpected `stderr`/console errors, `0` unexpected failure statuses; run repo-wide `grep` after any schema, API, flag, config, or symbol change.

### Anti-Rationalization & Red Flags

| Excuse | Reality |
|---|---|
| "`tsc` / `go build` / `vite build` passed" | Build proves syntax/types, not runtime behavior. Run E2E. |
| "I only refactored / deleted unused code" | Pruning and refactors break dynamic imports or contracts. Re-verify build + E2E. |
| "The unit test mocks cover this" | Mocks hide integration, schema, and runtime failures. Execute real flows. |
| "I'll skip re-running unrelated checks" | Repeat full testing until zero known issues remain. |

**Red Flags — STOP and Re-Audit:** claiming "should work", skipping edge/error cases, leaving `stderr`/console errors uninvestigated, or declaring done without build + runtime command evidence.

---

## LAYER 2: Clean Code, Dead-Asset Pruning & Comment Hygiene (Active on Code Edits)

- **Clean Code Refactoring:** Remove unnecessary complexity, deep nesting, over-abstraction, and duplicated logic; favor small, clear, single-purpose units while preserving existing behavior.
- **Dead-Asset Pruning (Behavior-Preservation Gate):** Identify and remove dead code, unused imports/variables/functions, unused files, obsolete/empty folders, and unused dependencies. **Before deleting** any file/folder/dependency, run repo-wide `grep` (code, configs, scripts, dynamic imports, entrypoints); **after deleting**, re-verify the build and full Layer 1 suite.
- **Code Comment Hygiene:** Remove AI-slop comments (decorative `====` banners, obvious restatements, step narration, empty labels, vague TODOs, signature echoes, emojis, `} // end if`, multi-line essays). Preserve concise (1–2 line) *why* comments (domain rules, trade-offs, security, workarounds, edge cases). During a dedicated comment-cleanup pass, *only* modify comments—never executable code.

Full rules & safety checklist: [layer-2-clean-code-hygiene.md](references/layer-2-clean-code-hygiene.md).

---

## LAYER 3: Anti-Slop UI, Web & Copy Filter (Conditional)

If and only if the task generates, edits, or reviews UI, web pages, or user-facing copy:
1. **Load [references/layer-3-ui-antislop.md](references/layer-3-ui-antislop.md) immediately.**
2. **Resolve Usage Mode first** (`DURING` execution vs `AFTER` audit) if not already specified in the session.
3. Enforce Craftsmanship Standards (`C-1`–`C-5`), all rules (`R-01`–`R-40`), and the Liveliness Toolkit (`ENERGY / RHYTHM / MOTION` + Design Read).

---

## Mandatory Final Delivery Gate

Never close with a bare completion claim. Include an evidence-backed report covering all applicable layers using [references/delivery-report-template.md](references/delivery-report-template.md):
- **Layer 1 (Always):** Exact build & E2E commands run, 4-dimension scenario coverage, grep sync check, behavior-preservation & Zero-Error Runtime Gate confirmation.
- **Layer 2 (When code edited):** Summary of clean-code refactoring, pruned dead code/files/folders/dependencies (if any), and comment hygiene confirmation.
- **Layer 3 (Only when UI/web/copy touched):** Declared Design Read & dials + PASS/FAIL evidence (including R-35 click-through verification).
