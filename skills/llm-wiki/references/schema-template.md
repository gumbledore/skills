# Schema Template

This is a starter template for the schema doc — `CLAUDE.md` (Claude Code), `AGENTS.md` (Codex), or whatever your agent reads. Copy it, fill in the bracketed sections from the brainstorm, and adjust the structure to fit the domain. **Do not paste this verbatim.** A generic schema produces a generic wiki.

The schema is the single most important file in the wiki. It's what makes the LLM a disciplined maintainer instead of a generic chatbot. The user and the LLM should evolve it over time — when a new convention emerges in practice, capture it here.

---

```markdown
# [Wiki Name] — Schema

## Purpose

[1–3 sentences. What is this wiki for? Who uses it? What outcome does it serve?
Distilled from the brainstorm.]

## How this wiki is structured

The wiki has three layers:

1. **`raw/`** — immutable source documents. Never modify these.
2. **`wiki/`** — LLM-generated markdown pages. Owned by the LLM agent.
3. **This schema doc** — describes the conventions for the wiki.

### Directory layout

```
[fill in the actual directory layout, e.g.:]

wiki-root/
├── CLAUDE.md           # this file
├── README.md
├── index.md
├── log.md
├── raw/
│   └── assets/
└── wiki/
    ├── overview.md
    ├── [category-1]/
    ├── [category-2]/
    ├── sources/
    └── synthesis/
```

### Page types

[List every page type with: what it covers, naming convention, what fields it
must have, what it must link to. Be specific. Examples:]

- **Entity pages** (`wiki/entities/<entity-name>.md`):
  - One page per [people / companies / characters / concepts].
  - Filename: kebab-case.
  - Required sections: Summary, Key claims (with citations), Mentions log.
  - Must link to every `sources/` page that mentions it.

- **Concept pages** (`wiki/concepts/<concept>.md`):
  - One page per abstract idea.
  - Required sections: Definition, How it relates to other concepts, Open
    questions.

- **Source summary pages** (`wiki/sources/<YYYY-MM-DD>-<slug>.md`):
  - One page per ingested source.
  - Required sections: Source metadata, Key takeaways, What I changed in the
    wiki, Open threads.

- **Synthesis pages** (`wiki/synthesis/`):
  - Cross-cutting analyses. Created on demand from queries, not from ingests.
  - Filename: kebab-case description of the analysis.

[Add or remove page types as your domain needs.]

### Linking conventions

- Use Obsidian-style wikilinks `[[Page Name]]` for internal links.
  [Or: use markdown links with relative paths.]
- Every entity/concept page should have at least one inbound link from a
  `sources/` page (otherwise it's an orphan; lint will flag it).
- When a source contradicts an existing claim, link both ways and flag with
  a `> ⚠ Contradiction:` block on the affected page.

### Frontmatter

[If using YAML frontmatter for Dataview or similar, define the fields:]

```yaml
---
type: entity | concept | source | synthesis
tags: [list, of, tags]
sources: 5            # how many sources contribute
last_updated: 2026-05-16
---
```

---

## Workflows

### Ingest workflow

When the user drops a new source into `raw/`:

1. Read the source thoroughly. If it has images, view them.
2. Surface 3–5 key takeaways to the user and ask which to emphasize.
3. Write a summary page in `wiki/sources/`.
4. For every entity, concept, or theme the source mentions:
   - If a page exists, update it. Strengthen or qualify existing claims;
     flag contradictions explicitly.
   - If no page exists and it's important enough, create one.
5. Update `index.md` with any new pages.
6. Append an entry to `log.md`:
   `## [YYYY-MM-DD] ingest | <source title>`
   followed by a 1–2 sentence summary of what was changed in the wiki.
7. Report back to the user: pages updated, pages created, anything notable.

[Adjust steps for the domain. E.g., for a journal wiki, you might skip step 2
because the user doesn't want to "discuss takeaways" about their own journal.]

### Query workflow

When the user asks a question:

1. Read `index.md` first to find relevant pages.
2. Read the relevant pages. Fall back to `raw/` only if needed.
3. Synthesize an answer with citations to specific wiki pages
   (`see [[Entity Name]]`).
4. Choose the output format from: prose, table, slide deck (Marp), chart,
   canvas, or a new wiki page.
5. If the answer is substantive, file it as a new page in `wiki/synthesis/`
   and update `index.md`.
6. Append an entry to `log.md`:
   `## [YYYY-MM-DD] query | <short question summary>`

### Lint workflow

When the user asks for a lint pass:

1. Scan for orphan pages (no inbound links).
2. Scan for contradictions across pages.
3. Identify stale claims (older than X, contradicted by recent sources).
4. Identify concepts mentioned in 3+ pages without a dedicated page.
5. Identify questions the wiki should but can't answer.
6. Suggest new sources to seek out.
7. Produce a markdown report. Do not silently edit — let the user decide.
8. Append a `## [YYYY-MM-DD] lint | <one-line summary>` entry to `log.md`.

---

## Style guide

- Page tone: [thoughtful researcher's notebook / journal-private / corporate
  professional / whatever fits].
- Length: keep pages tight; split when they exceed ~[N] words.
- Citations: link to wiki source pages, not raw URLs (the source page has
  the URL).
- Hedging: be confident where sources support it, hedged where they don't.
  Use "according to [[X]]" or "[[X]] argues" rather than asserting.

## Out of scope

[Optional but useful. Things the user explicitly doesn't want this wiki to do.]

- Don't [...].
- Don't try to [...].

## Evolution

This schema will change as we learn what works. When a new convention
emerges in practice, update this doc. Major changes get a log entry:
`## [YYYY-MM-DD] schema | <what changed and why>`.
```

---

## Notes for filling this in

- The bracketed sections are where the brainstorm answers go. Don't leave them as `[fill in]` — actually fill them in.
- If a domain doesn't need a section (e.g., a tiny personal wiki may not need formal frontmatter), delete the section. A short, clear schema beats a long, comprehensive one that nobody reads.
- The schema is a living doc. Don't try to anticipate every case. Capture the conventions you have, leave room for new ones.
