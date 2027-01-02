---
description: Layer 1 Pre-Flight Architecture Mapping, Full-Stack Verification, Bug-Fix Loop & Build Gate reference.
metadata:
  tags: [architecture, mapping, monorepo, ipc, ffi, audit, e2e, build, bugfix, runtime-gate, grep]
---

# Layer 1: Architecture Mapping, Strict E2E Audit & Build Gate

## 0. Pre-Flight Repository & Architecture Mapping (Mandatory Before Any Edit)

Before making any changes, inspect the entire repository to detect and map:

1. **Architecture & Topology:**
   - Monorepos, microservices, modular or classic monoliths.
   - Layered / Clean / Hexagonal (ports & adapters) architectures, MVC / MVVM.
   - Event-driven flows (queues, pub/sub, webhooks, workers), CLI tools, libraries/SDKs.
   - Cross-language bridges such as **IPC** (Electron/Tauri/stdio/sockets) or **FFI** (CGO, PyO3, N-API, JNI, WASM).
2. **Tech Stack & Conventions:** Languages, frameworks, runtime versions, naming/folder conventions, and error-handling patterns.
3. **Entry Points & Boundaries:** App mains, HTTP/RPC routers, CLI commands, exported library barrels, DI containers, build/bundling configs, package managers, CI/CD workflows, and strict layer boundaries (e.g., domain vs. infra vs. transport).

## 1. Full-Stack Verification & Prohibition on Static-Only Pass

- **Run All Detected-Stack Checks:** Execute every relevant verification step for the mapped stack: **typecheck**, **lint**, **unit / integration / E2E tests**, and **full build**.
- **STRICTLY PROHIBITED** from declaring a task "done", "all passed", or "ready" solely because static checks, linters, typechecks, compilation, builds, or happy-path unit tests succeed.
- A successful build is only a **minimum prerequisite**, not proof that the system behaves correctly functionally or integratively.

## 2. Behavior Preservation & Iterative Bug-Fix Loop (`Audit -> Fix -> Re-Audit`)

Identify and fix bugs **without altering existing behavior or public contracts** (zero regressions). Before reporting a task as complete, execute this cycle iteratively:

1. **Full Audit:** Run all detected-stack checks (`typecheck`, `lint`, `unit/integration/e2e`, `full build`) and the real-world verification matrix.
2. **Identify & Fix Bugs (Root Causes):** Actively hunt for bugs, regressions, edge-case failures, and critical warnings. Fix the root cause (never patch symptoms or skip/weaken assertions).
3. **Iterate Until Clean:** After applying fixes, **always re-run all verification steps from the beginning** (not just the newly modified part) to guarantee zero regressions.
4. **Exit Criteria:** Terminate only when **all checks pass with no known issues remaining** and **one consecutive full-audit pass is 100% clean**.

## 3. Adaptive Verification Matrix (4 Mandatory Dimensions)

Adapt verification to the detected architecture while mandating coverage across all 4 dimensions:

1. **Primary Flow (Default / Happy Path):** Execute the most common end-to-end user/system scenarios using default configurations.
2. **Custom Flows & Parameter Combinations:** Test input variations, custom flags/arguments, combinations of new and legacy features (backward compatibility), and non-default configurations.
3. **Edge Cases & Boundary Conditions:** Test empty/minimal inputs (cold-start), extreme/large datasets, invalid formats, error handling, and integrity of generated outputs/artifacts (exported files, response payloads, exit codes, `stdout`/`stderr`).
4. **Real Execution by Project Type:**
   - **CLI / Scripts / Automation:** Run actual commands with various flag combinations; verify `stdout`/`stderr`, output files, and exit codes.
   - **Library / SDK / Package:** Test from a real consumer's perspective (import public APIs, validate types/contracts, run integration scenarios).
   - **Backend / API / Microservice / Event-Driven:** Run real integration/contract tests against endpoints, brokers/databases, and state transitions.
   - **Cross-Language (IPC / FFI):** Verify serialization, memory/type marshaling, and error propagation across the language boundary.
   - **Data / ML Pipeline:** Execute end-to-end runs on real sample data (including edge-case data), then validate schemas, dimensions, and output quality.
   - **Web / Mobile / Desktop App:** Run live E2E tests (e.g., Playwright/Cypress/integration runners) across real user flows, themes, and breakpoints.
   - **Infra / DevOps / IaC:** Run real dry-runs, plans, or manifest renders and validate configurations across environments.

## 4. Zero-Error Runtime Gate

Throughout the entire real-world verification process, all three gates must hold:

- **`0` uncaught exceptions / panics / crashes / fatal errors.**
- **`0` unexpected error logs** in console, `stderr`, or runtime logs.
- **`0` unexpected failure statuses** (non-zero exit codes on success paths, unexpected HTTP `4xx/5xx` responses, failed pipeline steps, or corrupted outputs).

## 5. Cross-Layer Synchronization & Exhaustive Grep

Whenever adding, renaming, modifying, or removing data schemas, types, API contracts, parameters/flags, environment variables, configurations, files, or module/function names, perform an exhaustive repository-wide search (`grep` / `ripgrep`) to ensure zero stale references, cross-layer mismatches, or broken imports remain.
