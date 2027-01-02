---
description: Layer 2 Clean Code Refactoring, 8-Vector Dead-Asset Pruning & Anti-Slop Code Comment Hygiene reference.
metadata:
  tags: [clean-code, architecture, boundaries, refactoring, dead-code, pruning, dependencies, comments, hygiene, anti-slop]
---

# Layer 2: Clean Code, Boundary-Safe Pruning & Comment Hygiene

Apply these rules whenever refactoring, editing, or cleaning code in any programming language.

---

## 1. Boundary-Respecting Clean Code Refactoring

- **Respect Architectural Boundaries & Patterns:** Strictly honor the architecture mapped in Layer 1 (layered/clean/hexagonal dependency direction, MVC/MVVM separation, microservice contracts, event schemas, IPC/FFI boundaries). Never bypass layers or leak domain/infra concerns across boundaries for convenience.
- **Eliminate Unnecessary Complexity:** Simplify convoluted control flow, flatten deep nesting with early returns, and remove speculative over-abstraction (wrappers/factories/interfaces with a single trivial implementation).
- **Eliminate Duplication:** Extract shared helpers within the appropriate architectural layer without coupling unrelated domains.
- **Preserve Existing Behavior:** Refactoring must never change observable behavior, public APIs, CLI flags, or error semantics unless explicitly requested.

---

## 2. Dead-Asset Pruning & 8-Vector Reference Safety Gate

Actively identify and remove:
1. **Dead Code:** Unreachable branches, commented-out code blocks, obsolete feature flags, and unused functions/classes/types/variables/imports.
2. **Unused Files & Folders:** Orphaned source files, stale backup/scratch files, unused assets/templates, and empty or obsolete directories.
3. **Unused Dependencies:** Packages declared in `package.json`, `pyproject.toml`, `requirements.txt`, `go.mod`, `Cargo.toml`, etc. that are no longer needed.

### 8-Vector Reference Safety Gate (Mandatory Before & After Deletion)
Never delete any code, file, folder, or dependency until you verify it is **not referenced** via any of these 8 vectors:
1. **Static imports / exports** (including barrel re-exports and type-only imports)
2. **Dynamic imports / lazy loading** (`import()`, `require()`, `importlib`, `dlopen`)
3. **Reflection / metaprogramming / string-based lookups**
4. **Dependency injection (DI) containers / decorators / service registries**
5. **Routing tables / plugin manifests / command registries**
6. **Build scripts / bundlers / codegen / config files**
7. **CI/CD workflows / Dockerfiles / Makefiles**
8. **Cross-language bridges** (IPC channels, FFI bindings, WASM exports)

After deleting, **re-run all Layer 1 detected-stack checks** (`typecheck`, `lint`, tests, `full build`) to confirm zero regressions.

---

## 3. Anti-Slop Code Comment Hygiene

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
