# AGENTS.md

Schema for the LLM-maintained wiki in this repository. This is the canonical instruction file -- all other instruction files (`CLAUDE.md`, `OPENCODE.md`, `.github/copilot-instructions.md`) defer to this one.

## Three-Layer Architecture

### Raw Sources (immutable -- never modify these)

Existing directories treated as raw source material. The LLM reads from them but never edits them.

| Directory | Content |
|---|---|
| `HashiCorp Planning and Notes/` | Working notes, meeting notes, product thinking |
| `Transcribednotes/` | Raw speech-to-text meeting transcripts |
| `Terraform Documentation Reference/` | Local Terraform docs reference |
| `Helios Design System Reference/` | Local HDS design system reference |
| `Research/` | Research sprint artifacts |
| `Writeups/` | Polished design writeups |
| `slidedeck/` | Presentation material (HTML) |

### Wiki (LLM-maintained)

```
wiki/
  index.md        # content catalog -- read this first on any query
  log.md          # append-only chronological record of operations
  sources/        # one summary page per ingested source
  entities/       # pages for people, teams, products, companies
  concepts/       # pages for ideas, methodologies, patterns
  projects/       # pages for initiatives, features, product areas
  syntheses/      # cross-cutting analyses, comparisons, evolving theses
```

The LLM owns everything under `wiki/`. It creates pages, updates them when new sources arrive, maintains cross-references, and keeps everything consistent. The user reads the wiki; the LLM writes it.

### Schema (this file)

`AGENTS.md` defines structure, conventions, and workflows. Co-evolved by the user and LLM over time.

## Page Conventions

Every wiki page uses this format:

```markdown
---
type: source | entity | concept | project | synthesis
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []          # list of raw source file paths that inform this page
tags: []
---

# Page Title

Content here. Use [[wikilinks]] for cross-references to other wiki pages.
```

Rules:
- One concept per page. If a page covers two distinct things, split it.
- Use `[[wikilinks]]` (Obsidian-style) for all cross-references between wiki pages.
- When referencing a raw source, use a relative path: `[label](../Transcribednotes/file.md)`.
- Keep pages concise. Prefer structured sections (bullets, tables) over prose.
- Update the `updated` date and `sources` list whenever revising a page.

## Workflows

### Ingest

Trigger: user adds a new source or says "ingest [file/directory]".

1. Read the source document(s).
2. Discuss key takeaways with the user (unless they ask for batch/unattended mode).
3. Write a summary page in `wiki/sources/`. Filename: slugified source title, e.g. `workspace-recovery-research-plan.md`.
4. Create or update entity, concept, and project pages as needed. A single source may touch many wiki pages.
5. Update `wiki/index.md` -- add new pages, update summaries for modified pages.
6. Append an entry to `wiki/log.md`:
   ```
   ## [YYYY-MM-DD] ingest | Source Title
   - Source: `path/to/raw/file.md`
   - Pages created: [[page1]], [[page2]]
   - Pages updated: [[page3]]
   ```

### Query

Trigger: user asks a question about the knowledge base.

1. Read `wiki/index.md` to find relevant pages.
2. Read those pages (and follow cross-references if needed).
3. Synthesize an answer with citations to specific wiki pages.
4. If the answer is substantial and reusable, offer to file it as a new page in `wiki/syntheses/`.
5. If filing a new page, update `wiki/index.md` and append to `wiki/log.md`.

### Lint

Trigger: user says "lint the wiki" or "health check".

Check for and report:
- Orphan pages (no inbound links from other wiki pages)
- Broken `[[wikilinks]]` pointing to non-existent pages
- Stale pages that newer sources have superseded
- Important concepts mentioned across multiple pages but lacking their own page
- Missing cross-references between related pages
- Data gaps that could be filled with additional sources

Append a lint entry to `wiki/log.md` with findings and actions taken.

## Index Format

`wiki/index.md` is organized by page type. Each entry has a link and a one-line summary:

```markdown
## Sources
- [[workspace-recovery-research-plan]] - Research plan for workspace recovery feature (3 participants, JTBD framework)

## Entities
- [[hcp-terraform]] - HashiCorp's managed Terraform platform (formerly TFC)

## Concepts
- [[jobs-to-be-done]] - Research framework: When [circumstance] / I want to [goal] / So that [motivation]

## Projects
- [[ui-refresh]] - Multi-page UI refresh initiative (Project Sparkle) using Helios Design System

## Syntheses
- [[security-remediation-landscape]] - Comparison of manual vs AI-powered vulnerability remediation approaches
```

## What Not to Modify

- **Raw source directories** listed above -- read only, never edit.
- **Design pipeline** at `HashiCorp Planning and Notes/Core Cloud/pocket-product-designer-bootstrap/` -- separate project with its own `CLAUDE.md` and `PROCESS.md`. Not part of the wiki.
- **Templates** in the pipeline's `templates/` directory.

## Design Pipeline (separate concern)

The only executable code in this repo. Located at:
```
HashiCorp Planning and Notes/Core Cloud/pocket-product-designer-bootstrap/
```

All `just` commands run from that directory. First-time setup: `./setup.sh`

```bash
just storybook        # dev server on port 6007
just storybook-build  # static build
just showcase-dev     # Vite dev server
just showcase-build   # single-file HTML -> output/05.showcases/
just build            # both storybook + showcase
just reset            # destructive: clears output/ except READMEs
```

No ESLint, Prettier, or test framework. Validate visually via `just storybook` or `just showcase-build`.

Read the pipeline's own `PROCESS.md` and `CLAUDE.md` before changing pipeline output. Load the `hashi-designer` skill before design work.

## Transcript Summarization

When processing raw transcripts from `Transcribednotes/` (outside the wiki workflow):
- Skill: `.github/skills/raw-notes-summarizer/`
- Prompt: `.github/prompts/summarize-notes.prompt.md`
- Updates the transcript file in place; preserves raw content under `## Raw Log`

This can feed into the wiki: after summarizing a transcript, ingest the summarized version into the wiki.

## Sensitive Data

- Raw sources may contain customer names, enterprise account details, and occasional credentials.
- Never copy secrets/tokens into wiki pages, new files, or commits.
- Generalize customer-identifying details when writing wiki pages (e.g. "a large financial services customer" instead of the company name).

## Git

- No remote is configured.
- No CI workflows exist.
