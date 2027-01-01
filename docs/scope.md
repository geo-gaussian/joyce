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
- **Diagrams (`diagrams`):** encourage diagrams for clearer explanation, support Mermaid and D2 diagram fences, require declared diagram fencing and keep diagram source reviewable. `diagrams.fence-language` validates diagram fence tags against the allowed `mermaid` and `d2` languages; `diagrams.fence-language` is an error by default. Mermaid is the initial preferred format; D2 support MUST be implemented at the first occurrence where Mermaid capabilities are insufficient, and D2 may become preferred if GitHub adds native rendering or SVG generation automation exists. Diagrams and images must include captions or accessible alt text where the document format supports it. Additional diagram languages beyond Mermaid and D2 remain deferred.
- **Mathematics (`mathematics`):** enforce consistent KaTeX-compatible LaTeX delimiters for formulas and distinguish inline mathematics from fenced blocks. The delimiter rule is an error by default. Authors SHOULD be confident about using mathematical formulas and expressions when they make a concept clearer or more precise, while keeping notation consistent and accessible.
- **Pseudocode (`pseudocode`):** represent new or abstract algorithms in clearly fenced pseudocode blocks distinct from executable language examples. `pseudocode.fence-language` allows the `pseudocode` and `algorithm` fence languages and is an error by default.
- **Code blocks (`code-blocks`):** require fenced blocks with declared language labels for non-transient examples, keep examples separate from explanatory prose and avoid ambiguous unlabelled blocks. `code-blocks.fence-language` requires non-diagram and non-pseudocode fences to declare a language tag, with an optional allowed-language list.
- **Prose composition (`prose`):** deterministic prose-composition metrics including sentence length, paragraph density, readability scores and terminology consistency where a project provides canonical terms. Each metric has its own severity, threshold and exclusions; no combined readability score gates documents. Sentence length, paragraph density and readability score are enforced as errors by default with configurable thresholds.
  - **Sentence length:** count Unicode words with deterministic sentence splitting on `.`, `!` and `?`. Default limits are 20 words in prose and 15 words in numbered procedure steps; headings, code blocks, inline code, URLs, tables and front matter are excluded.
  - **Paragraph density:** limit prose paragraphs to five sentences before a structural break; lists, code blocks, tables and headings are excluded.
  - **Readability score:** use a named deterministic formula, initially Flesch Reading Ease with a minimum score of 50. The formula is language-aware; English formulas do not apply directly to other languages, so another language requires an explicit compatible formula configuration before enforcement.

## ✍️ Technical writing principles

Joyce adopts the [Strapi 12 Rules of Technical Writing](https://handbook.strapi.io/user-success-manual/12-rules-of-technical-writing) as its shared technical-writing reference, adapted to British English and geo-gaussian conventions. Organisation and repository conventions take precedence where they differ, including mandatory relevant emojis on project-authored Markdown headings at levels 1–3 and accessible alt text for illustrations.

1. **Remember your audience but do not assume anything.** Document the obvious.
2. **Do not try reinventing the wheel.** What you write must blend in, never step out.
3. **Adopt a direct and neutral tone.** No jokes, no random emojis, no funny GIFs.
4. **Stick to simple English.** A reader should not need a dictionary to understand documentation.
5. **Write concise, straight-to-the-point content** with short sentences separated into sections.
6. **Never say something is "easy" or "difficult".**
7. **Make sure directions are displayed in numbered lists.** One step equals one action.
8. **Replace enumerations with bullet lists and complex lists with tables.**
9. **Keep away from ambiguous pronouns and abbreviations,** and use acronyms sparingly.
10. **Take advantage of the power of illustrations.** Screenshots and schemas are sometimes better than long sentences.
11. **Avoid using pronouns too much.**
12. **Do not overuse capital letters and bold.** Use proper content formatting instead.

Quick review checklist before documentation review:

- Headings are meaningful; sections are short and sentences are concise.
- Numbered steps are used for procedures; bullet lists are used for unordered items.
- Terminology is consistent, ambiguity is avoided and acronyms are defined once.
- Useful visuals are included where they clarify a concept and have accessible text.
- Commands, file paths and code identifiers are wrapped in backticks.

Deterministic rules cover measurable principles where reliable, including heading hierarchy, table-of-contents consistency, sentence length, paragraph density, readability, terminology consistency and code or diagram presentation. Contextual guidance such as audience awareness, tone, simple English, subjective-difficulty wording, pronoun use, illustrations and formatting restraint is delivered through Joyce's agent skills and documentation review.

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
    fence-language:
      severity: error
      allowed:
        - mermaid
        - d2
  mathematics:
    delimiters:
      severity: error
  pseudocode:
    fence-language:
      severity: error
      allowed:
        - pseudocode
        - algorithm
  code-blocks:
    fence-language:
      severity: warn
  prose:
    sentence-length:
      severity: error
      max-words: 20
      procedure-max-words: 15
    paragraph-density:
      severity: error
      max-sentences: 5
    readability-score:
      severity: error
      metric: flesch-reading-ease
      min-score: 50
```

- Heading emoji, heading hierarchy and required table-of-contents errors are enabled by default.
- Diagram fence language, mathematics delimiter and pseudocode fence language rules are errors by default. Code-block presentation and remaining diagram, mathematics or pseudocode presentation rules are configurable and remain advisory or opt-in until pilots calibrate thresholds.
- Sentence length, paragraph density and readability score are enforced as errors by default with the documented thresholds; each threshold and exclusion remains configurable individually. Thresholds are exercised against pilot repositories using baselines rather than hidden in implementation.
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
- confident and appropriate use of LaTeX mathematical formulas and expressions when they clarify a concept;
- pseudocode for new or abstract algorithms;
- separate code blocks for non-transient examples;
- audience-aware, neutral and concise technical writing from the 12 Rules of Technical Writing;
- structured procedures with numbered steps and lists or tables for enumerations;
- simple English, clear terminology, restrained abbreviations, pronouns, capitals and bold formatting;
- illustrations and screenshots where useful, with accessible text;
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
- Pilot-calibrated default thresholds and exclusions for individual prose-composition metrics.

## 🔗 Related documents

- [Module conventions](https://github.com/geo-gaussian/.github/blob/main/MODULES.md)
- [Constitution](./.specify/memory/constitution.md)
- [SDD-030 scope ticket](https://github.com/geo-gaussian/sdd-template/issues/30)
- [SDD-032 module skills](https://github.com/geo-gaussian/sdd-template/issues/32)
- [SDD-034 security audit module](https://github.com/geo-gaussian/sdd-template/issues/34)
- [Bjarne module scope](https://github.com/geo-gaussian/bjarne/blob/main/docs/scope.md)
