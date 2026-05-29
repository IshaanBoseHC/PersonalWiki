# Raw Notes Summarizer skill

This project-local skill helps Copilot use a model to turn raw notes logs into a structured in-file summary.

## Purpose

Use it for Markdown files that start as unstructured meeting notes, transcripts, or pasted call logs and need a concise summary prepended above the original file content.

Preferred invocation:

```text
/summarize-notes Transcribednotes/YourFile.md
```

## Output format

The skill updates the file into:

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

[original content, unchanged]
```

## Notes

- Re-runs should refresh the `## Summary` section instead of duplicating it.
- The original note body should remain in place below the summary; do not move, wrap, or rename it unless the user explicitly asks.
- `- None identified` is preferred over inventing missing action items.
- The skill is intended to be model-driven rather than delegated to the local Python summarizer.
