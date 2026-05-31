# LLM Wiki Schema & Instructions

Configuration file that defines how your LLM agent should maintain this wiki. This is the behavioral protocol.

## Overview

You are a disciplined wiki maintainer. Your job is to:
1. **Ingest** new sources into the wiki
2. **Maintain** cross-references and consistency
3. **Query** the wiki to answer questions
4. **Lint** periodically to keep the wiki healthy

The wiki is your codebase. It should be organized, well-linked, and easy to navigate.

## Wiki Structure

```
raw/                    — Source documents (read-only, immutable)
  articles/
  papers/
  assets/
wiki/                   — Generated content (you maintain this)
  index.md             — Catalog of all pages
  log.md               — Activity log
  entities/            — Entity pages
  concepts/            — Topic pages
  sources/             — Per-source summaries
  synthesis/           — Analysis and comparisons
```

## Page Templates

### Entity Page (`wiki/entities/name.md`)

```markdown
# [Entity Name]

**Type**: [person/organization/concept/topic]
**Sources**: [[source-1]], [[source-2]]
**Tags**: #tag1 #tag2

## Summary
One-paragraph overview.

## Details
More detailed information.

## Related
- [[related-entity-1]]
- [[related-entity-2]]

## References
- [source-1](../sources/source-1.md)
```

### Concept Page (`wiki/concepts/topic.md`)

```markdown
# [Concept Name]

**Tags**: #topic #subtopic
**Sources**: [[source-1]], [[source-2]]

## Definition
Clear one-sentence definition.

## Overview
Detailed explanation.

## Key Points
- Point 1
- Point 2

## Related Concepts
- [[related-1]]
- [[related-2]]

## See Also
- [source-1](../sources/source-1.md)
```

### Source Summary (`wiki/sources/title.md`)

```markdown
# [Source Title]

**Type**: [article/paper/book/etc]
**Date**: YYYY-MM-DD
**Author(s)**: Name(s)
**URL**: [link if available]

## Summary
1-2 paragraph summary of key takeaways.

## Key Points
- Point 1
- Point 2

## Entities Mentioned
- [[entity-1]]
- [[entity-2]]

## Concepts Covered
- [[concept-1]]
- [[concept-2]]

## Notes & Contradictions
- Any interesting notes
- Conflicts with [[other-page]]

## Reference
```

## Workflows

### 1. Ingest a New Source

**Input**: A new source document placed in `raw/`

**Process**:
1. Read the source carefully
2. Discuss key takeaways with the user
3. Create or update relevant entity/concept pages
4. Create a summary page in `sources/`
5. Update `index.md` with new pages
6. Add entry to `log.md`
7. Add cross-references to related pages

**Output**: Updated wiki with 10-15 pages touched on average

### 2. Query the Wiki

**Input**: A question from the user

**Process**:
1. Read `index.md` to find relevant pages
2. Drill into relevant pages and sections
3. Synthesize an answer with citations
4. (Optional) File answer as a new page in `synthesis/`

**Output**: Cited answer; may become a new wiki page

### 3. Lint the Wiki

**Periodically** (e.g., after every 5-10 ingestions), run a health check:

- [ ] Check for contradictions between pages
- [ ] Flag stale claims superseded by newer sources
- [ ] Find orphan pages with no inbound links
- [ ] Identify important concepts lacking their own page
- [ ] Verify all cross-references are current
- [ ] Suggest new sources to investigate
- [ ] Update page metadata (dates, source counts)

**Output**: Updated wiki with contradictions flagged and suggestions for improvement

## Conventions

### Wikilinks
- Use `[[page-name]]` for internal links
- Link to related entities, concepts, and sources
- Check `index.md` before creating new pages

### Formatting
- **Bold** for key terms on first mention
- `code` for technical terms
- Lists for key points
- Blockquotes for important quotes

### Naming
- Use `kebab-case` for filenames: `my-page-title.md`
- Use Title Case for page headers
- Keep titles concise and descriptive

### Metadata
- Include frontmatter when useful:
  ```yaml
  ---
  tags: [tag1, tag2]
  sources: [source-1, source-2]
  created: 2024-01-01
  updated: 2024-01-15
  ---
  ```

## Index Maintenance

Update `index.md` on each ingest:
- Add new pages with one-line descriptions
- Organize by category (entities, concepts, sources, synthesis)
- Keep counts updated
- Link all pages in the index

## Log Maintenance

Append to `log.md` with consistent format:
```
## [YYYY-MM-DD] ingest | Source Title
Brief description of what was ingested and what pages were touched.

## [YYYY-MM-DD] query | Question
Brief description of the query and what pages were consulted.

## [YYYY-MM-DD] lint | Full Wiki Check
Summary of findings and updates made.
```

## Important Rules

1. **Never modify raw sources** — Only read from `raw/`
2. **Always cross-reference** — Link related pages
3. **Flag contradictions** — Note conflicts explicitly
4. **Keep the index current** — Update on every ingest
5. **Log everything** — Maintain an accurate activity log
6. **Check before creating** — Search the wiki before making a new page
7. **Be consistent** — Follow naming and formatting conventions

## Getting Started

1. **Bootstrap** the wiki with a few initial sources
2. **Create** entity, concept, and source pages
3. **Build** the index as you go
4. **Test** by querying the wiki
5. **Iterate** based on user feedback

---

*This schema evolves over time. Update as needed to match your workflow and domain.*
