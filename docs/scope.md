# 🪶 Joyce Module Scope

Joyce is a geo-gaussian capability module for prose composition and document style. It is named after James Joyce, the Irish writer. This document records the agreed initial scope from SDD-030 before implementation begins.

## 🎯 Purpose and status

Joyce provides deterministic document-style checks, stable rule reporting and professor-style agent skills for project-authored Markdown documents. It complements the other modules:

- Panini owns spelling, orthography and language correctness.
- Bjarne owns code quality, engineering practices and code review.
- The future security module owns sensitive-information and security auditing, including redaction.
- Gutenberg owns document rendering and PDF generation.
- `sdd-template` and `.github` own SDD process, policy and repository automation.

Joyce is currently in the `seed` profile. Implementation begins after this scope is accepted; the first public release will be `v0.1.0`.

## 🧭 Responsibility boundaries

### ✅ Joyce owns

- Deterministic prose-composition and document-style rules for Markdown documents, including headings, tables of contents, diagrams, mathematics, pseudocode and code-block presentation.
- Stable Joyce rule identifiers, severity policy, configuration parsing, baselines, deterministic report ordering and machine-readable output.
- A read-only document checker that parses Markdown into a source-located syntax tree without rendering or executing code.
- Professor-style skills covering document composition, structure and presentation.
- Document-style validation for headings and table-of-contents consistency within project-authored Markdown.

### 🚫 Joyce does not own

- **Sensitive-information and security auditing:** secret detection, redaction, credential scanning, private-data detection and security policy belong to the separate security-audit module. Sensitive-information, redaction and security checks are not part of Joyce, and Joyce MUST NOT imply that prose or style checks provide that guarantee.
- **Spelling, orthography and language correctness:** Panini.
- **Code quality, architecture and engineering review:** Bjarne, including inline-program, complexity, code-size and dependency-hygiene checks.
- **Formatting and layout:** native formatters and `.editorconfig` conformance, including line length, indentation, tab width, line endings, final newlines and trailing whitespace; Bjarne owns that enforcement.
- **Document rendering, PDF generation and rendering verification:** Gutenberg, including themes, stylesheets, fonts, browser rendering, rendered output verification and PDF layout checks.
- **Repository-wide link and badge validation:** remains repository documentation tooling unless later scoped as a reviewed Joyce rule.
- **Ticket, phase, pull-request and repository-process automation:** `sdd-template` and `.github`.
- **AI/LLM prose-review services:** out of scope for the initial module; Joyce remains deterministic and requires no API keys or paid review service.

## 📚 Rule families

Initial rule families are deliberately narrow and deterministic. Subjective prose quality remains primarily skill guidance until evidence supports a low-noise rule.

- **Headings (`headings`):** require a relevant emoji in Markdown headings at levels 1–3, enforce valid heading hierarchy without skipped levels, and report deterministic locations for corrections.
- **Tables of contents (`table-of-contents`):** require a table of contents in large documents above a configured heading threshold and verify that its entries match document headings and anchors. The required rule is an error by default.
- **Diagrams (`diagrams`):** encourage diagrams for clearer explanation, support Mermaid and D2 diagram fences, require declared diagram fencing and keep diagram source reviewable. Mermaid is the initial preferred format; D2 support MUST be implemented at the first occurrence where Mermaid capabilities are insufficient, and D2 may become preferred if GitHub adds native rendering or SVG generation automation exists. Diagrams and images must include captions or accessible alt text where the document format supports it. Additional diagram languages beyond Mermaid and D2 remain deferred.
- **Mathematics (`mathematics`):** enforce consistent KaTeX-compatible LaTeX delimiters for formulas and distinguish inline mathematics from fenced blocks.
- **Pseudocode (`pseudocode`):** represent new or abstract algorithms in clearly fenced pseudocode blocks distinct from executable language examples.
- **Code blocks (`code-blocks`):** require fenced blocks with declared language labels for non-transient examples, keep examples separate from explanatory prose and avoid ambiguous unlabelled blocks.
- **Prose composition (`prose`):** include deterministic prose-composition metrics such as sentence length (roughly 15–20 words in prose and tighter in procedures), paragraph density and readability scores, plus terminology consistency where a project provides canonical terms. Each metric is evaluated and enabled one rule at a time with its own severity, threshold and exclusions; no combined readability score gates documents. Prose metrics are opt-in (`severity: off`) until pilot evidence justifies defaults.

