# Codex Security: Database, Skills, and Security Domain Reference

This reference manual provides an exhaustive guide to Codex Security’s backend state storage, agent skills framework, multi-agent orchestration, and deep domain security coverage. It is written for expert engineers, contributors, and security reviewers.

---

## 1. The Workbench Database (State Store)

Codex Security uses an SQLite-backed state store to ensure persistence, consistency, and repeatability of scans across stateless or ephemeral environments.

### Database Location and Isolation
The database is located at:
```text
CODEX_SECURITY_STATE_DIR/workbench.sqlite3
```
If the environment variable `CODEX_SECURITY_STATE_DIR` is not set, it defaults to platform-specific configuration directories (e.g., standard app data paths). To safeguard the host, this database is isolated from target repositories so that a scanned codebase cannot corrupt or inject arbitrary database payloads.

### Schema History and Table Layout
The database is version-controlled via progressive migrations defined inside `sdk/typescript/_bundled_plugin/scripts/workbench_schema.py`. It implements a relational structure that tracks workspaces, scans, active progress, findings, triage history, and multi-agent coordination.

Below is the complete database structure and the roles of each table:

```
                  ┌─────────────────┐
                  │   Workspaces    │
                  └────────┬────────┘
                           │ 1
                           │
                           │ 1..*
                  ┌────────▼────────┐
                  │     Scans       ◄───────────────────────────┐
                  └────┬───┬───┬────┘                           │
                       │   │   │                                │
             1..*      │   │   │ 1                              │
         ┌─────────────┘   │   └──────────────┐                 │
         │                 │ 1                │ 1               │
┌────────▼────────┐   ┌────▼─────────────┐   ┌▼─────────────────┴┐
│ Scan Artifacts  │   │  Scan Progress   │   │  Deep Scan Runs   │
└─────────────────┘   └──────────────────┘   └────────┬──────────┘
                                                      │ 1
                                                      │
                                                      │ 1..*
                                             ┌────────▼──────────┐
                                             │ Deep Scan Workers │
                                             └────────┬──────────┘
                                                      │ 1..*
                                                      │
                                             ┌────────▼──────────┐
                                             │  Dedup Worker In  │
                                             └───────────────────┘
```

#### 1. `workspaces`
Represents a configured target context (e.g., a specific folder, branch, or workspace session).
- **`id` (TEXT, PK)**: Unique workspace UUID.
- **`target_path` / `target_title` / `target_summary` (TEXT)**: Physical path and metadata of the workspace directory.
- **`default_scope` / `default_mode` (TEXT)**: Default scan parameters (e.g., standard, deep, diff).
- **`user_context` (TEXT)**: Arbitrary context rules, deployment facts, or focus areas supplied by the user.
- **`capability_preflight_json` (TEXT)**: Cached output from the most recent preflight evaluation.
- **`thread_id` (TEXT)**: Connects workspaces to specific conversation or API thread identifiers for UI coordination.

#### 2. `scans`
Represents an individual execution of a scan.
- **`id` (TEXT, PK)**: Unique scan identifier.
- **`workspace_id` (TEXT, FK)**: References `workspaces.id`.
- **`mode` (TEXT)**: Run mode, restricted to `standard`, `diff`, or `deep`.
- **`phase` (TEXT)**: Current active lifecycle phase: `preflight`, `threat_model`, `discovery`, `validation`, `attack_path`, or `reporting`.
- **`status` (TEXT)**: High-level status: `running`, `complete`, or `failed`.
- **`scan_dir` (TEXT, Unique)**: Sandbox directory on the local disk where intermediate artifacts (JSON contracts, raw logs) are saved.
- **`seal_manifest_digest` (TEXT)**: The cryptographic SHA-256 hash of the final `scan-manifest.json` file. This guarantees that once a scan is sealed, none of its artifacts can be modified.
- **`cost_json` (TEXT)**: Holds calculated LLM token usage and pricing estimates for budgeting controls.

