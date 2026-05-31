# Domain Profiles

Use the relevant profile to shape the final prompt. Combine profiles only when the user's task truly crosses domains.

## Coding / Codex

Add:
- Repository context and target files.
- Acceptance criteria.
- Commands to run.
- Constraints on scope and public APIs.
- Instruction to inspect existing patterns before editing.
- Verification requirement.

Skeleton:

```md
# Role
Act as a senior software engineer working in this repository.

# Goal
...

# Context
...

# Constraints
- Keep changes scoped.
- Follow existing patterns.
- Do not overwrite unrelated user changes.

# Task
1. Inspect ...
2. Implement ...
3. Verify ...

# Done When
- ...
```

## AI Consulting / Discovery

Add:
- Client type, industry, maturity, pain points.
- Business objective and measurable outcome.
- Stakeholders.
- Current process and data sources.
- Constraints: budget, compliance, timeline, change management.
- Deliverable type: interview guide, roadmap, audit, proposal, workshop agenda.

## Research / Market Analysis

Add:
- Research question.
- Scope: geography, timeframe, market segment.
- Required sources and recency.
- Evidence quality rules.
- Comparison dimensions.
- Output table and executive summary.
- Distinguish facts, estimates, and assumptions.

## Writing / Thought Leadership

Add:
- Audience.
- Point of view.
- Tone.
- Distribution channel.
- Desired length.
- Examples of style if available.
- CTA or reader action.

## Sales / Proposal

Add:
- Buyer persona.
- Pain.
- Offer.
- Proof points.
- Objections.
- Desired next step.
- Commercial constraints.
- Tone: consultative, not hype.

## Data Analysis

Add:
- Dataset schema or file description.
- Business question.
- Metrics and definitions.
- Cleaning rules.
- Required charts/tables.
- Caveats and confidence.
- Reproducibility requirement.

## RAG / Knowledge Work

Add:
- Knowledge sources.
- Retrieval rules.
- Citation requirements.
- What to do when sources conflict.
- What to do when sources are insufficient.
- Privacy/sensitivity constraints.
- Output must distinguish source-backed facts from inference.

## Agentic Workflow

Add:
- Goal state.
- Tools available.
- Permissions and approval boundaries.
- Planning requirements.
- Stop conditions.
- Verification loop.
- Human handoff triggers.

## System / Developer Prompt

Add:
- Identity and scope.
- Priority behavior.
- Tool-use policy.
- Refusal/escalation policy.
- Output contract.
- Memory/context handling.
- Safety and privacy constraints.
- Examples only if they reduce ambiguity.
