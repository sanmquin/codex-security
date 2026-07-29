# Codex Security: Basic Workflow Guide

This document provides a detailed, step-by-step breakdown of Codex Security's **Primary (Standard) Scan Workflow**. It maps out the logical execution flow, identifies participating agents and their corresponding skills, tracks exactly when and how the database is updated, and concludes with a deep dive into edge cases and alternative workflows.

---

## 1. High-Level Workflow Diagram

The diagram below maps out the sequence of events from when a user triggers a scan up to the final generation of a cryptographically sealed report.

```text
                  +───────────────────────────────────────+
                  │        User Triggers Scan Run         │
                  │ (CLI: codex-security scan / SDK: run) │
                  +───────────────────┬───────────────────+
                                      │
                                      ▼
                      +───────────────────────────────+
                      │ 1. Initialization & Preflight │
                      │ - Validate directories/inputs │
                      │ - Check Python version 3.10+  │
                      │ - Load Knowledge Base         │
                      +───────────────┬───────────────+
                                      │
                                      ▼
             +─────────────────────────────────────────────────+
             │ 2. Register Scan & Triage Query (Database)      │
             │ - DB Call (scans): Register workspace/scan      │
             │ - DB Call (finding_decisions): Fetch historical │
             │   false positives and wont_fix decisions        │
             +────────────────────────┬────────────────────────+
                                      │
                                      ▼
                       +─────────────────────────────+
                       │ 3. AST Parsing and Ranking  │
                       │ - Local generate_rank_input │
                       │ - Generate file priority    │
                       +──────────────┬──────────────+
                                      │
                                      ▼
                     +─────────────────────────────────+
                     │ 4. Threat Modeling (Agent)      │
                     │ - Skill: threat-model           │
                     │ - Output: threat_model.md       │
                     +────────────────┬────────────────+
                                      │
                                      ▼
                 +─────────────────────────────────────────+
                 │ 5. File-by-File Discovery (Agent)       │
                 │ - Skill: finding-discovery              │
                 │ - Input: prioritized target list        │
                 │ - Output: candidate_ledger.jsonl        │
                 +────────────────────┬────────────────────+
                                      │
                                      ▼
                    +────────────────────────────────────+
                    │ 6. Validation (Agent)              │
                    │ - Skill: validation                │
                    │ - Context: false_positive_feedback │
                    │ - Output: reportable candidates    │
                    +─────────────────┬──────────────────+
                                      │
                                      ▼
                 +───────────────────────────────────────────+
                 │ 7. Attack-Path Analysis (Agent)           │
                 │ - Skill: attack-path-analysis             │
                 │ - Task: Trace inputs from source to sink   │
                 │ - Output: Validated flows & severities    │
                 +────────────────────┬──────────────────────+
                                      │
                                      ▼
                  +─────────────────────────────────────────+
                  │ 8. Vulnerability Writeups (Sub-Agents)  │
                  │ - Skill: vulnerability-writeup          │
                  │ - Orchestration: 1 sub-agent per finding│
                  +────────────────────┬────────────────────+
                                      │
                                      ▼
                +─────────────────────────────────────────────+
                │ 9. Report Compilation & Sealing             │
                │ - Write output artifacts                    │
                │ - DB Call (scans/findings): Store results,  │
                │   finding occurrences, location roles, cost │
                │ - Generate SHA-256 seal_manifest_digest     │
                +─────────────────────────────────────────────+
```

---

## 2. Participating Agents and Skills

The primary scan workflow coordinates several specialized agents (skills) to partition and process complex security tasks. This allows Codex to work safely within model context windows while ensuring deep, targeted reasoning.

### A. Core Agent Roles and Execution Order

1. **The Parent Orchestrator (`security-scan` skill)**
   * **Role**: Acts as the system manager. It handles task dispatching, manages concurrency boundaries, computes real-time LLM token cost limits, and triggers database sync actions via the Python subprocess wrapper.
   * **Skill Used**: `security-scan`

2. **The Threat Model Analyst Agent (`threat-model` skill)**
   * **Role**: Examines the repository architecture, dependencies, frameworks, entrypoints, and trust boundaries. It incorporates custom user security policies and generates an architectural baseline (`threat_model.md`).
   * **Skill Used**: `threat-model`

3. **The Finding Discovery Agent (`finding-discovery` skill)**
   * **Role**: Iteratively reads and reviews the prioritized files provided by the AST ranker. It identifies potential vulnerability patterns, syntax bugs, and weak configurations, appending candidates directly to `candidate_ledger.jsonl`.
   * **Skill Used**: `finding-discovery`

4. **The Validation Agent (`validation` skill)**
   * **Role**: Runs a multi-stage validation pass over the finding candidates. It reviews structural code conditions and matches them against the false-positive context provided by the database to suppress noise.
   * **Skill Used**: `validation`