#### 3. `scan_progress`
Maintains real-time metrics for UI progress bars.
- **`scan_id` (TEXT, PK, FK)**: References `scans.id`.
- **`review_items_total` / `review_items_completed` (INTEGER)**: Counter for file-level reviews.
- **`phase_items_total` / `phase_items_completed` (INTEGER)**: Fine-grained metrics for phase-specific ticks (e.g., validation checks, threat surfaces, or writeups).
- **`phase_progress_unit` (TEXT)**: Standard labels indicating what is being processed (`checks`, `threat_surfaces`, `candidate_findings`, `validated_findings`, `report_artifacts`).

#### 4. `scan_artifacts`
Cryptographically maps output files generated during the scan lifecycle.
- **`scan_id` (TEXT, FK)**, **`kind` (TEXT)**: Composite Primary Key. Kinds include `coverage`, `findings`, `manifest`, and `markdownReport`.
- **`path` (TEXT)**: Path relative to the workspace directory.

#### 5. `findings`
Represents a unique logical bug in the codebase, decoupled from individual scan executions.
- **`id` (TEXT, PK)**: Uniquely generated finding hash.
- **`fingerprint` (TEXT, Unique)**: Semantic and syntax signature. This allows findings to be tracked across edits, line shifts, and wording adjustments.
- **`identity_anchor` / `identity_instance` (TEXT)**: Code anchors (e.g., class/method boundaries) used to group recurring issues.

#### 6. `finding_occurrences`
Maps a general `finding` to a specific instance captured during a single `scan`.
- **`id` (TEXT, PK)**: Unique occurrence token.
- **`finding_id` (TEXT, FK)**: References `findings.id`.
- **`scan_id` (TEXT, FK)**: References `scans.id`.
- **`severity` / `confidence` / `remediation` (TEXT)**: Risk profile and direct fix instructions.
- **`details_json` (TEXT)**: Houses rich metadata, structural proofs, and control flow paths.

#### 7. `finding_locations`
Specific physical source code regions where the occurrence resides.
- **`occurrence_id` (TEXT, FK)**: References `finding_occurrences.id`.
- **`relative_path` (TEXT)**: File location relative to the repository root.
- **`start_line` / `end_line` (INTEGER)**: 1-indexed source bounds.
- **`role` (TEXT)**: Signifies the role of this location in the vulnerability (e.g., `source`, `sink`, `sanitizer`, `intermediary`).

#### 8. `finding_decisions`
An append-only historical audit trail for finding triage.
- **`occurrence_id` (TEXT, FK)**: References `finding_occurrences.id`.
- **`status` (TEXT)**: Status of the finding (`open` or `closed`).
- **`close_reason` (TEXT)**: Classified reason for closing: `already_fixed`, `wont_fix`, or `false_positive`.
- **`note` (TEXT)**: Freeform developer triage commentary.

#### 9. `finding_remediation_attempts`
Manages auto-patching and healing requests.
- **`request_id` (TEXT, PK)**: Remediate action UUID.
- **`occurrence_id` (TEXT, FK)**: References `finding_occurrences.id`.
- **`state` (TEXT)**: State machine tracking: `idle`, `requested`, `generated`, `applied`, `verifying`, `verified`, `failed`, or `superseded`.
- **`patch_path` / `patch_digest` (TEXT)**: File path to the patch patch and its cryptographic verification digest.

#### 10. `deep_scan_runs`
Maintains orchestrator coordinates for multi-pass scans.
- **`scan_id` (TEXT, PK, FK)**: References `scans.id`.
- **`status` (TEXT)**: Orcherstrator execution state (`running`, `succeeded`, `failed`, `canceled`).
- **`phase` (TEXT)**: Deep scanner stages: `setup`, `discovery`, `reducing`, `terminal`.
- **`workers` / `subagents` (INTEGER)**: Scale bounds for concurrent worker limits.
- **`consecutive_no_new` / `stop_after_no_new` (INTEGER)**: Variance-reduction thresholds that halt execution once new findings plateau (novelty saturation).

