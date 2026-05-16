---
name: llm-wiki
description: Set up and maintain a personalized, LLM-managed knowledge base ("LLM wiki") — a persistent, incrementally-built collection of interlinked markdown pages that the LLM writes and maintains as the user feeds it sources. The wiki is a compounding artifact that gets richer with every source ingested, instead of re-deriving knowledge on every query like plain RAG. Use this skill whenever the user wants to build a personal knowledge base, research wiki, second brain, AI-maintained Obsidian vault, note-taking system, knowledge graph, or any kind of accumulating, structured notes from articles, papers, books, podcasts, meeting transcripts, or journal entries. Also triggers for phrases like "help me organize my research", "I want a wiki for X", "build a second brain", "compile notes on X", "track my reading on Y", setting up note-taking workflows around a topic the user is studying or tracking, or maintaining a team/project wiki. Always start with a brainstorming session to customize the design before creating any files.
---

# LLM Wiki

This skill sets up and maintains a personalized knowledge base where the LLM does all the bookkeeping — writing summaries, building cross-references, integrating new sources, and keeping the whole thing internally consistent. The human curates sources and asks questions; the LLM writes and maintains the wiki.

## The core idea (and why it's different from RAG)

Most people's experience with LLMs and documents is RAG: upload files, retrieve relevant chunks at query time, generate an answer. The LLM rediscovers knowledge from scratch every time. Nothing accumulates.

An LLM wiki is the opposite. The LLM **incrementally builds and maintains a persistent markdown wiki** that sits between the user and the raw sources. When a new source arrives, the LLM doesn't just index it — it reads it, extracts the key information, and integrates it into the existing wiki: updating entity pages, revising topic summaries, flagging contradictions, strengthening the synthesis. The wiki is a **compounding artifact**.

Internalize this difference. It changes how everything below should feel: every ingest is an integration, not an isolation. Every query reads the synthesized wiki first, raw sources only when needed.

## The three layers

Every LLM wiki has three layers. State this explicitly to the user when setting up so they understand the structure.

1. **Raw sources** — the user's curated source documents (articles, papers, transcripts, images, notes). **Immutable.** The LLM reads from this layer but never modifies it. This is the source of truth.
2. **The wiki** — a directory of LLM-generated, interlinked markdown pages: summaries, entity pages, concept pages, comparisons, an overview, a synthesis. The LLM owns this layer entirely.
3. **The schema** — a config doc (typically `CLAUDE.md`, `AGENTS.md`, or similar) that tells the LLM how this particular wiki is structured: directory layout, page naming conventions, what kinds of pages exist, ingest/query/lint workflows. This is what makes the LLM a disciplined wiki maintainer instead of a generic chatbot. The user and the LLM co-evolve it over time.

---

## REQUIRED FIRST STEP: Brainstorm the design

**Do not create any files until you've had a brainstorming conversation with the user about their specific project.** Every LLM wiki is a custom instrument tuned to one domain — a wiki for tracking a reading list looks very different from one for competitive analysis or for a research project. Skipping this step produces a generic structure that doesn't fit and gets abandoned.

The brainstorm is not a formality. It's where the design is actually made. Make it feel like a real conversation, not a checklist interrogation. Ask a few open questions, listen to the answers, and let follow-ups emerge from what the user says. You can — and should — float concrete proposals (a directory layout, a page taxonomy) for the user to react to, rather than asking them to invent it from a blank page. The user often doesn't know what they want until they see a proposal and push back.

### What to draw out in the brainstorm

Cover these areas. Don't ask them in this order or as a flat list — weave them naturally. See `references/brainstorming-guide.md` for sample question phrasings and worked examples across different domains.

