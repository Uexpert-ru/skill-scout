# Settings and output formats

Settings apply to this run or an explicitly named series, without persistent configuration or a new service. Ordinary language is sufficient; YAML/JSON is optional notation for the agent, not an executable interface.

## Parameters

| Parameter | Default and meaning |
|---|---|
| `startup` | `ask`: required startup check; `direct` only when explicitly requested for this run |
| `goal` | User outcome from context; if absent, show settings and clarify the goal before research |
| `required_features` | From the request; distinguish required from optional |
| `environment` | Known agent, OS, and verified available tools; label unknowns |
| `extra_cost` | `0`: prefer existing tools without new purchases/subscriptions/API expense; model/subscription usage is separate |
| `mode` | `normal`; also `quick`, `deep` |
| `top_n` | `3`; positive integer, maximum final shortlist size, not a filling quota |
| `time_limit_minutes` | Unset; positive number, best effort, no promise of complete coverage |
| `result_language` | `en` unless the user chooses another language |
| `query_languages` | English and languages relevant to the task; output language does not constrain source reading |
| `additional_sources` | Empty; supplement mandatory catalogs, official sources, and primary repositories |
| `formats` | `[chat]`; may request multiple formats |
| `detail` | `brief`; also `normal`, `detailed`; brevity retains all six scales, reasons, and limits |
| `project`, `folder`, `save_target` | Confirmed context or unset; saving requires a necessary, authorized exact destination |

Equivalent natural-language settings are valid. A positive budget is a search constraint, not permission to spend. With `startup=ask`, show task, environment/unknowns, mode, top_n, extra cost, time limit, language, format, saving, and material assumptions briefly. Ask “Start with these settings or change them?” with choices “Start with proposed settings” / “Change settings”; wait for an actual answer even if all parameters were supplied. Silence or a preselected choice is not an answer. No web search, catalog browsing, or scoring before it. If changes are requested, ask one decisive question at a time, summarize, then ask to start. Explicit `startup=direct` / “start immediately without questions” bypasses this dialogue for the current run only. Do not restart setup for continuation, an answer, or format conversion; check only affected settings after a material scope change. Use available `request_user_input_async` or ordinary chat and wait; no new service, timers, or persistent memory. Clean JSON/CSV applies to the final result; keep the startup question separate and include settings in the final data. Settings-only requests remain previews without research.

Flag conflicts such as chat-only plus save PDF; clarify dependent delivery while continuing independent permitted research after the startup answer. Do not silently interpret invalid top_n, unknown formats, or a negative time limit. Propose a default and wait if replacement changes material intent. Parameters never override sources, veto, or authorization.

## Search modes

| Mode | Discovery guideline if available | Breadth |
|---|---|---|
| `quick` | 3–5 unique relevant leads | Narrow outcome and environment |
| `normal` | 6–10 | Main scenario and nearby approaches |
| `deep` | 10–20 | Adjacent approaches, alternative implementations, domain sources |

These are discovery guidelines, not minimum results or promises to review everyone. Mandatory static checks for shortlisted candidates are identical across modes. In every mode inspect built-in/installed capabilities, then attempt both skills.sh and SkillsMP, official OpenAI/Anthropic sources, and primary repositories. Additional sources supplement this set. Report inaccessible sources and domain-index searches honestly. A large top_n in quick mode may yield fewer results; do not silently expand costs.

Measure the best-effort limit from the start of substantive search; identify significant preparation/waiting separately. When time runs short, stop expanding discovery, reduce the list, and report verified findings with coverage/gaps. Do not skip mandatory reading or claim retroactive compliance with a missed time limit.

## Eight formats and delivery

| Format | Required behavior |
|---|---|
| `chat` | Reply in chat; explicit chat-only creates no files/cloud copies |
| `table` | Comparison table in chat by default; a file needs an authorized destination |
| `markdown` | Markdown text or a file at the requested destination; distinguish text from a created file |
| `json` | Valid JSON only, no fences or prose outside the object |
| `csv` | CSV only, UTF-8 with headers and correct quoting for commas, quotes, and newlines |
| `pdf` | Use an available PDF/document adapter; render and visually inspect the result |
| `docx` | Use an available document adapter; render and visually inspect pages |
| `google_doc` | Use an available authenticated native-document connector/adapter and verify the target document display |

Discover tools in the target environment instead of assuming named plugins exist. For multi-page human-readable reports, prefer `N / M` page numbering unless the user or template calls for another design. Inspect first, middle, and last pages for numbering and layout; follow the adapter's full-page review requirements. With native documents, verify dynamic numbering in paged view and inspect exported output separately when export is part of delivery.

If a tool, access, or destination is unavailable, state the blocker and exact unmet format/criterion. Do not label plain text as a completed PDF or a local DOCX as a native Google Doc. Do not change sharing, connect new APIs, upload, publish, or message third parties just because a format was selected. Follow the user's authorized saving and delivery scope.

For multiple formats use one fact/score set. Keep machine representations in separate files or messages with no external prose; send links/notes separately. If only one response is possible without files, clarify packaging. Do not create unrequested cloud copies.

