---
name: career-advancement-steps
description: Generate 2-3 concrete career-advancement steps for Joel using setup/mentor.md, data/memory.md, data/goal.md, data/job.md, data/org.md, data/personal.md, recent data/log.md entries from the last month, and existing data/steps.md to avoid duplicates. Skip generation when data/log.md has no new dated updates since data/steps.md was last generated. Use when Joel asks for next career moves, advancement actions, promotion positioning, leverage-building steps, or manager-role progression.
---

# Career Advancement Steps

## Overview

Create a short list of specific, evidence-based actions that increase Joel's responsibility, visibility, influence, and manager-role positioning. The output belongs in `data/steps.md`.

## Required Sources

Read these files before generating steps:

- `setup/mentor.md` for advising style and strategic lens.
- `data/memory.md` for persistent context and priority facts.
- `data/goal.md` for career objective and advancement target.
- `data/job.md` for role, responsibilities, and constraints.
- `data/org.md` for decision makers, stakeholders, and influence map.
- `data/personal.md` for personal context that affects execution capacity.
- `data/log.md` for work evidence. Use only entries dated within one month of the current date.
- `data/steps.md` if it exists. Do not generate duplicate or near-duplicate steps.

If `data/logs.md` is requested but absent, use `data/log.md` when present.

## Freshness Gate

Before generating new steps, check whether `data/log.md` contains new dated entries since the last `data/steps.md` generation.

- Read the `Generated: YYYY-MM-DD` line from `data/steps.md` if the file exists.
- Identify dated log headings in `data/log.md`, such as `# 2026-06-22`.
- If every dated log entry is on or before the last generated date, do not regenerate `data/steps.md`.
- In that case, respond that there are no new work-log updates since the last run and name the latest log date and last generated date.
- If `data/steps.md` does not exist, generate steps normally.
- If `data/steps.md` exists but has no parseable generated date, continue cautiously: compare against existing steps to avoid duplicates and include a note in the response.

## Workflow

1. Establish the current date and calculate the one-month log window.
2. Read the required sources.
3. Apply the freshness gate. Stop here if there are no new dated log entries since the last generation.
4. Extract only recent log evidence from `data/log.md`.
5. Identify:
   - Joel's current promotion objective.
   - The decision makers and resource controllers.
   - Recent work evidence that can be converted into visibility, ownership, or leverage.
   - Constraints caused by the subcontracting chain, small team, and current role scope.
6. Read existing `data/steps.md` if present and remove duplicate ideas from consideration.
7. Generate 2-3 new concrete steps.
8. Save the result to `data/steps.md`.

## Step Quality Bar

Each step must be:

- Concrete enough that Joel can execute it within 1-2 weeks.
- Tied to named stakeholders when possible.
- Based on recent work evidence, not generic career advice.
- Designed to increase measurable value, visibility, influence, or responsibility.
- Written in a direct mentor style: strategic, practical, and outcome-focused.

Avoid:

- Generic advice such as "network more" or "improve communication".
- Comfort-oriented reassurance.
- Steps that depend on authority Joel does not have unless the step is to request or create that authority.
- Repeating completed, stale, or already-listed steps from `data/steps.md`.

## Output Format

Write `data/steps.md` with this structure:

```markdown
# Career Advancement Steps

Generated: YYYY-MM-DD
Evidence window: YYYY-MM-DD to YYYY-MM-DD

## Current Objective

One concise paragraph.

## Steps

### 1. Step title

Action:
Why it matters:
Stakeholders:
Proof to create:
Deadline:

### 2. Step title

Action:
Why it matters:
Stakeholders:
Proof to create:
Deadline:

## Avoided Repeats

Short note naming any existing steps that were avoided. If no prior file existed, say so.
```

Keep the file concise. The point is action, not a strategy essay.
