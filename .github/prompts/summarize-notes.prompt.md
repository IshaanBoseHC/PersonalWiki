---
name: summarize-notes
description: Use Copilot to summarize a raw notes file and append or refresh a structured summary in the same file.
argument-hint: Path to the Markdown notes file to summarize
---

# Summarize Notes

Use the [raw-notes-summarizer](../skills/raw-notes-summarizer/SKILL.md) skill for this task.

## Goal

Read the Markdown file at `${input:filePath}`, use Copilot's model to extract:

- Key Themes
- Insights
- Observations
- Action Items

Then rewrite the same file so it contains:

```markdown
## Raw Log

[original notes content]

---

## Summary

### Key Themes
- ...

### Insights
- ...

### Observations
- ...

### Action Items
- ...
```

## Rules

1. Treat `${input:filePath}` as required input.
2. If the path is missing, invalid, or not a Markdown file, stop and ask for a valid Markdown file path.
3. Follow the instructions in the [raw-notes-summarizer](../skills/raw-notes-summarizer/SKILL.md) skill.
4. Use the model to perform the summarization. Do not call the local Python summarizer for the core summarization work.
5. If the file already contains `## Raw Log` and `## Summary`, use the `## Raw Log` section as the source notes and refresh the summary instead of appending a duplicate block.
6. Keep bullets factual, concise, and grounded in the notes.
7. Use `- None identified` when there are no clear action items.
8. Be detailed and specific in the summary, but do not include information that cannot be directly supported by the notes.
9. After updating the file, confirm the update with a message that includes the file path.

## Output

- Update the target file in place.
- Then respond with a short confirmation that includes the file path updated.
