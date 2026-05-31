# LLM Wiki

A personal knowledge base using the **LLM Wiki pattern** — an approach where an LLM agent incrementally builds and maintains a persistent, interlinked wiki that compounds over time.

## The Idea

Instead of just retrieving information from raw documents at query time (like RAG), the LLM:
- **Ingests** new sources and integrates them into the wiki
- **Maintains** cross-references and contradictions
- **Synthesizes** knowledge across documents
- **Keeps the wiki current** as new information arrives

The wiki is a persistent artifact. You never write it yourself — the LLM does the maintenance work. You're in charge of sourcing, exploration, and asking good questions.

## Three Layers

1. **Raw Sources** (`raw/`) — Your curated collection of documents
   - Read-only — the LLM reads but never modifies
   - Your source of truth

2. **Wiki** (`wiki/`) — LLM-generated markdown
   - Summaries, entity pages, concepts, synthesis
   - The LLM owns this entirely
   - You read it; the LLM maintains it

3. **Schema** (`CLAUDE.md`) — Configuration for the LLM
   - Defines structure, conventions, workflows
   - The behavioral protocol
   - Co-evolve with your LLM as you discover what works

## Getting Started

1. **Review** `CLAUDE.md` for the LLM schema and conventions
2. **Add sources** to `raw/articles/` or `raw/papers/`
3. **Tell your LLM** to ingest sources
4. **Browse** `wiki/index.md` to see what's been created
5. **Ask questions** and let the LLM update the wiki

## Key Files

- `CLAUDE.md` — LLM configuration and instructions
- `wiki/index.md` — Catalog of all pages
- `wiki/log.md` — Chronological activity log
- `wiki/README.md` — Detailed wiki guide

## Workflows

**Ingest**: Drop a source → LLM reads → updates 10-15 wiki pages → updates index & log

**Query**: Ask a question → LLM searches wiki → synthesizes answer with citations → (optionally files answer as new page)

**Lint**: Periodically health-check for contradictions, stale claims, orphans, missing links

## Why It Works

Maintaining a traditional wiki is tedious — updating cross-references, keeping summaries current, tracking contradictions. Humans abandon wikis because the maintenance burden grows faster than the value. **LLMs don't get bored**. They update all 15 files in one pass. The wiki stays maintained because the cost is near zero.

The human's job: curate sources, direct analysis, ask good questions.
The LLM's job: everything else.

## Examples of Use

- **Personal**: Track goals, health, self-improvement — file journal entries, articles, podcast notes
- **Research**: Go deep on a topic — read papers, build a comprehensive wiki with an evolving thesis
- **Reading**: File chapters, build pages for characters, themes, connections
- **Business**: Maintain internal wiki from Slack, meeting transcripts, customer calls
- **Hobby**: Deep-dive into any topic with organized, cross-referenced knowledge

## See Also

- [Original LLM Wiki Pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) by Andrej Karpathy
- `wiki/README.md` — Detailed structure guide
- `CLAUDE.md` — Full schema and instructions

---

**Status**: Ready to use. Add sources and start building your knowledge base.
