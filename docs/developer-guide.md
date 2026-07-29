# Developer Guide & Architecture Reference

This in-depth guide is written for expert developers and contributors. It details the high-level architecture of Codex Security, the step-by-step workflows of core SDK actions, the interplay between LLMs and static helpers, advanced context and memory management, repository navigation techniques, and reusable utility functions.

---

## 1. Project Architecture Concepts

Codex Security is designed as a hybrid system comprising:
- A Node.js/TypeScript host layer (SDK & CLI) that manages environments, user configurations, and process boundaries.
- An SQLite-backed state store (managed via `scripts/workbench_db.py`) to record scan registrations, false-positive status triages, and historical scan results.
- A sandboxed Python runtime layer containing security scripts and specialized agent skills that interact with the LLM.

### State & Database Store
Local history and triage data are kept under `CODEX_SECURITY_STATE_DIR/workbench.sqlite3`. This ensures that even across fully clean, ephemeral runs, the tool can consult the database to see:
- Previous scans.
- False positives dismissed by reviewers.
- Matched historical occurrences.

For complete SQL schema layouts, tables, write-ownership flows, and relational fields, see the [Database & Skills Reference](database-and-skills.md).

### Isolation and Environment Management
During runtime preparation, an isolated `CODEX_HOME` directory is prepared. It copies and configures custom authentication contexts (`auth.json`) and specific sandboxing profiles, ensuring that host system environments (like custom bash configuration files) do not pollute execution states or lead to arbitrary command execution on the host machine.

---

## 2. Core Workflows of Main SDK Actions

### The `run` and `preflight` Workflow
When a scan is triggered (either via `CodexSecurity.run()` or the command line `codex-security scan`), the system coordinates actions across several internal modules:

```text
[User Trigger] ──> 1. Validate Local Inputs (targets.ts / config.ts)
                          │
                          ▼
                   2. Discover Python Runtime (runtime.ts / resolvePluginPython)
                          │
                          ▼
                   3. Prepare Isolated Home & Bootstrap Plugin (runtime.ts)
                          │
                          ▼
                   4. Register Scan to SQLite Database (workbench_db.py)
                          │
                          ▼
                   5. Retrieve False-Positive Reviews
                          │
                          ▼
                   6. Spawn & Stream Codex Agent Threads (api.ts / runScanEvents)
                          │
                          ▼
                   7. Collect, Parse & Validate Generated Contract files (contract.ts)
```

1. **Local Input Validation**: The SDK checks paths and verifies Git references (e.g., base and head refs for diff scans).
2. **Python Runtime Discovery**: Discovers a compliant Python 3.10+ interpreter on the system or inside managed cache directories.
3. **Isolated Home Preparation**: Bootstraps the local plugin, creating an ephemeral marketplace directory and writing runtime configurations.
4. **Registration**: Invokes `workbench_db.py` to register the new scan, producing unique `scanId` and `targetId` tokens.
5. **Context Feed**: Fetches previous false-positive triage configurations from the database to inject into the agent's context.
6. **Execution**: Begins streaming events through the Codex agent framework, listening for status events (`workerStatus`) and keeping live token/cost estimates.
7. **Contract Verification**: Reads the generated files (`scan-manifest.json`, `findings.json`, `coverage.json`), parsing schemas and checking file hashes to guarantee contract completeness.

---

## 3. The Role of LLMs and Non-LLM Machine Learning

Codex Security operates on a dual-engine paradigm:

### Large Language Models (LLMs)
LLMs serve as the semantic reasoning core of Codex Security:
- **Security Scans**: Orchestrated by specialized agent skills (e.g. `deep-security-scan` or `security-scan` defined via `.md` system files) to trace complex cross-file attack paths and vulnerability contexts.
- **Triage and Matching**: The `matchScanFindings` routine asks the model to compare semantic summaries of vulnerabilities across scans, grouping issues that share underlying root causes regardless of line shifts or wording edits.
- **Auto-Patching**: Proposes actual source patches and validates candidate findings dynamically using specialized helper skills.

For an extensive guide on the 13 specialized agent skills, standard vs. deep workflows, and multi-agent orchestration/coordination, see the [Database & Skills Reference](database-and-skills.md).

### Non-LLM Machine Learning & Static AST Helpers
To avoid wasting model capacity and token bandwidth on mapping out repositories, Codex Security delegates initial structural tasks to local Python helpers:
- **`generate_rank_input.py`**: Executes static AST analysis of files to build a prioritized target list.
- **Scoping / Discovery**: Generates ranked inventory files, helping filter out noise (such as mock tests or dependency folders) before passing structural clues and files to the LLM agent.

---

## 4. Advanced Memory & Context Management

### Reference Security Documents (Knowledge Base)
In addition to target codebases, Codex Security supports loading custom security policies, threat models, and architectural definitions via `knowledge-base.ts`:
- **File Extraction**: PDF, DOCX, and Markdown documents are parsed locally.
- **Parsing Mechanisms**:
  - PDFs are extracted via `pdfjs-dist`.
  - DOCX documents are unzipped using `fflate` to read and strip `word/document.xml`.
- **Injection**: Extracted text is mapped into an ephemeral temporary space, providing a clean ground-truth context that overrides generic model heuristics during threat modeling.

### False-Positive Feedback Loop
When security analysts review findings and flag specific instances as false-positives, these labels are stored in the database. During subsequent scans:
- If matches are found, the previous triage comments are written to an artifact context file (`false_positive_feedback.json`).
- The LLM agent is instructed to read this feedback file, avoiding redundant reporting of previously dismissed entries.

### Cost and Budget Management
To prevent accidental runaway loops, the SDK tracks active streaming usage (`cost.ts`). It estimates costs in real-time based on input, cached, and output token counters. If cumulative estimates exceed the user's maximum budget (`maxCostUsd`), the SDK immediately triggers an abort signal, stopping further processing and cleanly marking the scan as failed in the database.

---

## 5. Repository Navigation and Target Mapping

Determining what parts of a repository to scan is handled by `targets.ts`:
- **Repository Normalization**: Resolves paths against the enclosing Git worktree root to understand repository boundaries.
- **Target Types**:
  - **`repository`**: Scans all scoped directory paths.
  - **`paths`**: Focuses the inventory only on specific user-supplied paths.
  - **`refs` / `working_tree`**: Analyzes staged/unstaged changes, or Git delta boundaries from a base commit/branch to a head ref. This keeps scan times fast for pre-commit hooks and pull request verifications.

---

## 6. Reusable Utility Functions

Several high-performance utility functions are exported globally across the SDK layers and should be reused during development:

- **`resolveTrustedExecutable`** (`trusted-executable.ts`)
  Validates system binary locations (such as `git` or `gh`), guarding against path traversals and malicious environment overrides.

- **`usablePython` / `requirePython`** (`runtime.ts`)
  Handles Python runtime version testing and verification.

- **`safeRelativePath` / `safeScopePath`** (`contract.ts`)
  Ensures any parsed filepaths are safe, well-formed POSIX paths, blocking directory traversal attacks or invalid character injections.

- **`runWorkbench`** (`runtime.ts`)
  Encapsulates subprocess runs of the SQLite workbench database tool safely, mapping database failures and keeping file access clean.

- **`codexSecurityStateDirectory`** (`runtime.ts`)
  Resolves the location of state and configurations across platform-specific directories.
