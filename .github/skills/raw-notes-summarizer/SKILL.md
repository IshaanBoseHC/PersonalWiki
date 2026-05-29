---
name: raw-notes-summarizer
description: Use Copilot's model to read a raw notes log, extract key themes, insights, observations, and action items, then prepend or refresh the summary in the same Markdown file.
---

# Raw Notes Summarizer

Use this skill when the user wants Copilot to read a raw meeting log, transcript, or notes dump with a model and write a structured summary back into the original file.

This skill is model-driven. Do not delegate the core summarization to the local Python summarizer.

## What this skill does

Given a Markdown notes file, this skill:

1. Reads the original notes content.
2. Extracts:
   - Key Themes
   - Insights
   - Observations
   - Action Items
3. Writes the result back into the same file by prepending or refreshing a summary block using this structure:

```markdown
## Summary

**Main Theme:** ...

### Key Themes

- ...

### Insights

- ...

### Observations

- ...

### Action Items

- ...

---

[original notes content, unchanged]
```

## Usage

Use direct requests such as:

- `summarize this notes file`
- `prepend a summary to Transcribednotes/Filename.md`
- `refresh the summary in this transcript`
- `/summarize-notes Transcribednotes/Filename.md`

If the user does not provide a path, ask for the specific file to summarize.

## Operating rules

- Read the file yourself and use the model to produce the summary.
- Preserve the original notes in place below the summary.
- Do not delete, move, wrap, rename, or clean the existing note body unless the user explicitly asks.
- If the file already starts with `## Summary`, treat that top summary block as replaceable and refresh it instead of appending a second one.
- If the file contains both `## Raw Log` and `## Summary` from an older format, treat `## Raw Log` as the canonical source for summarization, but do not remove the old content unless the user explicitly asks for a conversion.
- Keep bullets factual and grounded in the source notes.
- Do not invent action items. If none are present, write `- None identified`.
- Prefer explicit owners in action items when the notes name one.
- Keep the summary as detailed as possible, but have a summarized main theme at the top.

## Extraction guidance

### Key Themes

Capture the major recurring topics or workstreams. Favor short phrases over single words.

### Insights

Capture the most important takeaways, decisions, risks, or implications that someone would need to understand the conversation quickly.

### Observations

Capture patterns, concerns, open tensions, blockers, or notable signals from the notes. These can be softer than insights, but they still need to be grounded in the source.

### Action Items

Capture explicit next steps, owners, or follow-ups. Include implied next steps only when the notes make them clear.

## Output quality bar

- The summary should help someone extract the most important information from the notes in a way that if they were to come back 5 months later, they would understand all that happened.
- The summary should not read like a meeting recap full of filler.
- Prefer short phrases for themes and concise bullets for the other sections.

## Execution checklist

1. Resolve the target Markdown file path.
2. Read the current file content.
3. If the file already contains `## Raw Log`, extract that section as the source notes. Otherwise, use the original file body below any existing top summary block.
4. Generate a summary with these sections:
   - `**Main Theme:** ...`
   - `### Key Themes`
   - `### Insights`
   - `### Observations`
   - `### Action Items`
5. Update the file to:
   - prepend a new `## Summary` block if one does not already exist
   - or replace the existing top `## Summary` block if one is already present
   - preserve the original note content below the summary without moving or rewriting it
6. Confirm which file was updated.
