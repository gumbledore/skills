# Operations: Ingest, Query, Lint

Detailed guidance on the three core operations of an LLM wiki. The SKILL.md gives the outline; this file goes deeper on edge cases and quality moves.

---

## Ingest

The whole pattern lives or dies on the quality of ingests. A weak ingest produces an isolated summary file; a strong one weaves the source into the existing fabric of the wiki.

### Step-by-step

1. **Read the source carefully.** Skim first, then re-read passages that bear on the wiki's topic. For long sources, do not summarize from the abstract or first page — actually read.
2. **If the source has images**, view them separately. Markdown with inline images often can't be processed in one pass. Read text first, then view a curated set of images.
3. **Surface 3–5 key takeaways** to the user before writing anything. Let them point you at what matters most for their wiki. (Skip this for journal-style wikis where the user is the source — there's no one else to surface things to.)
4. **Write the per-source summary page** in `wiki/sources/`. Use the schema's required sections. Aim for a page someone could read in 90 seconds and get the gist of the source.
5. **Sweep the wiki for affected pages.** This is the integration step — the most important one. For every entity, concept, or theme in the source:
   - If a page exists, **update it.** Don't just append — integrate. Strengthen claims the source supports; qualify or push back on claims it complicates; flag contradictions explicitly.
   - If no page exists and the entity/concept appears repeatedly, **create one.**
   - If something is mentioned only in passing, don't create a page yet — but add a `// noted` line on a related page so a future lint can promote it if it shows up again.
6. **Update `index.md`** with any new pages, organized under the right category.
7. **Append a `log.md` entry.** Format: `## [YYYY-MM-DD] ingest | <source title>` followed by 1–2 sentences on what was changed. This is grep-able by the schema's convention.
8. **Report back to the user.** Be specific: "Created 2 pages, updated 7, flagged 1 contradiction on `[[Page X]]`."

### Quality moves

- **Quote sparingly, paraphrase mostly.** Long quotes bloat pages and don't carry the synthesis forward. A 1-line quote of a striking phrase is fine; a 3-paragraph quote is a sign you haven't done the work.
- **Cite specifically.** "According to `[[2026-05-16-doe-paper]]`" or "Section 3 of `[[Source X]]` argues...". Vague citations rot.
- **Date claims.** If a fact is time-sensitive (a stat, a quote, a market position), note the source date. A 2019 claim about "current state of X" is not the same as a 2025 claim.
- **Don't paper over contradictions.** If source B contradicts source A, the wiki should show both. Use a `> ⚠ Contradiction with [[Source A]]` callout. The friction is informative.
- **Resist creating a page for everything.** Pages are a commitment. A new page should earn its place either by repeated mention or by clear importance to the domain.

### When to slow down vs. batch

Default to slow — one source at a time, with discussion. The compounding value of an LLM wiki comes from the user's curation choices being baked into the structure, and curation needs conversation.

Batch ingest is appropriate when:
- The user has a backlog they want cleared.
- The sources are highly homogeneous (e.g., 50 paper abstracts from a search).
- The user has explicitly chosen the lower-touch path.

If batch-ingesting, run a lint pass at the end to surface anything noisy.

---

## Query

A query is also an opportunity to grow the wiki. Don't think of it as "answer the user and forget" — think of it as "answer the user *and* leave the wiki better."

### Step-by-step

1. **Read `index.md` first.** This is the entry point. Find the pages most relevant to the question.
2. **Read those pages.** If they cover the question, synthesize from them. Falling back to raw sources is allowed but is a signal — it may mean the wiki has a gap.
3. **Synthesize with citations.** Every nontrivial claim should link to the wiki page it came from. The user should be able to drill down and verify.
4. **Pick the output format.** Default: prose. Other options: comparison tables, slide decks (Marp), charts (matplotlib), canvases, mind maps. The format follows the question — "compare X and Y" wants a table; "give me a talk on Z" wants slides.
5. **File substantive answers back into the wiki.** If you produced a comparison, an analysis, a connection — that's a `wiki/synthesis/` page. Update `index.md`. Don't let it disappear into chat.
6. **Append a `log.md` entry.** Format: `## [YYYY-MM-DD] query | <short question summary>`.

### Quality moves

- **Lead with the answer, then the support.** Don't make the user read a wall of context before they get the point.
- **Flag uncertainty honestly.** If the wiki has thin coverage on a topic, say so. "Based on the 2 sources in the wiki that touch this..."
- **Suggest follow-up sources or sub-questions.** A good answer ends with "here's where I'd dig next."

---

## Lint

Lint is the wiki's immune system. Without periodic linting, contradictions accumulate, orphans pile up, and the wiki silently rots.

### What to look for

1. **Orphan pages** — pages with no inbound links. Either link them in or delete them.
2. **Pages mentioned but missing** — text references like "see X" where X has no page yet.
3. **Contradictions** — claims in tension across pages that haven't been reconciled.
4. **Stale claims** — facts that newer sources have superseded but weren't updated.
5. **Missing cross-references** — pages that *should* link to each other based on shared content but don't.
6. **Repeated concepts without a page** — terms that appear in 3+ pages without their own page; promote them.
7. **Coverage gaps** — questions the wiki should plausibly be able to answer but can't. These point to missing sources.
8. **Schema drift** — places where the actual wiki has diverged from the schema doc. Either update the schema (if the new practice is better) or fix the pages (if the schema is right).

### Lint output

Produce a markdown report, organized by category. Don't silently edit. Example:

```markdown
# Lint report — 2026-05-16

## Orphans (3)
- `[[Concept X]]` — created during ingest of [[Source Y]], never linked since.
  Suggested: link from `[[Concept Z]]`, which discusses the same problem.

## Contradictions (1)
- `[[Entity A]]` claims X, but `[[Source B]]` (more recent) says ¬X.
  Suggested: update `[[Entity A]]` with the new evidence and a contradiction callout.

## Missing pages (2)
- "Corrigibility" appears in 5 pages without its own page.
- "RLHF" appears in 4 pages without its own page.

## Suggested sources to seek out
- A primary source on [topic Y] — currently only secondary coverage.

## Schema drift
- The schema says source pages live in `wiki/sources/`, but the last 3 ingests
  put them in `wiki/articles/`. Pick one and fix the others.
```

### Cadence

Lint after every ~10 ingests, or any time the user feels the wiki is getting messy. It's also worth running before a "review" session where the user wants to read through the wiki as a synthesis.

---

## A note on tone

The pattern only works if the pages themselves are good. Write like a working researcher's notebook — confident where the sources support it, hedged where they don't, frank about what's missing. Don't pad. Don't be over-formal. Don't write for an imaginary audience. The user is the only reader, and they trust direct prose more than they trust polish.
