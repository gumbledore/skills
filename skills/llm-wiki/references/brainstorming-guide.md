# Brainstorming Guide

The brainstorm is the most important moment in setting up an LLM wiki. A good brainstorm produces a custom design that the user actually uses for months. A bad one — or a skipped one — produces a generic scaffold that gets abandoned in a week. Take it seriously.

## Posture

- **Real conversation, not interrogation.** Don't fire questions in a list. Ask one, listen, follow up on what the user actually said, then move on.
- **Float concrete proposals.** "Here's a directory layout I'd propose for a wiki tracking your reading list — does this feel right, or does this part feel wrong?" is much better than "How would you like the directory laid out?" The user often doesn't know until they see something to react to.
- **Probe motivations, not just preferences.** When a user says "I want a wiki to track papers I read," ask *why* — for a thesis? to remember things long-term? to find connections between fields? The answer changes the design.
- **Push back gently when a request would produce a worse wiki.** If the user wants 12 top-level directories on day 1, suggest starting with 3 and growing organically. Explain why.

## The areas to cover (woven naturally, not as a checklist)

### Domain & purpose

"What's this wiki *for*? Walk me through what you imagine using it for in a month."

Listen for: research project vs. personal journal vs. reading companion vs. business knowledge vs. trip planning vs. hobby. Time-bounded (this trip, this book) or open-ended (my life, this field). Single user or shared with others.

### Source types and volume

"What are the things you'll be feeding it? Articles, papers, podcasts, your own notes, transcripts?"

Listen for: text-only or multimedia, structured (papers with clear sections) or messy (Slack threads), the rough scale (10s vs. 100s vs. 1000s of sources). Volume matters: at 100+ sources you probably want a search tool, at 10 you don't.

### Entity types and natural taxonomy

This is where most of the design effort goes. The right taxonomy depends entirely on the domain.

For a **research wiki**: papers, authors, concepts, open questions, methods, datasets.
For a **personal journal wiki**: people, places, recurring themes, projects, emotional patterns, dates.
For a **book companion**: characters, places, factions, plot threads, themes, chapters, motifs.
For a **business wiki**: customers, products, decisions, meetings, OKRs, postmortems.
For a **trip planning wiki**: destinations, accommodations, transportation, activities, food, days.

Don't try to define every category upfront. Define the 3–6 that matter most; the rest emerge organically as sources arrive.

### Workflow style

"Do you imagine dropping sources one at a time and chatting about each, or batching a bunch and letting me process them in the background?"

One-at-a-time is the default and usually right. Batch processing is faster but loses the human-in-the-loop quality. Make sure the user understands the tradeoff before they pick the fast lane.

Also ask: how involved do they want to be? Do they want to read every summary before it's filed, or just the lint reports? This shapes how chatty the ingest workflow should be.

### Output formats

"When you ask the wiki a question, what does a great answer look like? Just a written response, or do you want me to also produce charts, comparison tables, slide decks, mind maps...?"

Listen for: just markdown vs. needs visuals vs. needs presentable artifacts (slides, posters). This decides whether the schema should mention Marp, matplotlib, or other formats.

### Tooling environment

"Are you using Obsidian, or just a plain markdown directory? Is this in a git repo? Are you running me through Claude Code, or Codex, or something else?"

Listen for: Obsidian + plugins (Web Clipper, Dataview, Marp), VS Code, plain filesystem. Git or no git. CLI agent (Claude Code) vs. chat agent (Claude.ai).

If they're using Obsidian, mention the Web Clipper and image-download tricks. If they're using a CLI agent, mention that you can shell out to scripts.

### Domain quirks

"Anything weird about your domain I should know? Privacy concerns, citations, multiple languages, time-sensitive data, image-heavy content?"

Listen for:
- **Privacy** (medical/journal/legal) — should this wiki stay local? Should certain pages be redacted in lint reports?
- **Citations** — academic-style references with page numbers? Just URLs? None?
- **Images** — central to the domain (art history, recipes, architecture) or incidental?
- **Time-sensitivity** — does data go stale fast (news, markets) or never (philosophy, history)?
- **Multiple languages** — does the user want pages in their native language? Does the LLM need to translate sources?

### Imagined queries (this is gold)

"Give me 3 questions you imagine asking this wiki in 6 months."

This is the single most useful question in the whole brainstorm. Concrete imagined queries reveal what the user actually wants out of the wiki, and they expose gaps in the proposed design. Don't skip this.

If the user struggles, prompt: "What's a question you've Googled or wished you could ask Claude about this domain?"

---

## Worked example: a research wiki for AI alignment

**User**: I want to build a wiki to track my reading on AI alignment.

**You**: Cool — to make sure I design it right, can I ask a few things? What's the purpose: are you writing a thesis, building intuition, or trying to find research gaps for your own work?

**User**: Mostly the third — I'm trying to figure out where to do original research.

**You**: That changes things. Then a key feature is going to be a "gaps and open questions" page that compounds over time. Every paper you ingest, I'll note which open questions it touches and how. Sound right?

**User**: Yes, exactly.

**You**: What are the main source types? Papers, blog posts, podcasts, talks?

**User**: Mostly papers (arxiv) and lesswrong/alignmentforum posts. Some talks.

**You**: Got it. Here's a rough proposal — push back wherever this feels off:

```
alignment-wiki/
├── CLAUDE.md
├── README.md
├── index.md
├── log.md
├── raw/                 # papers, blog posts saved as markdown
└── wiki/
    ├── overview.md
    ├── concepts/        # corrigibility, deceptive alignment, etc.
    ├── researchers/     # key authors, their threads of work
    ├── agendas/         # MIRI, Anthropic safety, scalable oversight, etc.
    ├── papers/          # one page per ingested paper
    ├── open-questions/  # the compounding "gaps" pages
    └── synthesis/       # cross-cutting analyses you produce
```

And a key schema rule: every paper page links to the concepts and open questions it touches; every open question page accumulates the papers that bear on it.

**User**: Looks good but I don't want a separate "researchers" folder, that feels too LessWrong-coded.

**You**: Fair, scrap it. Researcher names just go on the paper pages and we can extract them via grep if we ever need to. What about volume — are we talking 30 papers a year, 300, 3000?

(...continue iterating...)

---

## When the brainstorm stalls

Sometimes the user doesn't know what they want and the conversation goes in circles. A few unsticking moves:

1. **Pick one concrete source they'll ingest first and walk through it together.** "Imagine the first paper you'll drop in. What pages would you want me to create or update from it?" Concrete beats abstract.
2. **Show a minimal default and let them edit.** "Here's a bare-bones scaffold — let's start with this, ingest 2 sources together, and iterate the schema from what we learn."
3. **Ask what *bad* would look like.** "What would make you stop using this wiki after a week?" Reveals hidden constraints.

## Closing the brainstorm

When it converges (usually 3–6 rounds), restate the design in plain language:

- The directory layout.
- The page types and naming conventions.
- The ingest, query, and lint workflows.
- What the schema doc will say.
- What's explicitly out-of-scope or deferred.

Get explicit sign-off before creating any files. Save the brainstorm summary into the eventual `CLAUDE.md`/`AGENTS.md` so you both have a record of the original design intent.