5. **The Attack-Path Verification Agent (`attack-path-analysis` skill)**
   * **Role**: Traces complete data and control flows (identifying the source, intermediate sanitizers, and vulnerability sink) to prove exploitability. It de-escalates or drops findings that lack reachable paths.
   * **Skill Used**: `attack-path-analysis`

6. **The Technical Writer Sub-Agent (`vulnerability-writeup` skill)**
   * **Role**: Runs on a **strict 1-to-1 basis** (exactly one independent sub-agent per verified unique finding) to author highly precise, developer-friendly vulnerability writeups, complete with PoC scenarios and remediation blocks.
   * **Skill Used**: `vulnerability-writeup`

---

## 3. Database Involvement and State Transitions

To guarantee durability, consistent scan state tracking, and repeatable triage actions, Codex Security interfaces with its SQLite state store (`CODEX_SECURITY_STATE_DIR/workbench.sqlite3`).

### The Write Ownership Model
Because LLM agents run in secure, isolated sandboxes with restricted disk-write permissions, they **never** connect to SQLite directly. Instead:
1. The Node.js/TypeScript host runtime orchestrator executes the Python database subprocess helper `workbench_db.py` via `runWorkbench()`.
2. Progress tracking, candidate status validations, and triage comments are captured inside intermediate JSON structures within `CODEX_HOME` and then serialized into the database via subprocess invocations.

### Step-by-Step Database Events

| Phase | Database Actions & Subprocess Calls | Relational Tables Affected |
| :--- | :--- | :--- |
| **1. Init / Registration** | Registers the target directory and initial scan setup, mapping physical workspace boundaries to unique UUID identifiers. | `workspaces`, `scans` |
| **2. Triage Retrieval** | Queries the database for existing decisions (e.g., findings closed as `false_positive` or `wont_fix`). The host serializes these into `false_positive_feedback.json` inside the agent's workspace. | `finding_decisions`, `finding_occurrences` |
| **3. Live Tracking** | Periodically writes fine-grained execution metrics (`review_items_total`, `review_items_completed`, `phase_items_total`) to display real-time terminal progress spinners and progress bars. | `scan_progress` |
| **4. Finding Storage** | De-duplicates and records unique findings. Every finding maps to a physical source occurrence, along with structured lines, paths, and flow roles (`source`, `sink`, `intermediary`). | `findings`, `finding_occurrences`, `finding_locations` |
| **5. Sealing & Cost Sync** | Stores total LLM token usage and pricing estimates (`cost_json`), records paths to finalized artifacts, and writes the SHA-256 manifest hash to freeze the scan. | `scans`, `scan_artifacts` |

---

## 4. Alternative Workflows and Edge Cases

Beyond the primary standard route, Codex Security provides optimized workflows for developer sandboxes, continuous integration, and large-scale parallel auditing.

### A. Git Delta Scans (`security-diff-scan` skill)
When integrated as a Git pre-commit hook or running within pull requests, full repository scans are too slow.
* **The Workflow**: The SDK maps Git revisions (`working_tree` or base vs head commits via `targets.ts`). The `security-diff-scan` skill limits finding discovery, validation, and attack-path analysis strictly to changed lines and affected adjacent contexts.

### B. Variance-Reducing Audits (`deep-security-scan` skill)
For exhaustive, highly non-deterministic code audits, a single-pass scan may miss obscure edge cases.
* **The Workflow**:
  1. The orchestrator boots up parallel Codex Discovery Workers (`deep_scan_workers` table) to scan files concurrently.
  2. A central `dedup` worker merges parallel inputs to eliminate redundancy.
  3. The parent agent enforces a novelty saturation cutoff (`stop_after_no_new`), stopping the parallel loop once new finding discoveries plateau.
  4. Parent coordinates individual sub-agents for writeups and initiates a systemic `propose-security-hardening` run to draft long-term security roadmaps (`hardening.md`).

### C. Finding Triage and Auto-Healing
* **Triage Events (`triage-finding` skill)**: When a developer marks a finding as a false positive or indicates it won't be fixed, a record is added to `finding_decisions`. Future scans will automatically filter this out using the context feedback loop.
* **Auto-Patching (`fix-finding` skill)**: Users can request code remediation. The agent proposes targeted `git-merge` diff files. The system attempts to compile the project or run tests inside the background workspace sandbox to confirm the patch heals the bug without introducing regressions.

### D. Critical Scan Abort and Guard Controls
* **Cost Limits (`cost.ts`)**: The parent orchestrator continuously counts input, output, and cached tokens. If cumulative expenditures exceed `maxCostUsd`, an abort signal is issued immediately to kill subprocesses and write a failed state to the `scans` table.
* **Concurrency Protection**: To prevent CPU/memory exhaustion or runaway api usage, before executing heavy deep scans, Codex checks for active runs in `deep_scan_runs`. If matching concurrent scans are running, the system guards against overlapping, duplicate executions.
