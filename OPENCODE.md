# OPENCODE.md

This file provides guidance to OpenCode when working in this repository.

**Canonical instructions are in `AGENTS.md`.** Read that file first. It defines the three-layer wiki architecture, all workflows (ingest, query, lint), page conventions, and repository structure.

This file only covers OpenCode-specific notes.

## Skills

- `hashi-designer` -- load before any design pipeline work. Installed to `.opencode/skills/hashi-designer/` by the pipeline's `setup.sh`.
- `raw-notes-summarizer` -- `.github/skills/raw-notes-summarizer/` for transcript processing.

## Repository Overview

Personal Obsidian knowledge workspace for a Product Designer at HashiCorp, focused on HCP Terraform. Contains working notes, research, transcripts, reference material, and a design pipeline project. See `AGENTS.md` for the full directory map.

The wiki layer (`wiki/`) is LLM-maintained. See `AGENTS.md` for ingest, query, and lint workflows.
