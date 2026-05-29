# PersonalWiki

An LLM-maintained knowledge base built on a three-layer architecture: raw sources, a structured wiki, and a schema that governs how the two interact.

## Architecture

### Raw Sources (read-only)

Immutable source material that feeds the wiki. These directories are never modified by the LLM.

| Directory | Content |
|---|---|
| `Research/` | Research sprint artifacts |
| `Writeups/` | Polished design writeups |
| `Terraform Documentation Reference/` | Local Terraform docs reference |

### Wiki (`wiki/`)

The LLM-maintained knowledge layer. Pages are created, updated, and cross-referenced automatically as new sources are ingested.

```
wiki/
  index.md        # content catalog
  log.md          # append-only operation log
  sources/        # one summary per ingested source
  entities/       # people, teams, products, companies
  concepts/       # ideas, methodologies, patterns
  projects/       # initiatives, features, product areas
  syntheses/      # cross-cutting analyses and comparisons
```

### Schema (`AGENTS.md`)

Defines page conventions, workflows (ingest, query, lint), and structural rules. Co-evolved by the user and LLM over time.

## Workflows

- **Ingest** -- Add a new source document to the wiki. The LLM reads it, creates summary and entity/concept/project pages, and updates the index.
- **Query** -- Ask a question. The LLM consults the wiki index, reads relevant pages, and synthesizes an answer with citations.
- **Lint** -- Run a health check on the wiki for orphan pages, broken links, stale content, and data gaps.

## Page Format

Every wiki page uses YAML frontmatter with `type`, `created`, `updated`, `sources`, and `tags` fields. Cross-references use `[[wikilinks]]` (Obsidian-style).
