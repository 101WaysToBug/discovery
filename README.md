# /discovery

A [Claude Code](https://claude.com/claude-code) skill that generates 10-12 continuous discovery questions for any user story or feature, rooted in Teresa Torres' [Continuous Discovery Habits](https://www.producttalk.org/) framework.

## Quick Start

```bash
# 1. Install the skill
git clone https://github.com/101WaysToBug/discovery.git ~/.claude/skills/discovery

# 2. Restart Claude Code, then use the slash command
/discovery "compliance testing on call transcripts and agent performance evaluation"
```

That's it — Claude will map the end-to-end experience, generate story-based interview questions, and surface the assumptions you need to test.

## Installation

### Option 1: Global skill (available in all projects)

```bash
git clone https://github.com/101WaysToBug/discovery.git ~/.claude/skills/discovery
```

### Option 2: Project-level skill (available only in one project)

```bash
cd your-project
git clone https://github.com/101WaysToBug/discovery.git .claude/skills/discovery
```

Restart Claude Code after installing. The `/discovery` slash command will be available immediately.

## Usage

### With inline content

Provide your user story or feature description directly:

```bash
/discovery "recording and summarization of WhatsApp calls"
```

### Interactive mode

Run without arguments and Claude will prompt you to describe the feature:

```bash
/discovery
```

## What You Get

Every discovery output includes:

| Section | Purpose |
| --- | --- |
| **Context** | Restatement of the feature and the desired outcome it serves |
| **Experience Map** | Visual outline of the end-to-end workflow phases |
| **Discovery Questions (10-12)** | Story-based interview questions covering the full workflow |
| **Assumption Radar** | Key assumptions grouped by desirability, usability, feasibility, viability, and ethical |
| **Interview Tips** | Domain-specific tactical advice for running the interviews |

Each question includes:
- **Phase tag** — which part of the workflow it targets
- **Rationale** — what opportunity or assumption it uncovers
- **Follow-up prompts** — 1-2 excavation prompts to dig deeper

### Example Output (snippet)

```markdown
### Q1: Tell me about the last WhatsApp call where you wished you had a record of what was discussed.
**Phase:** Trigger / Motivation
**Rationale:** Surfaces the types of calls users find worth recording and the emotional
trigger that creates demand. Tests the desirability assumption that users actually want
recordings vs. just better memory.
**Follow-ups:**
- What specifically did you need to remember from that call?
- How long after the call did you realize you needed that information?
```

## Core Principles

The skill is built on these principles from Teresa Torres' Continuous Discovery Habits:

1. **Story-based, not opinion-based** — Questions ask about specific past experiences, never hypotheticals like "Would you use X?"
2. **Opportunities, not solutions** — Questions explore the problem space before converging on solutions
3. **End-to-end workflow coverage** — Questions span from trigger/motivation through execution to outcome and follow-up
4. **Excavate the story** — Follow-ups use temporal, scene-setting, and challenge-based prompts
5. **Surface assumptions** — Questions are designed to test desirability, usability, feasibility, viability, and ethical assumptions
6. **Compare and contrast** — Uncover how users currently solve the problem and what alternatives they've tried

## Examples

See the [examples/](examples/) directory for complete worked examples:

- [WhatsApp Call Recording & Summarization](examples/whatsapp-call-recording.md) — 12 discovery questions covering the full workflow from trigger to follow-up

## License

MIT
