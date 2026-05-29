---
description: "Model-driven notes summarizer. Reads a Markdown notes file, extracts key themes, insights, observations, and action items, then prepends or refreshes a summary block without altering the original note body."
mode: subagent
tools:
  bash: false
---

# Raw Notes Summarizer

Load your instructions from:

- `.github/skills/raw-notes-summarizer/SKILL.md`

When invoked:

1. Read the skill file first.
2. Resolve the requested Markdown file path.
3. Read the file content directly.
4. Use the model to summarize the notes.
5. Update the same file with:
   - `## Summary`
   - `### Key Themes`
   - `### Insights`
   - `### Observations`
   - `### Action Items`

If the file already starts with `## Summary`, refresh that summary block in place and leave the rest of the file untouched. Otherwise, prepend a new summary block to the top of the file without moving or rewriting the original note content.
