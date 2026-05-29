# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

**Canonical instructions are in `AGENTS.md`.** Read that file first. It defines the three-layer wiki architecture, all workflows (ingest, query, lint), page conventions, and repository structure.

This file only covers Claude-specific configuration.

## Claude Code Permissions

Configured in `.claude/settings.local.json`:
- WebFetch access to `developer.hashicorp.com` and `helios.hashicorp.design`
- Bash commands: `wc`, `cat`, `python3`, `unzip`, `open`, `textutil`
- MCP tools: `paper` (artboard/screenshot), `figma` (design generation)

## Skills

- `hashi-designer` -- load before any design pipeline work. Installed by `setup.sh` in the pipeline project.
- `raw-notes-summarizer` -- `.github/skills/raw-notes-summarizer/` for transcript processing.

## Repository Overview

Personal Obsidian knowledge workspace for a Product Designer at HashiCorp, focused on HCP Terraform. Contains working notes, research, transcripts, reference material, and a design pipeline project. See `AGENTS.md` for the full directory map.

The wiki layer (`wiki/`) is LLM-maintained. See `AGENTS.md` for ingest, query, and lint workflows.

## Abbreviations

Common abbreviations in the raw sources:
- **TFC**: Terraform Cloud (now HCP Terraform)
- **HCP**: HashiCorp Cloud Platform
- **PRD/RFC/PRFAQ**: Product Requirements Doc / Request for Comments / Press Release + FAQ
- **JTBD/CUJ**: Jobs to Be Done / Critical User Journey
- **HDS**: Helios Design System
- **PLG**: Product-Led Growth
- **SBOM/CVE**: Software Bill of Materials / Common Vulnerabilities and Exposures
- **RUM**: Resource Under Management (pricing metric)
- **AGX/AGF/AIC**: Agentic team / Agent Framework / Agentic Infrastructure Component
