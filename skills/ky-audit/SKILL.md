---
name: ky-audit
description: Use when implementing, modifying, reviewing, or auditing any code, feature, bugfix, CLI, API, pipeline, infrastructure, UI, web page, or user-facing copy before declaring work complete.
license: GPL-3.0
compatibility: Universal — Agent Skills Open Standard (Claude Code, Antigravity, Codex, Cursor, Gemini CLI, OpenCode, Windsurf, GitHub Copilot, Cline, Roo Code)
metadata:
  version: "1.0.0"
  category: discipline
  triggers: audit, verification, e2e, done, ready, refactor, comments, ui, frontend, landing page, copywriting, anti-slop
---

# Universal Strict Audit & Anti-Slop Contract (`ky-audit`)

**Violating the letter of these rules is violating the spirit of these rules.** Never close a task with *"Fixed and done"* or claim pass from static checks alone.

## Layer Routing (Token-Saving Progressive Disclosure)

| Layer | Scope | When to Load / Apply | Reference |
|---|---|---|---|
| **Layer 1** | Strict E2E Audit & Self-Check | **ALWAYS ACTIVE** on every programming task | [layer-1-e2e-audit.md](references/layer-1-e2e-audit.md) |
| **Layer 2** | Anti-Slop Code Comment Hygiene | **ACTIVE ON CODE EDITS** in any language | [layer-2-comment-hygiene.md](references/layer-2-comment-hygiene.md) |
| **Layer 3** | Anti-Slop UI, Web & Copy Filter | **CONDITIONAL** — load *only* when UI, web pages, or user-facing copy are touched | [layer-3-ui-antislop.md](references/layer-3-ui-antislop.md) |
| **Gate** | Mandatory Final Delivery Report | **ALWAYS REQUIRED** before final response | [delivery-report-template.md](references/delivery-report-template.md) |

> **Strict Skip Rule:** For pure backend, CLI, data/ML, infrastructure, or test-only tasks, **DO NOT load or apply `references/layer-3-ui-antislop.md`**.

---

## LAYER 1: Strict E2E Audit & Self-Check (Always Active)

1. **No Static-Only Pass:** **STRICTLY PROHIBITED** from declaring work "done", "all passed", or "ready" solely because linters, typechecks, compilers, builds, or happy-path unit tests succeed (`tsc --noEmit`, `go build`, `cargo check`, partial `pytest`, `vite build`, `terraform validate`). Build = minimum prerequisite, never proof.
2. **Iterative Audit Loop (`Audit -> Fix -> Re-Audit`):**
   - Run the full real-world verification matrix relevant to the changes.
   - Fix root causes for every failure or critical warning (never patch symptoms or skip tests).
   - **Re-run the full audit from the beginning** after fixes (never only the edited slice).
   - Exit only after **one complete, consecutive full-audit pass is 100% clean**.
3. **4-Dimension Verification Matrix:** Cover (a) Primary/default flow, (b) Custom flows & backward-compatible combinations, (c) Edge cases & boundary conditions (empty/cold-start, large/extreme, invalid inputs, output artifacts), and (d) Real execution for the project type (see [layer-1-e2e-audit.md](references/layer-1-e2e-audit.md)).
4. **Zero-Error Runtime Gate:** `0` uncaught exceptions/panics/crashes, `0` unexpected error logs (`console`/`stderr`/runtime), and `0` unexpected failure statuses (non-zero exit codes, unexpected HTTP `4xx/5xx`, corrupted outputs).
5. **Cross-Layer Exhaustive Grep:** Whenever adding, renaming, modifying, or removing schemas, types, API contracts, flags, env vars, configs, or symbols, run a repo-wide `grep`/`ripgrep` to verify zero stale references, cross-layer mismatches, or dead code.

### Anti-Rationalization & Red Flags

| Excuse | Reality |
|---|---|
| "`tsc` / `go build` / `vite build` passed" | Compilation proves syntax/types, not runtime behavior. Run E2E. |
| "I only changed one small line" | Small edits break adjacent contracts. Re-run the full audit from start. |
| "The unit test mocks cover this" | Mocks hide integration, schema, and runtime failures. Execute real flows. |
| "I'll skip re-running unrelated checks" | Consecutive 100% clean full pass is mandatory before exit. |

**Red Flags — STOP and Re-Audit:** claiming "should work", skipping edge/error cases, leaving `stderr`/console errors uninvestigated, or declaring done without exact command output evidence.

---

## LAYER 2: Code Comment Hygiene (Active on Code Edits)

**Scope Guardrail:** During a dedicated comment-cleanup pass, *only* modify comments—never alter executable code, identifiers, imports, formatting, indentation, or control flow.

- **Remove / Rewrite AI Slop:** Decorative banner separators (`// ==== AUTH ====`), obvious restatements (`// Initialize count`), step-by-step workflow narration (`// Step 1: ...`), empty category labels (`// Helper function`), vague unactionable TODOs (`// TODO: Improve this`), signature-echo docstrings, decorative emojis (`// ✅`), closing markers (`} // end if`), and multi-line over-explanations.
- **Preserve High-Value *Why* Comments:** Domain rules, architectural trade-offs, security/concurrency invariants, protocol/API contracts, platform workarounds, edge cases, and legal/licensing notices. Keep comments concise (1 line, 2 max).

Full examples and patterns: [layer-2-comment-hygiene.md](references/layer-2-comment-hygiene.md).

---

## LAYER 3: Anti-Slop UI, Web & Copy Filter (Conditional)

If and only if the task generates, edits, or reviews UI, web pages, or user-facing copy:
1. **Load [references/layer-3-ui-antislop.md](references/layer-3-ui-antislop.md) immediately.**
2. **Resolve Usage Mode first** (`DURING` execution vs `AFTER` audit) if not already specified in the session.
3. Enforce Craftsmanship Standards (`C-1`–`C-5`), all Hard Gates / Purpose-Gates / Quality Locks (`R-01`–`R-40`), and the Liveliness Toolkit (`ENERGY / RHYTHM / MOTION` + Design Read).

---

## Mandatory Final Delivery Gate

Never close with a bare completion claim. Include an evidence-backed report covering all applicable layers using [references/delivery-report-template.md](references/delivery-report-template.md):
- **Layer 1 (Always):** Exact commands run, 4-dimension scenario coverage, grep sync check, and Zero-Error Runtime Gate confirmation.
- **Layer 2 (When code edited):** Confirmation that comments explain *why*, not *what*, and contain zero AI slop.
- **Layer 3 (Only when UI/web/copy touched):** Declared Design Read & dials + PASS/FAIL evidence (including R-35 click-through verification).