## Machine fields

JSON top-level fields: `schema_version`, `checked_at`, `settings`, `coverage`, `gaps`, `candidates`, `next_step`, `permissions`, `cost`. A candidate has `name`, `repository`, `skill_path`, `primary_links`, `version`, `commit`, `status`, `scope`, six `scales` (each with `id`, `score`, `status`, `reason`, `primary_links`), then `fit`, `reliability`, `coverage`, `gaps`, `permissions`, and `cost`. Keep static review separate from execution and preserve dates/source bounds. Unknown values use JSON null with a reason/status. Empty arrays mean known absence, not incomplete checking.

Only suitable candidates with completed mandatory static review enter `candidates`. Discuss preliminary or unsuitable leads in coverage/gaps without confusing them with recommendations; do not promote suspicious leads.

`fit` is scale 1 only. `reliability` follows [rubric.md](rubric.md): equal weights for scales 2–6; a number with full coverage, lower/upper bounds with partial coverage, null with zero coverage. Overlapping intervals do not establish strict order. Veto applies before ranking. User-defined criterion weights are unsupported in this version.

The following shortened **synthetic fragment** illustrates `[4, 5, 4, null, null]` reliability scores; it is not a real candidate or a complete report. Real scored claims need primary links.

```json
{
  "schema_version": "1.2.0",
  "scales": [
    {"id": 1, "score": 4, "status": "checked", "reason": "Synthetic: main outcome covered with setup", "primary_links": null},
    {"id": 2, "score": 4, "status": "checked", "reason": "Synthetic: provenance traced", "primary_links": null},
    {"id": 3, "score": 5, "status": "checked", "reason": "Synthetic: relevant paths read", "primary_links": null},
    {"id": 4, "score": 4, "status": "checked", "reason": "Synthetic: proportional access", "primary_links": null},
    {"id": 5, "score": null, "status": "not_checked", "reason": "Maintenance not checked", "primary_links": null},
    {"id": 6, "score": null, "status": "not_checked", "reason": "Usage not checked", "primary_links": null}
  ],
  "fit": 4,
  "reliability": {"value": null, "lower": 2.6, "upper": 4.6, "known": 3, "total": 5},
  "gaps": ["Synthetic example: no real source review or execution"]
}
```

CSV has one row per candidate with the same facts. Headers: `row_type`, `name`, `repository`, `skill_path`, `version`, `commit`, `status`, `primary_links`, `checked_at`, `scope`; groups `scale_1_score`, `scale_1_status`, `scale_1_reason`, `scale_1_primary_links` repeated for scales 2–6; then `fit`, `fit_status`, `reliability_status`, `reliability_value`, `reliability_lower`, `reliability_upper`, `reliability_known`, `reliability_total`, `coverage`, `gaps`, `permissions`, `cost`, `cost_status`, `unknown_fields`, `settings`, `next_step`.

Leave unknown numeric cells empty with an adjacent reason/status: empty is not zero. Record unknown nonnumeric fields in `unknown_fields`, a JSON object mapping field names to status/reason. Encode link/gap lists as JSON arrays within correctly quoted CSV cells. Encode nested `scope`, `coverage`, `permissions`, `cost`, `settings`, and `unknown_fields` as JSON inside correctly quoted cells. A `row_type=search` row stores settings and overall coverage/gaps even when there are no candidates. `row_type=candidate` stores candidates. Keep discovery coverage separate from candidate read coverage.

Protect untrusted text cells (names, descriptions, quotations, and other strings) against spreadsheet formula execution. If a value starts with `=`, `+`, `-`, `@`, or control characters, export it as a text literal, for example by prefixing an apostrophe. Also inspect leading whitespace/control characters before a formula marker. CSV quoting alone is insufficient. Record transformation method and affected rows/fields in existing `settings` metadata. Preserve original values in JSON if also requested. Keep confirmed numeric fields numeric, including negative values; do not apply text protection to them.

## Example request

`$skill-scout find skills for local interview analysis; required: no document upload; mode: quick; top_n: 3; extra cost: 0; environment: Codex on macOS; format: table; brief`

```yaml
goal: "Compare existing solutions for searching local documents"
required_features: ["No external document transfer"]
environment:
  agent: "Codex"
  os: "macOS"
  available_tools: "Verify installed capabilities"
extra_cost: 0
startup: "ask"
mode: "normal"
top_n: 3
time_limit_minutes: 15
result_language: "en"
query_languages: ["en"]
additional_sources: []
formats: ["json", "markdown"]
detail: "brief"
project: null
folder: null
save_target: null
```

“Show Skill Scout settings” shows defaults and known environment without research. “Help configure a search” starts with the decisive missing outcome. Never invent a destination path or document ID.

Ordinary invocation: `$skill-scout find skills for local interview analysis; format: table` → briefly propose settings, ask “Start with these settings or change them?”, and wait. Explicit direct invocation: `$skill-scout find skills for local interview analysis; startup: direct; use these settings and begin` → skip the startup question for this run only.
