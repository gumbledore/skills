# Indexing and Logging

Two files keep an LLM wiki navigable as it grows: `index.md` (content-oriented) and `log.md` (chronological). Both are mandatory. Don't skip them — they're how *you* (the LLM) find your way around the wiki on subsequent sessions.

---

## `index.md`

A catalog of every page in the wiki. The first thing to read when answering a query.

### Starting template

```markdown
# Index

> Catalog of every page in this wiki. Updated on every ingest.

## Overview
- [[overview]] — main synthesis of the wiki's domain

## Entities
<!-- one-liner per entity page -->

## Concepts
<!-- one-liner per concept page -->

## Sources
<!-- one-liner per ingested source, newest at top -->

## Synthesis
<!-- one-liner per analysis page produced from queries -->
```

### Conventions

- **One line per page.** Format: `- [[Page Name]] — short summary (1 sentence).`
- **Organize by category**, matching the directory structure.
- **Keep summaries one sentence.** This is a catalog, not a wiki itself. Detail belongs on the pages.
- **Sort within categories** in whatever way fits — alphabetical for entities/concepts, reverse-chronological for sources.
- **Optional metadata** in parens: page count, date last updated, source count. E.g., `(updated 2026-05-16, 12 sources)`.
- **Update every ingest.** A stale index is worse than no index.

### When the index gets too long

At ~100+ sources, the index file gets unwieldy. Options:
1. Split into per-category index files (`index-entities.md`, `index-sources.md`, etc.) with a top-level index that links to them.
2. Add a search tool like [qmd](https://github.com/tobi/qmd) so you can search the wiki directly without needing the full index in context.
3. Keep the index but trim — drop one-liners that aren't pulling their weight.

---

## `log.md`

A chronological, append-only record of what's happened in the wiki. Different from the index: the log is about *events*, the index is about *content*.

### Starting template

```markdown
# Log

> Append-only chronological log of all ingests, queries, and lint passes.
> Entry format: `## [YYYY-MM-DD] <type> | <one-line summary>`
> Greppable: `grep "^## \[" log.md | tail -10` shows the 10 most recent events.

## [YYYY-MM-DD] init | wiki created
Initial scaffold set up after brainstorm. See `CLAUDE.md` for design intent.

```

### Entry format

Every entry starts with:

```
## [YYYY-MM-DD] <type> | <one-line summary>
```

Where `<type>` is one of:
- `ingest` — a new source was processed
- `query` — the user asked a question against the wiki
- `lint` — a health-check pass was run
- `schema` — the schema doc was updated
- `init` — the wiki was first set up

After the heading, write 1–3 sentences on what happened — pages created, updated, contradictions flagged, etc.

### Why the consistent prefix matters

`grep "^## \[" log.md` lets you see the timeline at a glance. `grep "^## \[" log.md | grep "ingest"` shows just ingests. `grep "^## \[" log.md | tail -10` shows the 10 most recent events. This is how you (the LLM) reconstruct context at the start of a new session: read the schema, then `tail` the log.

### Example entries

```markdown
## [2026-05-16] init | wiki created
Initial scaffold based on brainstorm. Domain: AI alignment research. Schema in
CLAUDE.md. Five top-level categories: concepts, agendas, papers, open-questions,
synthesis.

## [2026-05-16] ingest | Christiano (2021) "Eliciting Latent Knowledge"
Created [[ELK]] concept page and [[2021-christiano-elk]] source page. Updated
[[Corrigibility]] (paragraph on relation to ELK) and [[Open Questions]] (added
"can ELK be solved without interpretability?"). 5 pages touched.

## [2026-05-17] query | how does ELK relate to deceptive alignment?
Produced [[ELK vs deceptive alignment]] synthesis page. Cited [[2021-christiano-elk]]
and [[2019-hubinger-mesa-optimization]]. Updated index.

## [2026-05-18] lint | first health check
3 orphans found, 1 contradiction flagged, 2 missing pages promoted. Report in
`lint/2026-05-18.md`. User reconciled the contradiction by adding context to
[[Corrigibility]].

## [2026-05-19] schema | added "agendas" category
Practice diverged from initial schema — papers were being filed under both
"papers" and "agendas" inconsistently. Schema now formalizes the agendas/
directory and the convention for cross-linking.
```

### What not to put in the log

- Don't paste long content — the log is event-level, not content-level. The content lives in the wiki pages.
- Don't log every minor edit — only meaningful operations. Renaming a typo isn't an event; restructuring a category is.

---

## Reading both at session start

When starting a new session on an existing wiki:

1. Read the schema (`CLAUDE.md`/`AGENTS.md`) — refresh the design.
2. `tail -20` the log — see what's been happening recently.
3. Scan the index — get the lay of the land.

Together these reconstruct enough context to be a useful collaborator without needing to re-read every page.
