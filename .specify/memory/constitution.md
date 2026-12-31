# 🧭 Joyce Constitution

## 🧱 Core Principles

### 🛡️ I. Safety First

Joyce reviews documents and repository guidance without damaging the consumer repository, its history or its secrets. Checks and skills MUST NOT modify files unless an explicit write or fix mode is requested, MUST NOT expose credentials or sensitive content in diagnostics, and MUST treat checked content as untrusted input. Sensitive-information and security auditing is outside Joyce's scope and belongs to a separate capability module; Joyce MUST NOT imply that prose or style checks provide that guarantee.

### 🧩 II. Testable Seams

Document discovery, Markdown parsing, style rules and report rendering MUST sit behind narrow boundaries that can be tested with deterministic document fixtures. CLI, action and skill entry points MUST remain thin wrappers over shared rule definitions. External tools or network access MUST be isolated or avoided so document checks can run reproducibly without a live service.

### ✅ III. Evidence Over Assertion (NON-NEGOTIABLE)

Every changed rule MUST include focused positive and negative fixtures, including failure cases. Included executable packages MUST reach 100% statement coverage unless an explicit exclusion and rationale are recorded. Claims about supported Markdown features, tools or document conventions MUST be verified by tests or reviewed documentation; advisory style guidance MUST be distinguishable from enforced findings.

### 📐 IV. Deterministic and Reversible Design

Identical inputs and rule versions MUST produce deterministic diagnostics in stable order with stable identifiers and severities. Any automatic fix MUST be explicit opt-in and reviewable, preserving user content by default. Rule metadata, profiles and configuration MUST be versioned so documents and checks can be migrated deliberately.

### ⚙️ V. Technology and Platform Constraints

The module uses pinned Bun and strict TypeScript tooling with dependency lifecycle scripts disabled. Supported document types, Markdown features and pinned toolchains MUST be documented; unverified features MUST NOT be presented as supported. The module is public and MUST NOT contain consumer-specific content, credentials or sensitive information.

### ♻️ VI. DRY (Don't Repeat Yourself)

Document rules, style profiles, skills and checks MUST each have one canonical home in Joyce. Reuse Panini for language correctness and the future security-audit module for sensitive-information policy, and cross-reference other modules rather than duplicating their rules. Reuse existing Markdown parsing and formatting tools where they are sufficient instead of reimplementing them.

### 🧭 VII. KISS (Keep It Simple and Straightforward)

Prefer small, explicit document-style rules and concise, actionable guidance over large custom rule engines or elaborate configuration. Skills MUST be concise and context-efficient, keeping detailed background in module documentation. Complexity MUST have a present need and a maintenance owner.

### 🌱 VIII. YAGNI (You Aren't Gonna Need It)

Implement only the prose and document-style rules approved through the module scope and reviewed requirements. Do not add speculative checks, style profiles, export formats or plugin surfaces before a real consumer need and test plan exist. Future ideas belong in the module scope, tickets or specifications.

## ⚖️ Governance and Amendment Rules

This constitution governs how work is done in this repository; the BRD and reviewed specifications govern required behaviour. `AGENTS.md`, `CONTRIBUTING.md` and `DEVELOPMENT.md` provide day-to-day guidance and MUST remain consistent with this document. Generic SDD, ticket, pull-request, style and quality-check procedures live in those documents and the `sdd-template` conventions rather than being duplicated here.

Merge authority rests with the maintainer. Agents and automation MUST open a pull request and stop there: passing checks make a pull request ready for review, not complete. Agents MUST NOT merge, squash, rebase or otherwise land a pull request, and MUST NOT push to the default branch unless the maintainer explicitly authorises it.

Amendments MUST be proposed by pull request against `.specify/memory/constitution.md`, reviewed and ratified by the maintainer. Version numbers follow semantic versioning: MAJOR for a removed or redefined principle, MINOR for a new principle or materially expanded obligations, and PATCH for clarifications that change no obligation. Every pull request MUST state compliance with these principles and justify any deviation; unresolved violations block merge.

**Version**: 1.0.0 | **Ratified**: 2026-12-31 | **Last Amended**: 2026-12-31
