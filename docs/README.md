# Codex Security Documentation

Welcome to the internal documentation for **Codex Security** (`@openai/codex-security`). Codex Security is a CLI and TypeScript SDK designed to find, validate, and patch security vulnerabilities in your codebase by leveraging advanced LLM capabilities and secure sandboxing mechanisms.

This documentation folder provides deep dives into how Codex Security is structured, how to develop and contribute to it as an expert developer, and how the underlying security/sandboxing model works so that users can make an informed decision to trust the CLI in their environments.

## Table of Contents

- [**Repository Structure**](repository-structure.md)
  A detailed breakdown of the monorepo's layout, detailing the TypeScript SDK and CLI, auxiliary scripts, plugins, and Docker deployment artifacts. Learn where key files live and what roles they play in the subsystem.

- [**Developer Guide**](developer-guide.md)
  A guide for expert developers and contributors. This covers setting up your local environment, building code using `pnpm`, running test suites, code quality checks, and best practices for extending Codex Security.

- [**Security and Trust**](security-and-trust.md)
  A transparent review of how Codex Security maintains a highly secure, isolated, and sandboxed environment for code execution and scans. This document details credential management, filesystem isolation (`CODEX_HOME`), sandbox policies, and seccomp profiles.

- [**Database, Skills, and Security Domain Reference**](database-and-skills.md)
  An extensive, deep-dive reference guide covering Codex Security's persistent SQLite Workbench state database and its relation to the 13 agent skills, standard vs deep workflow states, multi-agent orchestration, and security domain coverage (AST, Threat Modeling, Validation, Attack Paths, Auto-Patching).

- [**Basic Workflow Guide**](basic-workflow.md)
  A detailed, step-by-step breakdown of Codex Security's primary scan workflow, identifying participating agents, skills, and exact points of SQLite database involvement, as well as alternative workflows and edge cases.

## Further Information

- Refer to the root [README.md](../README.md) for quick-start installation, basic CLI commands, and SDK usage examples.
- Check [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines on how bugs are reported and feature requests are tracked.
- Consult [SECURITY.md](../SECURITY.md) to understand how to report security issues responsibly.