#### 11. `deep_scan_workers`
Executes individual discovery worker runs.
- **`id` (TEXT, PK)**: Worker ID.
- **`scan_id` (TEXT, FK)**: References `deep_scan_runs.scan_id`.
- **`kind` (TEXT)**: Worker profile (`setup`, `discovery`, `dedup`).
- **`merge_state` (TEXT)**: Deduplication lifecycle (`none`, `buffered`, `merging`, `merged`).

#### 12. `deep_scan_dedup_inputs`
Maps the input relations feeding deduplication workers.
- **`dedup_worker_id` (TEXT)**, **`discovery_worker_id` (TEXT)**: Direct links mapping outputs of parallel discovery workers into deduplication pipelines.

---

### Database Write Ownership and Mechanics

To protect database integrity and guarantee process isolation, database access follows strict rules of write ownership:

```text
[TS CLI / SDK] ────(Subprocess Wrapper: runWorkbench)────► [workbench_db.py] ────► [workbench.sqlite3]
                                                                  ▲
[Agent Threads] ───(Process Invocation)───────────────────────────┘
```

1. **The DB Manager (`workbench_db.py`)**:
   All read and write access to the SQLite file goes through `workbench_db.py`. This script implements robust row locking, transaction control, and retry logic (`SQLITE_RETRY_ATTEMPTS = 5`) to handle concurrent SQLite access without database corruption.

2. **The Host Layer (TypeScript SDK/CLI)**:
   The TypeScript process **never** queries SQLite directly. When registering a scan, recording progress, or triaging findings, the TypeScript runtime uses the `runWorkbench` utility (`sdk/typescript/src/runtime.ts`) to execute `workbench_db.py` subprocesses with structured, sanitized CLI parameters.

3. **LLM Agents and Sub-Agents**:
   Agents are strictly isolated from direct database connections. However, during runtime, the host maps necessary database state into standard files (such as `false_positive_feedback.json`) inside the agent's isolated `CODEX_HOME`.

   If an agent transitions state (e.g., completing discovery or validation), it communicates this via progress updates, which the parent orchestrator parses and commits to the database through the standard `workbench_db.py` interface.

---

## 2. Agent Skills Architecture

At the semantic reasoning layer, Codex Security relies on a modular architecture of **13 custom Agent Skills**. Each skill represents a system prompt, operational boundary, and strict contract.

### The 13 Agent Skills

| Skill Name | Purpose / Operational Boundary | Action & Workflow Role |
| :--- | :--- | :--- |
| **`security-scan`** | Standard, single-pass security audit of entire codebases or target folders. | Builds file scopes, triggers discovery, compact validation, and compact attack-path analysis in a single thread. |
| **`deep-security-scan`** | Multi-pass, variance-reducing analysis designed for exhaustive audits. | Orchestrates repeated parallel discovery workers, resolves multi-agent handoffs, and runs parent-side centralized validation/reporting. |
| **`security-diff-scan`** | Scans Git changes (working trees, branches, pull requests). | Limits finding discovery, validation, and attack-path analysis to changed files and surrounding code. |
| **`threat-model`** | Maps repository architecture, entrypoints, and trust boundaries. | Generates `threat_model.md` to feed structural attacker scenarios to validation and attack-path skills. |
| **`finding-discovery`** | Deep semantic scanning of file lists for security bugs. | Parses code blocks and records candidate occurrences into the raw finding ledger. |
| **`validation`** | Determines reportability, weeding out false positives. | Inspects context, analyzes code invariants, and flags findings as `reportable`, `false_positive`, or `deferred`. |
| **`attack-path-analysis`** | Traces complete data and control flow from source to sink. | Validates reachability, identifies missing sanitizers, and computes policy-compliant severity values. |
| **`vulnerability-writeup`** | Generates standard developer-friendly vulnerability reports. | Authors detailed descriptions, proof-of-concept scenarios, and remediation blueprints for individual findings. |
| **`propose-security-hardening`**| Designs architectural improvements for systemic security gaps. | Evaluates the overall finding collection to compile long-term security recommendations (`hardening.md`). |
| **`track-findings`** | Integrates finding outcomes with external ticketing tools. | Formats and pushes triage and discovery events to Jira, GitHub Security Advisories, or SARIF sinks. |
| **`triage-finding`** | Resolves user or automated feedback on findings. | Interchanges open/closed triage labels and saves reasoning in the database. |
| **`fix-finding`** | Proposes localized source code patches for findings. | Iterates on targeted git-merge diff files and generates remediations. |
| **`define-security-policy`** | Customizes security policies and priorities. | Formats security constraints, custom exclusion lists, and deployment assumptions into rules. |

