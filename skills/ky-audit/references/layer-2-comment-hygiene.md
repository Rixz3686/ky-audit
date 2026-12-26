---
description: Layer 2 Anti-Slop Code Comment Hygiene reference — AI-slop patterns to remove/rewrite and high-value why-comments to preserve.
metadata:
  tags: [comments, hygiene, cleanup, anti-slop, refactoring]
---

# Layer 2: Anti-Slop Code Comment Hygiene

Apply these rules whenever writing, editing, or cleaning code comments in any programming language.

**Scope Guardrail:** When performing a dedicated comment-cleanup pass, *only* modify comments—never alter executable code, identifiers, imports, formatting, indentation, or control flow.

## Comments to Remove or Rewrite (AI Slop Patterns)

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

## Comments to Preserve (High-Value Information)

**Never remove** comments that explain *why* rather than *what*:

1. **Business logic, domain rules, and non-obvious intent** (e.g., why a discount cap uses `floor` instead of `round`).
2. **Architectural decisions and trade-offs** (e.g., why polling is chosen over WebSockets here).
3. **Security considerations and concurrency behavior** (e.g., lock ordering, constant-time comparison, sanitization invariants).
4. **Protocol details, API contracts, and platform workarounds** (e.g., upstream bug IDs, Windows path quirk, wire-format byte order).
5. **Edge cases, hidden assumptions, and licensing/legal notices** (e.g., SPDX headers, copyright notices, non-empty precondition).