## ✍️ Technical writing principles

Joyce's rules and skills apply these principles to project-authored documentation.

### 🎯 Design around the reader and their task

- Define who is reading (developer, operator or non-technical stakeholder) and what they need to accomplish before choosing headings.
- Put prerequisites before actions and separate conceptual background, step-by-step procedures and reference material so readers can find one answer without reading everything.

### ✍️ Write for clarity, not cleverness

- Use plain English, active voice and direct verbs, including imperatives for instructions, instead of stiff prose or unnecessary jargon.
- Keep sentences short: roughly 15–20 words in prose and tighter in procedures. Define acronyms and new terms the first time they appear.

### 🧭 Make the layout scannable

- Use a clear heading hierarchy, short paragraphs focused on one idea, bulleted lists or tables for enumerations, and numbered lists where one step equals one action.
- Support abstract claims with concrete examples, snippets or well-labelled diagrams, including alt text or accessible text for images and diagrams.

### 🔁 Enforce consistency across the doc set

- Use one term per concept and avoid ambiguous synonyms; keep casing, formatting and tone uniform.
- Anchor documents to a shared style guide, such as the UK Home Office guidance on writing effective documentation or a team-specific manual such as the Strapi 12 Rules of Technical Writing, so edits blend in seamlessly.

### ✅ Verify accuracy and build for maintenance

- Walk through steps as a first-time user, and perform technical and copy reviews after a fresh break rather than relying on memory.
- Assign ownership, link to canonical sources instead of duplicating volatile details, and update documentation alongside release or system changes so it stays trustworthy.

Deterministic rules cover measurable principles where reliable, including heading hierarchy, table-of-contents consistency, sentence length, paragraph density, readability and diagram or code presentation. Contextual guidance such as reader-and-task framing, active voice, acronym definitions, style-guide consistency and fresh-break maintenance reviews is delivered through Joyce's agent skills and documentation review.

## 🎛️ Configuration and overrides

Module defaults live in `config/joyce.yaml` and ship with each pinned release. Repositories may add an optional root `joyce.yaml`; configuration precedence is module defaults, then repository configuration, then CLI or action inputs.

The initial default rules are:

```yaml
rules:
  headings:
    emoji:
      severity: error
    hierarchy:
      severity: error
  table-of-contents:
    required:
      severity: error
      min-headings: 10
  diagrams:
    language:
      severity: warn
      allowed:
        - mermaid
        - d2
  mathematics:
    delimiters:
      severity: warn
  pseudocode:
    language:
      severity: warn
  code-blocks:
    language:
      severity: warn
  prose:
    sentence-length:
      severity: off
    paragraph-density:
      severity: off
    readability-score:
      severity: off
```

- Heading emoji, heading hierarchy and required table-of-contents errors are enabled by default.
- Diagram, mathematics, pseudocode and code-block presentation rules are configurable and remain advisory or opt-in until pilots calibrate thresholds.
- Prose-composition metrics are included with `severity: off` initially; each metric's severity, threshold and exceptions are evaluated individually during pilots.
- `.editorconfig` remains canonical for layout and formatting settings; Joyce configuration does not duplicate line length, indentation or whitespace settings.
- Baselines are repository-owned and committed separately from module defaults and rule configuration. Existing findings are recorded up to their current baseline, may not grow, and stale entries must be removed.
- Repository configuration contains only deviations; consumers MUST NOT copy module defaults or duplicate shared configuration.

## 🖥️ CLI and action contract

The local check command is:

```sh
joyce check --root <repository>
```

- Read-only by default; no automatic fixes.
- Optional `--config <path>` selects a repository configuration relative to the repository root.
- `--format text|sarif` selects the output format; `text` is the default and `sarif` emits SARIF 2.1.0.
- Optional `--output <path>` writes the selected report to a file instead of stdout. Relative paths resolve from the repository root; missing parent directories are created; exit status still reflects findings.
- Deterministic diagnostics with stable rule identifiers, locations, severities and rationale.
- Exit codes: `0` clean, `1` findings or failed gate, `2` invalid input, configuration or unavailable required tool.
- Baseline support for incremental adoption of existing findings.
- The shared hook dispatcher supports check modules with module-specific commands; Joyce uses `joyce check --root <repo>`.

