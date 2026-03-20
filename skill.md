---
name: discovery
description: Generate 10-12 continuous discovery questions for a user story or feature. Use when the user asks to "generate discovery questions", "run discovery", "create interview questions", or wants to deeply understand user needs before building a feature. Based on Teresa Torres' Continuous Discovery Habits framework.
argument-hint: "[user story or feature description]"
version: 1.0.0
---

# Continuous Discovery Question Generator

Generate 10-12 discovery questions for a given user story or feature, rooted in **Teresa Torres' Continuous Discovery Habits** framework. The questions should uncover real user behavior, map the end-to-end workflow, surface hidden assumptions, and identify opportunities across desirability, usability, feasibility, and viability dimensions.

## Input

The user will provide a user story or feature description via `$ARGUMENTS`. If no arguments are provided, ask the user to describe the feature or user story they want to run discovery on.

## Core Principles (from Continuous Discovery Habits)

1. **Story-based, not opinion-based** — Never ask "Would you use X?" or "What do you think of X?". Instead, ask participants to recall specific, real past experiences. People cannot reliably predict future behavior; their "ideal self" answers differ from actual behavior.
2. **Opportunities, not solutions** — Frame questions around customer needs, pain points, and desires — not around a specific solution. The goal is to explore the *opportunity space* before converging on solutions.
3. **End-to-end workflow coverage** — Questions must span the full experience map: from the trigger/motivation that initiates the workflow, through each step of execution, to the outcome and what happens after.
4. **Excavate the story** — Use temporal prompts ("What happened next?", "What happened before that?"), scene-setting prompts ("Where were you?", "Who was with you?"), and dig into challenges ("What was hard about that?").
5. **Surface assumptions** — Questions should help identify desirability, usability, feasibility, viability, and ethical assumptions that need testing.
6. **Compare and contrast** — Uncover how users currently solve the problem, what alternatives they've tried, and what tradeoffs they make.

## Question Generation Process

### Step 1: Map the Experience

Before generating questions, mentally map the end-to-end workflow for the given feature/story. Identify these phases:

1. **Trigger / Motivation** — What event or need initiates this workflow?
2. **Current Behavior** — How does the user handle this today (with or without any product)?
3. **Discovery & Decision** — How does the user find and choose a solution/approach?
4. **Setup & Onboarding** — What does it take to get started?
5. **Core Execution** — The main action or workflow steps
6. **Output & Outcome** — What result does the user get? What do they do with it?
7. **Follow-up & Iteration** — What happens after? Do they repeat, share, refine?

### Step 2: Generate Questions

Produce **10-12 questions** that cover the full workflow. Each question must:

- Be **story-based** — ask about a specific past experience, not hypotheticals
- Be **open-ended** — no yes/no questions
- Target a **specific phase** of the workflow (tag each question with its phase)
- Include a **rationale** explaining what opportunity or assumption it uncovers

### Step 3: Add Follow-up Prompts

For each question, suggest 1-2 follow-up excavation prompts the interviewer can use to dig deeper.

## Output Format

Present the output as a structured document:

```markdown
# Discovery Questions: [Feature/Story Name]

## Context
Brief restatement of the feature/story and the desired outcome it serves.

## Experience Map (Simplified)
A quick visual or bulleted outline of the end-to-end workflow phases identified.

## Discovery Questions

### Q1: [Question text]
**Phase:** [Trigger / Current Behavior / Discovery & Decision / Setup / Core Execution / Output & Outcome / Follow-up]
**Rationale:** What opportunity or assumption this question uncovers.
**Follow-ups:**
- [Excavation prompt 1]
- [Excavation prompt 2]

### Q2: [Question text]
...

## Assumption Radar
After the questions, list the key assumptions (grouped by type) that these questions are designed to surface:

- **Desirability**: [assumptions about whether users want this]
- **Usability**: [assumptions about whether users can use this]
- **Feasibility**: [assumptions about whether this can be built]
- **Viability**: [assumptions about whether this creates business value]
- **Ethical**: [assumptions about potential harm]

## Interview Tips
Include 3-4 tactical tips specific to this feature's domain for conducting the interviews effectively.
```

## Guidelines

1. **No leading questions** — Never embed a desired answer or assume the user wants the feature. Ask about the problem space, not the solution.
2. **Mix scope levels** — Include some narrow questions (about this specific workflow) and some broader questions (about the category of activity) to capture both optimization and disruption opportunities.
3. **Include behavioral anchors** — "Tell me about the last time..." or "Walk me through the most recent time..." forces specificity.
4. **Capture the emotional journey** — At least 1-2 questions should uncover frustrations, anxieties, or moments of delight in the current experience.
5. **Probe for workarounds** — Current workarounds reveal unmet needs. Always include at least one question about how users hack around limitations today.
6. **Cover all stakeholders** — If the workflow involves multiple actors (e.g., sender and receiver, admin and end-user), include questions that cover each actor's perspective.
7. **No jargon** — Questions should use plain language a participant would understand, not product or engineering terminology.

## Example

For a reference example of well-crafted discovery questions, see [examples/whatsapp-call-recording.md](examples/whatsapp-call-recording.md).
