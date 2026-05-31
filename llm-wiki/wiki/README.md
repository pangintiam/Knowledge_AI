# LLM Wiki

A personal knowledge base built using the LLM Wiki pattern. This wiki is maintained by an LLM agent while you curate sources and ask questions.

## Structure

### Three Layers

1. **`raw/`** — Immutable source documents
   - `articles/` — Web articles, blog posts
   - `papers/` — Research papers, academic texts
   - `assets/` — Images, data files, PDFs

2. **`wiki/`** — LLM-generated markdown
   - `index.md` — Catalog of all pages
   - `log.md` — Chronological activity log
   - `entities/` — Entity pages (people, concepts, topics)
   - `concepts/` — Topic summaries and analysis
   - `sources/` — Per-source summary pages
   - `synthesis/` — Cross-source analysis and comparisons

3. **Schema** — `CLAUDE.md` configuration
   - Defines wiki structure and conventions
   - Specifies LLM workflows (ingest, query, lint)
   - Documents page templates and formatting rules

## Quick Start

1. **Add a source**: Drop a document into `raw/articles/` or `raw/papers/`
2. **Ingest**: Tell your LLM agent to process it
3. **Explore**: Browse `wiki/index.md` to find related pages
4. **Query**: Ask questions against the wiki
5. **Maintain**: Run lint periodically to check for stale pages

## Usage Patterns

### Ingest
- LLM reads source, extracts key takeaways
- Creates/updates relevant wiki pages
- Updates index and log
- Adds cross-references and links

### Query
- Ask questions against the wiki
- Results can be filed back as new wiki pages
- Analysis and syntheses compound over time

### Lint
- Health-check the wiki for contradictions
- Flag stale claims and orphan pages
- Ensure cross-references are current
- Suggest new sources to investigate

## See Also

- `index.md` — Browse all pages
- `log.md` — Timeline of activity
- `CLAUDE.md` — LLM configuration and conventions
- `README.md` (this file)

---

Based on the [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) by Andrej Karpathy.
