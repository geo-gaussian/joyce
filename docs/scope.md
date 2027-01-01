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

- **Sensitive-information and security auditing:** secret detection, redaction, credential scanning, private-data detection and security policy belong to the separate security-audit module. Joyce MUST NOT imply that prose or style checks provide that guarantee.
- **Spelling, orthography and language correctness:** Panini.
- **Code quality, architecture and engineering review:** Bjarne, including inline-program, complexity, code-size and dependency-hygiene checks.
- **Formatting and layout:** native formatters and `.editorconfig` conformance, including line length, indentation, tab width, line endings, final newlines and trailing whitespace; Bjarne owns that enforcement.
- **Document rendering and PDF generation:** Gutenberg, including themes, stylesheets, fonts and browser rendering.
- **Repository-wide link and badge validation:** remains repository documentation tooling unless later scoped as a reviewed Joyce rule.
- **Ticket, phase, pull-request and repository-process automation:** `sdd-template` and `.github`.
- **AI/LLM prose-review services:** out of scope for the initial module; Joyce remains deterministic and requires no API keys or paid review service.

## 📚 Rule families

Initial rule families are deliberately narrow and deterministic. Subjective prose quality remains primarily skill guidance until evidence supports a low-noise rule.

- **Headings (`headings`):** require a relevant emoji in Markdown headings at levels 1–3, enforce valid heading hierarchy without skipped levels, and report deterministic locations for corrections.
- **Tables of contents (`table-of-contents`):** optionally require a table of contents in large documents above a configured heading threshold and verify that its entries match document headings and anchors.
- **Diagrams (`diagrams`):** encourage diagrams for clearer explanation, default to Mermaid fences, allow configured diagram languages and require declared diagram fencing.
- **Mathematics (`mathematics`):** enforce consistent KaTeX-compatible LaTeX delimiters for formulas and distinguish inline mathematics from fenced blocks.
- **Pseudocode (`pseudocode`):** represent new or abstract algorithms in clearly fenced pseudocode blocks distinct from executable language examples.
- **Code blocks (`code-blocks`):** require fenced blocks with declared language labels for non-transient examples, keep examples separate from explanatory prose and avoid ambiguous unlabelled blocks.

Broader prose-composition rules such as sentence-length or paragraph metrics are deferred until pilot evidence shows they are useful, deterministic and low-noise.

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
      severity: off
      min-headings: 10
  diagrams:
    language:
      severity: warn
  mathematics:
    delimiters:
      severity: warn
  pseudocode:
    language:
      severity: warn
  code-blocks:
    language:
      severity: warn
```

- Headings and hierarchy errors are enabled by default.
- Table-of-contents, diagram, mathematics, pseudocode and code-block presentation rules are configurable and remain advisory or opt-in until pilots calibrate thresholds.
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
- Detected document formats without an enabled parser MUST be reported as skipped or unsupported, not silently presented as passing.
- Exact parser and Markdown feature support is documented, pinned and tested before release.

## 🧑‍🏫 Agent skills

Joyce publishes professor-style skills from `skills/<skill-name>/SKILL.md` following the shared [module conventions](https://github.com/geo-gaussian/.github/blob/main/MODULES.md#-agent-skills), installed under `.agents/skills/joyce-<skill-name>/`. Initial skill authoring is tracked in [JOYCE-009](https://github.com/geo-gaussian/joyce/issues/9) after this scope confirms boundaries and entry points.

Initial skills cover:

- emoji headings at levels 1–3 and heading hierarchy;
- tables of contents in large documents;
- diagrams for clearer explanation;
- LaTeX and mathematical formulas;
- pseudocode for new or abstract algorithms;
- separate code blocks for non-transient examples.

Skills teach composition and judgement, reference `joyce check --root .`, `joyce.yaml` and `actions/check`, and keep deterministic checks as the enforcement layer.

## 🧪 Pilots and rollout

- Initial pilots: `joyce` itself (self-hosting), `bjarne` module documentation and `sdd-template` documentation.
- Pilot criteria: deterministic output on representative Markdown, low false-positive rate, useful baseline behaviour and acceptable runtime.
- Migrate or replace duplicated documentation-style scripts only after Joyce proves parity for each rule; preserve existing documents and baselines during migration.
- Repository-wide Markdown link and badge validation remains separate documentation tooling unless later included through a reviewed scope update.

## 🌱 Deferred decisions

- Broader deterministic prose-composition metrics such as sentence length, paragraph density and readability scores.
- Additional document formats beyond Markdown, such as reStructuredText or AsciiDoc.
- Automatic fix mode.
- Rendering verification and PDF layout checks, which belong to Gutenberg.
- Sensitive-information, redaction and security checks, which belong to the future security module.
- Additional diagram languages beyond Mermaid and configured alternatives.

## 🔗 Related documents

- [Module conventions](https://github.com/geo-gaussian/.github/blob/main/MODULES.md)
- [Constitution](./.specify/memory/constitution.md)
- [SDD-030 scope ticket](https://github.com/geo-gaussian/sdd-template/issues/30)
- [SDD-032 module skills](https://github.com/geo-gaussian/sdd-template/issues/32)
- [SDD-034 security audit module](https://github.com/geo-gaussian/sdd-template/issues/34)
- [Bjarne module scope](https://github.com/geo-gaussian/bjarne/blob/main/docs/scope.md)
