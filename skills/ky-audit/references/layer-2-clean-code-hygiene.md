---
description: Layer 2 Clean Code, Dead-Asset Pruning & Anti-Slop Code Comment Hygiene reference — complexity reduction, dead code/file/folder/dependency removal with behavior-preservation gate, and comment hygiene rules.
metadata:
  tags: [clean-code, refactoring, dead-code, pruning, dependencies, comments, hygiene, anti-slop]
---

# Layer 2: Clean Code, Dead-Asset Pruning & Comment Hygiene

Apply these rules whenever refactoring, editing, or cleaning code in any programming language.

---

## 1. Clean Code Refactoring & Dead-Asset Pruning

### Clean Code Principles
- **Eliminate Unnecessary Complexity:** Simplify convoluted control flow, flatten deep nesting with early returns, and remove speculative over-abstraction (wrappers/factories/interfaces with a single trivial implementation).
- **Eliminate Duplication:** Extract shared helpers when identical logic is repeated, without coupling unrelated domains.
- **Single-Purpose Units:** Keep functions and modules focused, readable, and consistent with the project's existing conventions.
- **Preserve Existing Functionality:** Refactoring must never change observable behavior, public APIs, CLI flags, or error semantics unless explicitly requested.

### Dead-Asset Pruning Targets
Actively identify and remove:
1. **Dead Code:** Unreachable branches, commented-out code blocks, obsolete feature flags, and unused functions/classes/types/variables/imports.
2. **Unused Files & Folders:** Orphaned source files, stale backup/scratch files, unused assets/templates, and empty or obsolete directories.
3. **Unused Dependencies:** Packages declared in `package.json`, `pyproject.toml`, `requirements.txt`, `go.mod`, `Cargo.toml`, etc. that are no longer imported or invoked anywhere (code, scripts, CI, or runtime plugins).

### Behavior-Preservation Safety Gate (Mandatory Before & After Deletion)
Never delete a symbol, file, folder, or dependency on a hunch:
1. **Exhaustive Search Before Deletion:** Run repo-wide `grep`/`ripgrep` across source files, tests, build configs, package scripts, CI workflows, dynamic imports, and entrypoints to confirm zero active references.
2. **Re-Verify After Deletion:** Run the project build and full Layer 1 verification suite after pruning to prove zero regressions and zero broken imports/scripts.

---

## 2. Anti-Slop Code Comment Hygiene

**Scope Guardrail:** When performing a dedicated comment-cleanup pass, *only* modify comments—never alter executable code, identifiers, imports, formatting, indentation, or control flow.

### Comments to Remove or Rewrite (AI Slop Patterns)

| Slop Pattern | Example to Remove / Rewrite | Rule |
|---|---|---|
| **Decorative Separators** | `// ======= AUTH =======`, `/* ---- ROUTES ---- */` | Remove banners built from repeated chars, ALL CAPS labels, or box drawing. Use a plain 1-line comment only if genuinely needed. |
| **Restating the Obvious** | `// Initialize count` above `let count = 0` | Remove comments that repeat what identifiers and syntax already say. |
| **Workflow Narration** | `// Step 1: Validate`, `// First... Next... Finally...` | Remove step-by-step checklists narrating control flow. |
| **Empty Labels** | `// Main logic`, `// Helper function`, `// Note: important` | Remove category noise that adds zero information. |
| **Vague Placeholders** | `// TODO: Improve this`, `// Future improvements` | Remove unactionable TODOs. Keep a TODO only when it names a specific task and context. |
| **Signature Echo** | JSDoc/docstring repeating param & return names | Remove docstrings that merely echo types/names without adding rules, constraints, or side effects. |
| **Decorative Emoji & End Markers** | `// ✅ Validation`, `// 🚀 Fast`, `} // end if` | Remove decorative emojis and redundant closing-brace markers. |
| **Over-Explained / Stiff Essays** | Multi-line prose on trivial blocks | Cut down to the single constraint (1 line, 2 max). At most one concise, sentence-case comment per logical block—never one per trivial line. |

### Comments to Preserve (High-Value Information)

**Never remove** comments that explain *why* rather than *what*:

1. **Business logic, domain rules, and non-obvious intent** (e.g., why a discount cap uses `floor` instead of `round`).
2. **Architectural decisions and trade-offs** (e.g., why polling is chosen over WebSockets here).
3. **Security considerations and concurrency behavior** (e.g., lock ordering, constant-time comparison, sanitization invariants).
4. **Protocol details, API contracts, and platform workarounds** (e.g., upstream bug IDs, Windows path quirk, wire-format byte order).
5. **Edge cases, hidden assumptions, and licensing/legal notices** (e.g., SPDX headers, copyright notices, non-empty precondition).
