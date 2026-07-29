# Developer Guide

This guide is designed to help new and expert developers get up to speed with developing and contributing to Codex Security. It details local development setups, compilation scripts, testing methodologies, and standard coding practices.

---

## 1. Prerequisites & Environment Setup

Developing for Codex Security requires:
- **Node.js**: Version 22 or later.
- **Python**: Version 3.10 or later (required by the Python security plugins/helpers).
- **pnpm**: Corepack is configured to manage the package manager version. Enable corepack if needed:
  ```bash
  corepack enable
  ```
- **Bun**: Used primarily for running tests rapidly (e.g. `bun test`).

---

## 2. Managing Dependencies

All Node.js package interactions are handled using `pnpm`. At the root or within `sdk/typescript`:
```bash
# Install exact frozen dependencies
pnpm install
```

---

## 3. Build & Generation Commands

Within `sdk/typescript`, there are several pnpm scripts you can run:

- **Clean Build Artifacts**:
  ```bash
  pnpm run clean
  ```
  Deletes the `/dist` directory to prepare for a fresh build.

- **Compile TypeScript Source**:
  ```bash
  pnpm run build
  ```
  Cleans and compiles TypeScript sources into ES modules inside `/dist` using `tsconfig.build.json`.

- **Auto-Generate Model Types**:
  ```bash
  pnpm run generate:models
  ```
  Generates model definitions dynamically. You can verify that existing models match the current schemas without overwriting using:
  ```bash
  pnpm run generate:models:check
  ```

- **Run Formatting (Prettier)**:
  ```bash
  pnpm run format
  ```
  Validates that all formatting rules are correctly applied across `.ts`, `.js`, `.json`, and `.md` files.

---

## 4. Testing

To prevent regressions, always write and run tests for your modifications.

- **Run Test Suite**:
  ```bash
  pnpm run test
  ```
  Runs the test framework located under `/tests-ts`. This executes unit and integration tests using Bun.

- **Smoke-Test NPM Package Packaging**:
  ```bash
  pnpm run test:package
  ```
  Triggers smoke tests to ensure that the packed tarball compiles and exports symbols correctly.

- **Type Verification**:
  ```bash
  pnpm run lint
  # or
  pnpm run types
  ```
  Verifies that there are no type-check issues using `tsc --noEmit`.

---

## 5. Coding Standards & Best Practices

When contributing to this codebase, keep these rules in mind:

1. **Avoid Direct Edits to Build Artifacts**:
   - Never directly modify anything under `/dist`. These files are generated on compilation. Always modify files under `src/` and rebuild.
2. **Explicit Type Signatures**:
   - Explicitly annotate public API exports. Ensure the SDK type definitions (`index.d.ts`) remain accurate and clean.
3. **Handle Errors Safely**:
   - When raising exceptions, subclass `CodexSecurityError` or throw specific exceptions from `errors.ts` (e.g., `AuthenticationRequiredError`, `OutputDirectoryError`) to keep CLI diagnostic output predictable and actionable.
4. **Follow AGENTS.md Guidance**:
   - Pay close attention to any local `AGENTS.md` rules present in the repository folders.
