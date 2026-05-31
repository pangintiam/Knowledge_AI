# Activity Log

Chronological record of all ingestions, queries, and maintenance operations. Each entry is prefixed with a consistent format for easy parsing.

## Format

```
## [YYYY-MM-DD] [operation] | [title/description]
Brief summary of what was done.
```

Example queries:
- `grep "^## \[" log.md | tail -10` — Last 10 entries
- `grep "ingest" log.md | tail -5` — Last 5 ingestions
- `grep "lint" log.md` — All lint operations

---

*Log entries start here. Append-only record.*
