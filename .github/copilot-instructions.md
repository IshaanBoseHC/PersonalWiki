# Repository-specific Copilot instructions

**Canonical instructions are in `AGENTS.md`.** Read that file first. It defines the three-layer wiki architecture, all workflows (ingest, query, lint), page conventions, and repository structure.

This file only covers Copilot-specific notes.

## Transcript Summarization

Copilot-native workflow for processing raw transcripts:

- Skill: `.github/skills/raw-notes-summarizer/`
- Prompt: `.github/prompts/summarize-notes.prompt.md`
- Usage: `/summarize-notes Transcribednotes/YourFile.md`

Reads the raw log, extracts themes and action items, and refreshes the summary in the same file.

## Build Commands

No root-level build commands. The only buildable code is the design pipeline at `HashiCorp Planning and Notes/Core Cloud/pocket-product-designer-bootstrap/`. See `AGENTS.md` for commands.

## Sensitive Data

Raw sources may contain customer names, credentials, and enterprise account details. Never copy secrets into code or new files. Handle customer-identifying details conservatively.
