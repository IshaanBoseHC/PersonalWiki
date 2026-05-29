````prompt
---
name: plan-ux-research
description: Create or refresh a concise UX research plan in a Markdown file using the project UX research planner skill.
argument-hint: Path to the Markdown file where the research plan should be written
---

# Plan UX Research

Use the [ux-research-planner](../skills/ux-research-planner/SKILL.md) skill for this task.

## Goal

Write or refresh a concise, actionable UX research plan in `${input:filePath}` using the current conversation context as the brief.

## Rules

1. Treat `${input:filePath}` as required input.
2. If the path is missing, invalid, or not a Markdown file, stop and ask for a valid Markdown file path.
3. Follow the instructions in the [ux-research-planner](../skills/ux-research-planner/SKILL.md) skill.
4. Keep the plan concise and decision-oriented.
5. Prefer current-state, behavior-first questions over broad hypothetical questions.
6. Include guidance for filtering out superficial insights.
7. If the file already contains a research plan, refresh it in place instead of duplicating it.

## Output

- Update the target file in place.
- Then respond with a short confirmation that includes the file path updated.

````