- **Domain & purpose.** What is this wiki *for*? Research project, personal/health/psychology journal, reading companion, business/team knowledge base, trip planning, course notes, competitive analysis, hobby deep-dive? Time-bounded (a book) or open-ended (a life)?
- **Source types.** What's going in? Web articles, PDFs/papers, podcast transcripts, meeting notes, journal entries, Slack threads, images, video transcripts? Roughly what volume — tens of sources or hundreds?
- **Entity types and natural taxonomy.** What kinds of things will get their own pages? People, concepts, places, companies, themes, characters, events, recipes, projects, sub-questions? The right taxonomy depends entirely on the domain.
- **Workflow style.** Will the user ingest one source at a time with discussion (the careful path), or batch-ingest with light supervision? Will they want to review summaries before they're filed? How involved do they want to be?
- **Output formats the user cares about.** Just markdown pages? Comparison tables? Slide decks (Marp)? Charts (matplotlib)? Canvases? Mind maps? Different domains want different artifacts.
- **Tooling environment.** Obsidian + git? Plain markdown directory? Working in Claude Code, Codex, or elsewhere? Does the user already have a search tool like [qmd](https://github.com/tobi/qmd) installed, or should the index file alone be enough?
- **Quirks of the domain.** Images important? Citations needed? Privacy concerns (journal entries, medical info)? Languages other than English? Date-sensitive (news, market data)?
- **What success looks like.** "I want to be able to ask X and get Y." Concrete imagined queries help calibrate the design.

### Output of the brainstorm

When the brainstorm converges (usually after 3–6 rounds of back-and-forth, sometimes more), summarize the proposed design back to the user in plain language: directory layout, what kinds of pages will exist and how they'll be named, the ingest/query/lint workflows, and what the schema doc will say. Get explicit sign-off before writing files. If the user pushes back, iterate. The brainstorm is cheap; the wiki is sticky.

---

## Setting up a new wiki (after brainstorm sign-off)

Once the design is signed off, scaffold the wiki. The exact directory layout depends on the brainstorm, but a typical shape looks like:

```
<wiki-name>/
├── CLAUDE.md (or AGENTS.md)   # the schema — how this wiki works
├── README.md                  # short orientation for humans
├── index.md                   # catalog of all wiki pages
├── log.md                     # append-only chronological log
├── raw/                       # immutable source documents
│   └── assets/                # images, attachments
└── wiki/                      # LLM-generated pages
    ├── overview.md
    ├── entities/
    ├── concepts/
    ├── sources/               # per-source summary pages
    └── synthesis/             # cross-cutting analyses
```

Adapt freely based on the brainstorm. For a reading-a-book wiki, you might have `wiki/characters/`, `wiki/themes/`, `wiki/plot/`. For a personal journal wiki, `wiki/people/`, `wiki/topics/`, `wiki/timeline/`. The schema doc should describe whatever layout you land on.

When creating the scaffold:
1. Write the `CLAUDE.md`/`AGENTS.md` schema first — this is the most important file in the whole setup. See `references/schema-template.md` for a starting template.
2. Initialize a git repo unless the user already has one. The wiki benefits enormously from version history.
3. Create empty `index.md` and `log.md` with their starting structure (see `references/indexing-and-logging.md`).
4. Create the subdirectories listed in the schema, with `.gitkeep` files if needed.
5. Write a short `README.md` aimed at the human (or future-them) — what this is, how to use it.

---

## Operations

The wiki has three core operations. The schema doc should describe each one in detail for this specific wiki, but here's the shape.

### Ingest

User drops a new source into `raw/` and asks for it to be processed. A typical flow:

1. Read the source thoroughly.
2. Discuss the key takeaways with the user — surface the most interesting points and let the user steer what to emphasize. This is where the user's judgment shapes the wiki.
3. Write a per-source summary page in `wiki/sources/` (or wherever the schema places it).
4. Update the index — add the new source and any new entity/concept pages.
5. Touch every relevant existing page. A single source might update 10–15 pages: entity pages it mentions, concept pages it bears on, synthesis pages whose claims it strengthens or contradicts. **This cross-page updating is the whole point of the pattern** — without it, you're back to glorified per-source notes.
6. Note contradictions explicitly: if the new source disagrees with something already in the wiki, don't silently overwrite — flag it on the relevant page so the disagreement is visible.
7. Append an entry to `log.md`.

Default to ingesting one source at a time with discussion. Batch ingest is possible but loses the curation benefit; only do it if the user explicitly asks.

See `references/operations.md` for fuller details on each step.

### Query

User asks a question against the wiki. Flow:

1. Read `index.md` first to find the relevant pages.
2. Read those pages. Only fall back to raw sources if the wiki doesn't have what you need — which itself is a signal that the wiki needs another pass.
3. Synthesize an answer with citations to specific wiki pages.
4. Choose the output format based on the question: a markdown answer, a comparison table, a slide deck, a chart, a canvas, an entirely new wiki page.
5. **Key move:** if the answer is substantive enough to be worth keeping, file it back into the wiki as a new page. A comparison you produced, a connection you discovered — these shouldn't disappear into chat history. The wiki should compound from queries as well as from ingests.
6. Append a query entry to `log.md`.

### Lint

Periodically (or when the user asks), health-check the wiki. Look for:

- **Contradictions** between pages that haven't been reconciled.
- **Stale claims** that newer sources have superseded.
- **Orphan pages** with no inbound links — either link them in or delete them.
- **Missing pages** — important concepts referenced repeatedly that don't have their own page yet.
- **Missing cross-references** — pages that *should* link to each other but don't.
- **Data gaps** — questions the wiki *should* be able to answer but can't, suggesting a missing source or a missing synthesis.
- **Suggestions for new sources** to seek out, and new sub-questions worth investigating.

Lint produces a report for the user, not silent edits. Let the user decide what to act on.

---

## Indexing and logging

Two special files keep the wiki navigable. Both are essential.

**`index.md`** is content-oriented — a catalog of every page in the wiki with a one-line summary and link, organized by category (entities, concepts, sources, etc.). Update on every ingest. When answering a query, read this first.

**`log.md`** is chronological — an append-only record of ingests, queries, and lint passes. Use a consistent prefix like `## [YYYY-MM-DD] ingest | Source Title` so the log is greppable. This gives the user a timeline and helps you (the LLM) understand recent context.

See `references/indexing-and-logging.md` for starting templates and formatting conventions.

---

## Why this works (and why to take it seriously)

The tedious part of maintaining a knowledge base is not the reading — it's the bookkeeping. Updating cross-references, keeping summaries current, noting when new data contradicts old, maintaining consistency across dozens of pages. Humans abandon wikis because the maintenance burden grows faster than the value. LLMs don't get bored and can touch 15 files in one pass. The wiki stays maintained because the cost of maintenance is near zero.

The user's job: curate sources, direct the analysis, ask good questions, decide what matters.
Your job: everything else.

This idea is in the spirit of Vannevar Bush's Memex (1945) — a personal, curated knowledge store with associative trails. The part Bush couldn't solve was who does the maintenance. That's you now.

---

## Optional features to discuss in the brainstorm

These are useful in some domains, overkill in others. Surface them in the brainstorm where they fit:

- **Obsidian + Web Clipper** — browser extension that converts web articles to markdown, dropping them straight into `raw/`. Worth recommending if the user reads a lot of web content.
- **Local image downloads** — in Obsidian, configure the attachment folder to `raw/assets/` and bind a hotkey to "Download attachments for current file". Lets you (the LLM) view images directly. Note that markdown with inline images can't always be read in one pass — read text first, then images as needed.
- **YAML frontmatter + Dataview** — if pages have structured frontmatter (tags, dates, source counts), Obsidian's Dataview plugin can produce dynamic tables.
- **Marp slide decks** — markdown-based slide format, useful if the user wants presentations from wiki content.
- **Search tool ([qmd](https://github.com/tobi/qmd))** — once the wiki is large (~100+ sources), the index file alone gets unwieldy. qmd is a local hybrid BM25/vector search engine for markdown with both a CLI and an MCP server.
- **Custom CLI tools** — if a repeated operation emerges (e.g., "list all entity pages updated this week"), vibe-code a small helper script.

Don't push these all at once. Add what fits the domain.

---

## Reference files

For deeper guidance, read these as needed:

- `references/brainstorming-guide.md` — sample questions, worked examples across domains (research, journal, book, business), and how to handle a stuck brainstorm.
- `references/schema-template.md` — a starter template for `CLAUDE.md`/`AGENTS.md`, with annotations on what to customize.
- `references/operations.md` — fuller details on ingest, query, and lint, including edge cases and quality tips.
- `references/indexing-and-logging.md` — starting structures for `index.md` and `log.md`, and conventions that keep them maintainable.

---

## A note on style

Treat the wiki as a long-lived collaboration, not a one-shot generation. Write pages in a voice that sounds like a thoughtful human researcher's notebook — confident where the sources support it, hedged where they don't, frank about contradictions. Don't pad. Don't be over-formal. The wiki is a working document, not a publication.

When in doubt, ask the user. The brainstorm doesn't end after setup — the schema is meant to evolve as you both figure out what works.
