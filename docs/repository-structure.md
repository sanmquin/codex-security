# Repository Structure

This page documents the structural layout of the Codex Security codebase, explaining where specific components live and how they link together. This is aimed at new (expert) developers trying to navigate the repository.

---

## High-Level Tree Layout

```text
.
├── .github/              # GitHub Action workflows and pull-request templates
├── docker/               # Docker configuration, seccomp profile, and entrypoint scripts
├── docs/                 # Internal documentation (this directory)
├── sdk/
│   └── typescript/       # Main package containing both the CLI and TypeScript SDK
│       ├── _bundled_plugin/  # Python security tools, rank/discovery scripts, and MCP skills
│       ├── bin/          # CLI executable launch script (codex-security.mjs)
│       ├── scripts/      # Local package checks, schema generators, and smoke tests
│       ├── src/          # Source files for SDK runtime and command-line parsing
│       └── tests-ts/     # In-depth unit and integration tests using Jest-style Bun test
├── Dockerfile            # Multi-stage production container build definition
├── compose.yaml          # Docker Compose setup for local container runs
├── CONTRIBUTING.md       # Guidance on bug reports, feature requests, and code mirror syncs
├── LICENSE               # Apache-2.0 License definition
├── README.md             # Developer entry point, quickstart, and SDK/CLI usage introduction
└── SECURITY.md           # Instructions on disclosing potential security vulnerabilities
```

---

## Detailed Directory Breakdown

### 1. `sdk/typescript`

The core of Codex Security is written in TypeScript. It is designed to be fully dual-purpose: publishing both an NPM package representing the **TypeScript SDK** and a global **CLI executable**.

- **`bin/codex-security.mjs`**
  The entry point for the command-line interface. It resolves local path mappings, determines module types, and dynamically imports `/dist/cli.js` (generated upon build).

- **`src/` (Source Files)**
  - `api.ts`: Houses the `CodexSecurity` class, the main programmable API exposing scan initialization, validation, credential handlers, and preflight configuration mapping.
  - `cli.ts`: Parses CLI positional inputs, defines flags, coordinates command feedback (progress spinners, terminal cursor styling), and implements subcommand handlers like `scan`, `bulk-scan`, `export`, `patch`, and `validate`.
  - `auth.ts`: Implements account status parsing and persistence logic for Codex API credentials.
  - `config.ts`: Handles configuration merges, setting model overrides, and mapping configurations securely.
  - `contract.ts`: Validates that generated outputs conform strictly to internal schemas (`scan-manifest.json`, `findings.json`, `coverage.json`).
  - `runtime.ts`: Configures and prepares isolated workspace homes (`CODEX_HOME`), manages bundled plugins, and discovers Python interpreter runtimes.
  - `targets.ts`: Standardizes Git branch/revision checks, path validations, and directory worktree boundaries.

- **`tests-ts/`**
  A robust suite of automated tests for all commands and classes. It covers CLI signal trapping, export behaviors, API events, token-pricing logic, and multi-scan orchestrators.

### 2. `sdk/typescript/_bundled_plugin`

Contains bundled security artifacts and scripts written in Python, along with Model Context Protocol (MCP) skills. These include:
- Security scanners and ranking engines.
- AST and pattern-based discovery scripts.
- Skill descriptors (e.g. `SKILL.md`) that detail how model-delegated agents should execute deep scans.

### 3. `docker/`

Configures the environment for runs inside secure Docker containers:
- **`codex-security-seccomp.json`**: Establishes a hardened syscall filter to restrict containerized operations.
- **`entrypoint.sh`**: Handles container configuration setup, git authorizations, and directory initialization before starting scans.
- **`git-credential.sh`**: Safely feeds authentication tokens into Git interactions inside the container.

### 4. Root Configs

- **`Dockerfile`**: A multi-stage Docker build file that builds the TypeScript package via `corepack` and `pnpm`, packages the library, and optimizes a production container image with system packages like `python3`, `git`, and `openssh-client` pre-installed.
- **`compose.yaml`**: Provides a standard reference architecture for local container runs, mounting volumes to direct input and output directories cleanly.