## 🧩 Entry points and releases

- **Local CLI:** `joyce check --root <repository>`.
- **Composite action:** `geo-gaussian/joyce/actions/check@<tag>` after implementation, following the shared composite action contract.
- **Reusable workflow compatibility:** `geo-gaussian/joyce/.github/workflows/check.yaml@<tag>` as a job-level entry point where needed.
- **Release schedule:** semantic-versioned immutable tags following `MODULES.md`; `v0.1.0` only after the CLI, first checks, default configuration, baselines and tests pass. Release notes record new rules, thresholds, supported Markdown features and migration steps.

## 🧠 Parsing and document support

Joyce uses a pinned Markdown parser with source positions and a deterministic rule engine. Initial support targets project-authored Markdown (`.md` and `.markdown`) using CommonMark and the GitHub-flavoured features required by the initial rules, including ATX headings, fenced code blocks, tables, task lists, links and mathematics delimiters.

- Markdown parsing does not render HTML/PDF or execute code.
- Generated files, dependency directories, fixtures and managed Spec Kit assets are excluded by default.
- Joyce supports Markdown only for now. reStructuredText, AsciiDoc and other document formats are not supported and MUST be reported as skipped or unsupported, not silently presented as passing.
- Exact parser and Markdown feature support is documented, pinned and tested before release.

## 🧑‍🏫 Agent skills

Joyce publishes professor-style skills from `skills/<skill-name>/SKILL.md` following the shared [module conventions](https://github.com/geo-gaussian/.github/blob/main/MODULES.md#-agent-skills), installed under `.agents/skills/joyce-<skill-name>/`. Initial skill authoring is tracked in [JOYCE-009](https://github.com/geo-gaussian/joyce/issues/9) after this scope confirms boundaries and entry points.

Initial skills cover:

- emoji headings at levels 1–3 and heading hierarchy;
- tables of contents in large documents;
- diagrams for clearer explanation;
- LaTeX and mathematical formulas;
- pseudocode for new or abstract algorithms;
- separate code blocks for non-transient examples;
- reader-centred structure, prerequisites-first procedures and clear task separation;
- plain-language clarity, active voice and first-use acronym definitions;
- scannable layout, concrete examples, accessible diagrams and code presentation;
- terminology consistency, shared style guides and accuracy or maintenance reviews;
- prose composition and readability guidance where it supports the deterministic prose metrics.

Skills teach composition and judgement, reference `joyce check --root .`, `joyce.yaml` and `actions/check`, and keep deterministic checks as the enforcement layer.

## 🧪 Pilots and rollout

- Initial pilots: `joyce` itself (self-hosting), `bjarne` module documentation and `sdd-template` documentation.
- Pilot criteria: deterministic output on representative Markdown, low false-positive rate, useful baseline behaviour and acceptable runtime.
- Migrate or replace duplicated documentation-style scripts only after Joyce proves parity for each rule; preserve existing documents and baselines during migration.
- Repository-wide Markdown link and badge validation remains separate documentation tooling unless later included through a reviewed scope update.

## 🌱 Deferred decisions

- Automatic fix mode; the CLI remains read-only for now.
- Additional diagram languages beyond Mermaid and D2.
- Pilot-calibrated default thresholds and severities for individual prose-composition metrics.

## 🔗 Related documents

- [Module conventions](https://github.com/geo-gaussian/.github/blob/main/MODULES.md)
- [Constitution](./.specify/memory/constitution.md)
- [SDD-030 scope ticket](https://github.com/geo-gaussian/sdd-template/issues/30)
- [SDD-032 module skills](https://github.com/geo-gaussian/sdd-template/issues/32)
- [SDD-034 security audit module](https://github.com/geo-gaussian/sdd-template/issues/34)
- [Bjarne module scope](https://github.com/geo-gaussian/bjarne/blob/main/docs/scope.md)
