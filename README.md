# Skill Scout

**Version 1.2.0 — public edition. Prepared for review; not published.**

A manual instructions skill for Codex that finds existing agent skills and ready-made solutions, reviews primary sources without executing candidates, and separates **task fit** from **reliability**.

It checks built-in/installed capabilities first, attempts skills.sh and SkillsMP plus official OpenAI/Anthropic sources, then reviews concrete repositories. Six evidence scales, unknown-value intervals, and critical-risk vetoes make the limits visible. Popularity alone does not determine the recommendation.

## Package

- [SKILL.md](SKILL.md): entrypoint and workflow.
- [agents/openai.yaml](agents/openai.yaml): Codex UI metadata.
- [references/rubric.md](references/rubric.md): six scales, two results, unknown intervals, veto.
- [references/configuration.md](references/configuration.md): parameters and eight output formats.

No executable scripts, background services, API credentials, or bundled third-party code are included. The host agent performs research using its available tools. This is not a CLI, autonomous crawler, parameter parser, or document converter.

## Installation after publication

**License pending before publication.** No license grant is specified in this review package; the owner must select a license before public distribution. A repository URL will be added only after publication. No public owner/repository is assumed here.

Once an authorized source URL is available, use your Codex environment's supported skill installer with **the actual published repository URL and skill path**, or manually copy this package's `skill-scout` folder into your environment's supported skills directory. Preserve its relative layout and follow the current host documentation. Do not overwrite another installed version without reviewing the difference. This package does not include an installer or require running any candidate code.

## Usage

`Use $skill-scout to find a skill for analyzing local interview transcripts. Required: no external upload; environment: Codex on macOS; mode: quick; top_n: 3; extra_cost: 0; formats: table.`

RU example: `Используй $skill-scout: найди навыки для анализа локальных интервью без отправки файлов наружу; mode: quick; top_n: 3; result_language: ru; formats: table.`

By default, the skill first proposes the task, environment, mode, shortlist limit, budget, time, language, format, and saving settings, then asks “Start with these settings or change them?” It waits for your answer before research. Choose “Change settings” for one question at a time. Even complete settings are confirmed once. To explicitly skip this dialogue for one run: `$skill-scout find skills for my task; startup: direct; use these settings and begin`. Continuing a search or converting its output does not restart setup.

To inspect defaults without searching: `Show Skill Scout settings.`

Defaults: English output, normal search, up to three reviewed options, no new expenditure preferred, compact chat comparison. Parameters may be ordinary language or optional YAML/JSON notation. Settings are interpreted by the host agent; there is no executable validation interface.

## What the result means

| Result | Meaning |
|---|---|
| Task fit | Scale 1: fit to the requested outcome, environment, and budget |
| Reliability | Equal-weight summary of scales 2–6; partial evidence produces an interval and coverage |
| Static review complete | Relevant instructions/code/dependencies inspected within the stated scope; no veto found |
| Execution verified | Requires separate authorization and actual version/environment/scenario evidence |

A missing review is unknown, not a zero. A critical risk excludes a candidate regardless of averages. A recommendation does not authorize installation, data transfer, spending, publication, new access, or persistent services.

## Environment and limitations

Codex is the intended host. The instructions are portable text, but Claude Code and other hosts have **not** been end-to-end verified. No cross-host compatibility guarantee is made.

Research requires available read-only web/search access or equivalent connectors. Site availability, authentication, rate limits, search indexing, and model judgment affect coverage. Inaccessible mandatory sources must be disclosed. Static inspection is not malware certification and cannot establish successful runtime behavior.

Supported requested formats are chat, table, Markdown, JSON, CSV, PDF, DOCX, and native Google Doc. File/document outputs require tools or adapters available in the target environment and an authorized destination. No installed document plugins are assumed. If an adapter is missing, the agent must report the unmet format instead of claiming delivery. Multi-page reports prefer N / M numbering with rendered checks.

## Validation status

Preparation checks cover static package structure, local Markdown links, privacy-marker scanning, parsing of the synthetic JSON example, rubric arithmetic examples, YAML metadata, and the bundled Codex skill-creator quick validator. These checks do not prove host skill discovery, live research quality, runtime security, document export, or behavior across hosts. No candidate installation/execution or end-to-end host test is claimed. Published at [Uexpert-ru/skill-scout](https://github.com/Uexpert-ru/skill-scout) under the [MIT License](LICENSE). Catalog indexing is not yet confirmed.

The synthetic JSON fragment documents output structure and interval arithmetic; it is not research evidence or a recommendation. No private plans, chats, reports, exports, or evaluation fixtures are bundled.