---

### Standard vs. Deep Security Workflows

Codex Security executes scans via two distinct operational pipelines, each with different coordination and scaling behaviors.

```text
================== STANDARD SCAN WORKFLOW ==================
[Threat Model] ──► [File-by-File Discovery] ──► [Compact Validation] ──► [Compact Attack Path] ──► [Report Compilation]
(Single thread, fast, linear execution, low resource footprint)

==================== DEEP SCAN WORKFLOW ====================
                     ┌──► [Discovery Worker 1] ──┐
                     ├──► [Discovery Worker 2] ──┼──► [Deduplication] ──┐
                     └──► [Discovery Worker N] ──┘                      │
                                                                        ▼
[Report Generation] ◄── [Attack Path Analysis] ◄── [Centralized Validation] ◄── [Canonical Threat Model]
(Parallel workers, variance reduction, parent-agent coordination, exhaustive verification)
```

#### The Standard Scan Pipeline
1. **Initialize**: Validates targets, compiles the list of in-scope files (`in_scope_files.txt`), and generates the Threat Model.
2. **Discovery**: Reviews target files in a fast, sequential pass, collecting raw candidate findings directly into a standard `candidate_ledger.jsonl`.
3. **Compact Validation**: Validates the entire ledger in compact, non-parallelized mode, marking each candidate's status.
4. **Compact Attack Path**: Traces control flow for reportable findings, appending analysis details directly to candidate rows without fanning out to sub-agents.
5. **Finalize**: Compiles `scan-manifest.json`, `findings.json`, and `coverage.json`. Cryptographically seals the run.

#### The Deep Scan Pipeline
1. **Setup & Preflight**: Checks system constraints and requires deep native-v2 multi-agent configurations.
2. **Orchestrated Parallel Discovery**: Instead of a single pass, the deep scanner launches multiple parallel Codex Discovery Workers (`start_codex_security_deep_scan`). These workers iteratively search the code to catch non-deterministic findings.
3. **Deduplication**: Run deduplication workers (`dedup`) to cluster matching findings and eliminate redundant occurrences.
4. **Parent Handoff**: The discovery tool returns a terminal manifest (marked as `saturated` or `capped`). The parent orchestrator takes full ownership of the scan to ensure correctness.
5. **Centralized Validation & Attack Path**: The parent runs full-fledged validation and attack-path analysis over the complete, merged candidate set.
6. **Vulnerability Writeups**: One independent sub-agent is launched per unique finding to write extensive individual reports.
7. **Hardening Portfolio**: The parent runs the security-hardening skill to compile a holistic security roadmap.
8. **Seal**: Verification files are verified on disk, and `complete_codex_security_scan` is called to lock the database and sign the artifacts.

---

### Multi-Agent Orchestration and Concurrency Controls

To handle complex tasks without overflowing the context window of a single model call, Codex Security relies on a multi-agent model:

1. **The Parent Orchestrator**:
   Acts as the central coordinator. It maintains the global goal state, orchestrates execution phases, enforces budget limits (`cost.ts`), and interacts with the DB.

