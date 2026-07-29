# Security and Trust

This document details the secure design, isolation principles, and trust boundaries implemented by Codex Security. If you are deciding whether to trust the Codex Security CLI or run it in your CI pipeline/developer environment, this page explains how it safeguards your code and credentials.

---

## 1. Environment & Filesystem Isolation

Codex Security is designed so that execution is heavily restricted, avoiding untrusted code modification or uncontrolled filesystem reads.

### `CODEX_HOME` Isolation
When Codex Security runs a scan, it creates an isolated home directory for Codex.
- By default, it creates an isolated workspace under a temporary root directory (`tmpdir()`).
- In case it cannot write to the workbench state directory, users can override this by configuring the `CODEX_SECURITY_STATE_DIR` environment variable to point to a writable directory outside the repository.
- This isolated environment guarantees that standard global files (such as local `.bashrc` or shell startup scripts) are not loaded or executed during the scan process.

### File-Access and Path Restrictions
To prevent accidental data leakage or arbitrary overwrites, the SDK enforces rigid filesystem boundaries:
- **Outside Scanned Roots**: All output directories, temporary directories, and runtime files must reside **outside** the repository being scanned or any enclosing Git worktree root.
- **`OutputInsideProtectedRootError`**: Attempting to write output or temporary files inside the repository throws a protective exception, blocking model-driven agents from modifying local repository files or configurations during the scan.

---

## 2. Sandbox Configuration & Policies

Codex runs commands inside a sandbox container/profile enforcing tight system constraints:

- **Seccomp Filters**: When deployed via Docker, the container can apply a custom seccomp profile defined in `docker/codex-security-seccomp.json`. This filter limits syscalls, blocking potentially hazardous system behaviors (like debugging, raw network packets, or driver interactions).
- **Execution Profile Rules**: The sandbox permission profile `codex_security_scan` is configured dynamically by the SDK.
  - Disk permissions are restricted: filesystem read operations are confined to the repository root (`:root`), while write permissions are limited to workspace roots (`:workspace_roots`) and the scan-specific state directories.
  - Interactive shell access is disabled (`allow_login_shell: false`) to stop execution escalation.

---

## 3. Credentials & Token Management

Authentication is modular, allowing users to choose the mode they trust most:

1. **API Keys**:
   - Keys (via `OPENAI_API_KEY` or `CODEX_API_KEY`) are kept in memory and passed into the isolated subprocess securely.
   - When configured, these keys are the preferred mechanism for non-interactive environments (like CI pipelines).
2. **ChatGPT Device / Web Login**:
   - If preferred, users can authorize via ChatGPT Device Code or login. This stores credentials locally inside the host machine's secure path (e.g. `~/.codex`).
   - If both interactive sign-in and API keys are found on a terminal session, the CLI displays an interactive prompt, letting the developer explicitly select which credential context to authorize.

All credential values are dynamically redacted from standard CLI errors and exception logs (e.g. replacing raw tokens/keys with `[redacted]`) to prevent secrets from accidentally being exposed in build outputs or bug reports.

---

## 4. Network and External Communication

- **API Endpoints**: Codex Security communicates solely with verified OpenAI backend services to process natural language queries and trigger delegated agent operations.
- **Model Context Protocol (MCP)**: Scans run non-interactively and do *not* host or render external MCP app transports locally, which protects against malicious payload injection.
- **No Direct Outbound Network for Scanners**: The analysis occurs within the OpenAI Codex execution framework, preventing local malicious code from executing uncontrolled outbound connections on your host network.
