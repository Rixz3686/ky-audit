---
description: Layer 1 Strict E2E Audit, Bug-Fix Loop & Build Verification reference — Behavior Preservation, Adaptive Verification Matrix, Zero-Error Runtime Gate, Cross-Layer Grep, and Anti-Rationalization rules.
metadata:
  tags: [audit, e2e, verification, build, bugfix, runtime-gate, grep, anti-rationalization]
---

# Layer 1: Universal Strict Audit, Bug-Fix Loop & Build Verification

## 1. Build Verification & Prohibition on Static-Only Pass

- **Verify the Build:** Always run and verify the project's full build command (`tsc`, `go build`, `cargo build`, `vite build`, `docker build`, etc.) after changes and report the result.
- **STRICTLY PROHIBITED** from declaring a task "done", "all passed", or "ready" solely because static checks, linters, typechecks, compilation, builds, or happy-path unit tests succeed.
- A successful build is only a **minimum prerequisite**, not proof that the system behaves correctly functionally or integratively.

## 2. Behavior Preservation & Iterative Bug-Fix Loop (`Audit -> Fix -> Re-Audit`)

Every refactor, cleanup, or bugfix must **preserve existing functionality** and public contracts (zero regressions). Before reporting a task as complete, execute this cycle iteratively:

1. **Full Audit:** Run the build and the entire real-world verification matrix relevant to the changes.
2. **Identify & Fix Bugs (Root Causes):** Actively hunt for bugs, regressions, edge-case failures, and critical warnings. Fix the root cause (never patch symptoms or skip/weaken assertions).
3. **Repeat Testing Until Clean:** After applying fixes, **always re-run the build and full audit from the beginning** (not just the newly modified part) to guarantee zero regressions.
4. **Exit Criteria:** Terminate only when **no known issues remain** and **one complete, consecutive full-audit pass is 100% clean**.

## 3. Adaptive Verification Matrix (4 Mandatory Dimensions)

Adapt verification to the project type while mandating coverage across all 4 dimensions:

1. **Primary Flow (Default / Happy Path):** Execute the most common end-to-end user/system scenarios using default configurations.
2. **Custom Flows & Parameter Combinations:** Test input variations, custom flags/arguments, combinations of new and legacy features (backward compatibility), and non-default configurations.
3. **Edge Cases & Boundary Conditions:** Test empty/minimal inputs (cold-start), extreme/large datasets, invalid formats, error handling, and integrity of generated outputs/artifacts (exported files, response payloads, exit codes, `stdout`/`stderr`).
4. **Real Execution by Project Type:**
   - **CLI / Scripts / Automation:** Run actual commands with various flag combinations; verify `stdout`/`stderr`, output files, and exit codes.
   - **Library / SDK / Package:** Test from a real consumer's perspective (import public APIs, validate types/contracts, run integration scenarios).
   - **Backend / API / Microservice:** Run real integration/contract tests against endpoints, databases/mocks, and state transitions.
   - **Data / ML Pipeline:** Execute end-to-end runs on real sample data (including edge-case data), then validate schemas, dimensions, and output quality.
   - **Web / Mobile / Desktop App:** Run live E2E tests (e.g., Playwright/Cypress/integration runners) across real user flows, themes, and breakpoints.
   - **Infra / DevOps / IaC:** Run real dry-runs, plans, or manifest renders and validate configurations across environments.

## 4. Zero-Error Runtime Gate

Throughout the entire real-world verification process, all three gates must hold:

- **`0` uncaught exceptions / panics / crashes / fatal errors.**
- **`0` unexpected error logs** in console, `stderr`, or runtime logs.
- **`0` unexpected failure statuses** (non-zero exit codes on success paths, unexpected HTTP `4xx/5xx` responses, failed pipeline steps, or corrupted outputs).

## 5. Cross-Layer Synchronization & Exhaustive Grep

Whenever adding, renaming, modifying, or removing data schemas, types, API contracts, parameters/flags, environment variables, configurations, files, or module/function names, perform an exhaustive repository-wide search (`grep` / `ripgrep`) to ensure:

- No stale or legacy references remain.
- No mismatches exist across layers or modules (e.g., producer vs. consumer, schema vs. validator, logic vs. config/docs).
- No dead code, unused imports, or broken references are left behind.

## 6. Anti-Rationalization & Red Flags

| Excuse | Reality |
|---|---|
| "Static build / typecheck passed" | Types and builds do not execute runtime logic or integration boundaries. |
| "Only a minor refactor / file deletion" | Refactoring and pruning break dynamic imports or contracts. Re-run build + full audit. |
| "Happy-path unit tests are enough" | Bugs live in boundary inputs, backward-compat flags, and real I/O. |
| "Console had a warning/error, but output looked fine" | Violates the Zero-Error Runtime Gate (`0` unexpected error logs). |
| "I didn't touch other files, no need to grep" | Renaming or removing contracts, files, or deps breaks downstream consumers silently. |

**Red Flags — STOP and Re-Audit:**
- Declaring "all tests passed" when only a filtered subset ran.
- Skipping cold-start, empty-input, or invalid-input paths.
- Treating an environmental blocker as a pass without disclosing it transparently.
