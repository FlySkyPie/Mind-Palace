---
name: agent-zone-research
description: "MUST use whenever the user asks to search, research, survey, investigate, look up, explore, or study a topic — even casually (\"search for X\", \"research Y\", \"survey Z\", \"find info on...\", \"look into...\", \"tell me about... using web search\"). This skill enforces the project's agent-zone research rules: file naming convention, lock file protocol, web-search-based fact gathering, APA footnotes with ISO 8601 dates, self-contained reports, zh_TW default language, and critical source reflection. Trigger on ANY research-adjacent phrasing, not only explicit \"research\" commands."
metadata:
  version: "1.0.0"
  maintainer: "Ted 的 AI 學術顧問所"
  upstream: "FlySkyPie/Mind-Palace@e40505a"
---

# Agent Zone Research Skill

This skill governs how to conduct research and write reports in this project's `agent-zone/` directory. Follow these rules strictly — they exist so multiple agents can collaborate in the same space without conflicts.

## When this skill triggers

You MUST activate this skill whenever the user's request involves:
- Searching, researching, surveying, investigating, studying, exploring a topic
- "Find information about...", "look into...", "tell me about X (and use web search)"
- "Write a report on...", "document...", "research..."
- Requests that imply gathering facts from online sources, even when phrased informally

## Core research rules

These are the core rules you must enforce strictly before and during research.

### 1. File naming

- Output goes to `agent-zone/researches/*.md` only — do NOT create or place reports in subfolders (organizing reports into subfolders is reserved for humans)
- Filename format: `(\d){5}_([a-z-]+\.md)` — five-digit number + kebab-case
- The five digits start at `00001` and increment sequentially
- The number is unique within `researches/*.md` — even if files are moved, the number stays claimed

### 2. Lock file protocol (`agent-zone/researches.lock`)

The lock file is a coordination mechanism for multiple agents working simultaneously. Follow these steps precisely:

**Step A — Claim a number:**
1. Read `agent-zone/researches.lock` and find the largest number across active and `D`-prefixed entries. If there are no entries, check report filenames under `agent-zone/researches/`, including subfolders (filenames only; do not open the reports). Start at `00001` only if there are none.
2. Your serial number = largest number + 1
3. Add your number to the lock file (plain number, no prefix) before starting research
4. If the edit fails, another agent claimed it — re-read and retry with the next number

**Step B — Release on completion:**
- Re-read the lock file before releasing your number.
- If your number is the only active entry, replace the contents with one `D`-prefixed entry holding the highest number across your entry and all completed entries. For example, active `758` and completed `D761` collapse to `D761`.
- If other active entries remain, change just your entry to `D<your_number>`.
- Update the lock with an exact-match edit, never a blind overwrite. If the edit fails, re-read the file and repeat Step B.

### 3. Research methodology

- ALL research MUST be based on web search/fetch tools — never answer from memory or training data alone
- Every fact must be traceable to a cited source
- Critically reflect on sources: consider bias, recency, authority, and corroboration
- NEVER invent sources or citations — if you can't find a source, state that clearly
- Prefer dedicated web search/fetch and file read/write tools over shell commands. Never use shell commands to fetch web pages, or to write or edit the lock file or report files. Only if your environment has no dedicated file-read tool, you may use the workspace's native shell for read-only local inspection.
- **Do NOT read other agents' reports** in `agent-zone/researches/` during your research — only if the human explicitly asks you to read them
- **GitHub star consideration**: When the research subject involves GitHub projects, include star counts in the report. If a project has very low stars (< ~100), consider whether it's worth reporting — unless the research topic is niche enough that only low-star projects exist, in which case report them anyway with appropriate context

### 4. Footnotes and citations

Every factual claim must have a footnote using standard markdown footnote syntax:

```markdown
Markdown is a lightweight markup language[^lml].
[^lml]: Lightweight Markup Language (LML) — a notation for formatting text
```

All references must use the **modified APA 7th edition format** (American Psychological Association) with ISO 8601 dates (`YYYY-MM-DD`, `YYYY-MM`, or `YYYY`) instead of American date formats. Following APA 7th edition rules, **omit** `Retrieved YYYY-MM-DD, from` for stable or archived sources (such as journal articles with DOIs, preprints, books, and dated web articles); **include** `Retrieved YYYY-MM-DD, from URL` only for unarchived, dynamically changing sources (such as live dashboards, undated living docs, or unversioned repositories):

```
Author, A. A., & Author, B. B. (YYYY). Article title. *Journal Name*, *Volume*(Issue), start–end. https://doi.org/xxxxx
Organization. (YYYY-MM-DD). *Page title*. https://example.org/...
Organization. (n.d.). *Live or unarchived page title*. Retrieved YYYY-MM-DD, from https://example.org/...
```

See the [APA 7th edition citation guide](references/001_apa-format.md) for full source-specific rules and examples (all dates are already formatted in ISO 8601).

### 5. Self-contained reports

Every report is an independent document. DO NOT:
- Reference or assume prior conversation context
- Reference other reports or files
- Assume the reader has any background knowledge

Everything needed to understand the report must be inside the report itself.

### 6. Language and formatting

- Default language: **zh_TW** (Traditional Chinese, Taiwan locale)
- Use Mermaid diagrams for illustrations — never ASCII art
- No ASCII charts, tables, or diagrams

## Workflow summary

1. Read the lock file to determine your serial number
2. Claim the number in the lock file (Step A above)
3. Research using web searches and fetch (critically)
4. Write the report to `agent-zone/researches/<number>_<kebab-name>.md`
5. Release the lock (Step B above)

## Project structure reference

```
agent-zone/
├── researches.lock       # Lock file for serial number coordination
└── researches/           # All reports go here
    ├── 00001_*.md
    ├── 00002_*.md
    └── ...
```