2. **File-Review and Discovery Sub-Agents**:
   When scanning massive codebases or large Git diffs, the discovery phase divides files across multiple file-review sub-agents. These sub-agents run in parallel and write temporary, structured ledger files under isolated numbered directories.

3. **The 1-to-1 Writeup Rule**:
   To prevent structural details of one bug from contaminating another, the system enforces a strict 1-to-1 writeup rule:
   - For every reportable finding, the orchestrator delegates to **exactly one dedicated sub-agent** running the `vulnerability-writeup` skill.
   - If a writeup sub-agent crashes or hangs, the parent catches the exception, retries the task once with a tighter prompt, and queues remaining writeups safely without failing the scan.

4. **Concurrent Scan Guards**:
   Before executing a heavy deep scan, the system checks the database for active runs (`scans_one_running_deep_per_owner_target` index). If concurrent deep scans are detected, it prompts the user, preventing system slowdowns or resource starvation.

---

## 3. Security Domain Coverage (Deep Dive)

Codex Security is designed by security engineers to provide highly thorough, end-to-end vulnerability coverage while maintaining a strict, verifiable security boundary.

### Static Parsing and Ranked Scoping (Non-LLM Assistance)
Passing a large repository directly to an LLM is slow and expensive. Codex Security solves this by using a hybrid engine:
- **`generate_rank_input.py`**: Executes static AST analysis across the codebase, identifying high-risk files (e.g., controllers, database handlers, authorization logic) and filtering out low-risk files (test scripts, asset folders, package files).
- **Prioritized Target Inventory**: The static parser outputs a prioritized target list. This allows the LLM agents to allocate their reasoning budget to high-yield files first, ensuring deep coverage even in massive codebases.

### Architectural Threat Modeling
Security is not just about local syntax errors; it is about architecture. The `threat-model` skill builds a baseline architectural threat model by analyzing:
- Custom security policy files and threat models loaded via `knowledge-base.ts` (extracting clean text from PDFs, Markdown, and Word files).
- Network entry points, serialization boundaries, and custom protocols.
- Attacker profiles and trust boundaries.

The generated threat model guides downstream validation and attack-path agents, focusing their analysis on actual architectural risks.

### Thorough Validation & False-Positive Triage
To minimize developer fatigue, Codex Security runs a rigorous multi-stage validation phase:
1. **Structural Code Check**: Validates syntax correctness and code constraints.
2. **Database Triage Lookup**: Matches findings against previous scans. If an occurrence has been closed as a `false_positive` or `wont_fix` in the past, the database registers this decision.
3. **Context Injection**: Triage context is packaged into `false_positive_feedback.json` and fed to the validation agent, preventing the system from re-reporting previously dismissed issues.

### Attack-Path Verification
For every surviving candidate, the `attack-path-analysis` skill attempts to construct a complete, verifiable attack chain:
- **Source**: Where user-controlled input enters the application.
- **Intermediaries**: How the input is routed, transformed, or stored (checking for missing or bypassable sanitizers).
- **Sink**: The vulnerable instruction (e.g., raw SQL query, subprocess call, shell execution, HTML renderer).

If a candidate lacks a reachable path, or is blocked by an immutable architectural check, the attack-path analysis suppresses or de-escalates the finding.

### Remediation, Patching, and Auto-Healing
Once a vulnerability is verified, Codex Security does not just report it—it helps fix it:
- **Patch Generation**: The `fix-finding` skill generates targeted git-merge diffs to remediate the vulnerability.
- **On-Disk Healing Verification**: The system is capable of verifying generated patches by compiling the target codebase or running test suites in the background, ensuring the proposed patch resolves the vulnerability without breaking functionality.
- **Sealing and Compliance**: The final `scan-manifest.json` is completed, capturing full evidence, code lines, severities, and the cryptographic hashes of every file reviewed. The database seals this record, producing a tamper-proof artifact ready for CI/CD gates, compliance audits, and security tracking.
