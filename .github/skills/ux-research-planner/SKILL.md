````markdown
---
name: ux-research-planner
description: Create concise, high-signal UX research plans and interview guides that focus on decision-making, real workflows, and evidence-backed insights.
---

# UX Research Planner

Use this skill when the user wants a UX research plan, interview guide, customer conversation plan, or research discussion guide written into a Markdown file.

This skill is optimized for concise discovery plans. It should reduce noise, force prioritization, and produce questions that lead to strong evidence rather than surface-level opinions.

## What this skill does

Given a research brief and a target Markdown file, this skill:

1. Clarifies the learning goal behind the conversation.
2. Narrows the plan to the fewest themes needed to make a decision.
3. Writes a concise research plan and interview guide.
4. Encodes quality controls so the conversation yields concrete, defensible insights.

## Core principles

### 1. Optimize for decisions, not completeness

A good research plan exists to reduce uncertainty around a specific product or strategy decision.

- Start from the decision to be made.
- List only the learning goals that would change that decision.
- Cut any topic that is merely “nice to know”.

### 2. Keep the scope intentionally small

For a 30-45 minute customer conversation, prefer:

- 1 primary objective
- 3-4 research themes maximum
- 2-4 core questions per theme
- 1 optional parking-lot theme for stretch time

If the plan tries to answer too many questions, it will produce shallow answers to all of them.

### 3. Ask for reality, not hypotheticals first

Prioritize questions about:

- the most recent example
- current workflow
- tools used today
- handoffs and approvals
- failure points
- frequency and impact
- concrete artifacts, logs, or PRs

Only ask future-looking or ideal-state questions after grounding in current behavior.

### 4. Design questions to reveal evidence

Strong questions produce answers with:

- a recent example
- named stakeholders or personas
- specific triggers, thresholds, or rules
- observable behavior
- decision criteria
- consequences when things go wrong

Weak questions invite generic reactions like “that would be helpful”.

### 5. Filter out superficial insights

Treat an insight as high quality only if it is backed by at least one of:

- a specific recent story
- a workflow walkthrough
- a real artifact
- a repeated pattern across participants
- a clear tradeoff or trust boundary

If a statement is vague, always probe with:

- “Can you walk me through the last time that happened?”
- “Who was involved?”
- “What did you do next?”
- “How often does this happen?”
- “What would make that safe enough to use?”

### 6. Capture trust boundaries explicitly

When researching AI or automation, always identify:

- what users allow autonomously
- what requires approval
- what is never acceptable
- what evidence increases confidence
- which persona owns the final decision

### 7. End with synthesis-ready outputs

The plan should make it easy to capture:

- evidence-backed insights
- persona differences
- decision criteria
- trust thresholds
- ranked opportunities for follow-up

## Recommended output structure

Use this structure unless the user asks for another format:

```markdown
# [Study Title]

## Summary
- Objective
- Why now
- Format / duration
- Participants / personas
- Success criteria
- Out of scope

## Research themes
### Theme 1
- What we need to learn
- Core questions
- Signals to listen for

### Theme 2
...

## Interview guide
- Intro
- Warm-up
- Theme-by-theme questions with probes
- Wrap-up

## Evidence quality bar
- What counts as a strong answer
- How to probe beyond generic responses

## Outputs
- What will be synthesized after the call
- What should be parked for future sessions
```

## Operating rules

- Keep the plan concise and scannable.
- Prefer bullets over long paragraphs.
- Do not include filler sections just because they appear in formal templates.
- Tie every section back to a learning goal or decision.
- Use clear timeboxes when drafting a discussion guide.
- Separate primary topics from optional stretch topics.
- When the topic is agentic or AI-driven, explicitly include trust, governance, and human oversight.
- When personas are uncertain, make persona identification a first-class research objective.

## Anti-noise checklist

Before finalizing, remove anything that:

- does not support a decision
- duplicates another question
- could be answered from internal docs instead of customer research
- is too broad for one call
- asks for opinions before behavior
- asks multiple things in one question

## Execution checklist

1. Identify the decision or uncertainty.
2. Define one primary objective.
3. Choose 3-4 themes maximum.
4. Write open-ended questions that start with current behavior.
5. Add probes for examples, artifacts, thresholds, and stakeholders.
6. Add an evidence-quality section.
7. Add follow-up outputs and future-session parking lot.
8. Write or update the target Markdown file.

````