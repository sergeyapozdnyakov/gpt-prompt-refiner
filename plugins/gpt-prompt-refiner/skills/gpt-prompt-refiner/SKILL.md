---
name: gpt-prompt-refiner
description: Use when the user asks to improve, rewrite, optimize, professionalize, clarify, or create a prompt for GPT, ChatGPT, Codex, agents, RAG, coding, analysis, consulting, writing, sales, research, or any AI workflow, especially when the request needs clarifying questions before producing a final prompt.
---

# GPT Prompt Refiner

## Overview

Transform a rough request into a precise, usable prompt for GPT-style models. If the goal, audience, context, constraints, or desired output is unclear, ask concise clarifying questions before writing the final prompt.

## Source Principles

Follow OpenAI prompting guidance:

- Be clear, specific, and provide enough context.
- Put instructions before context and separate sections with Markdown or XML-style delimiters.
- Specify desired outcome, format, length, tone, and constraints.
- Preserve complex existing prompt structure; improve clarity and missing elements rather than rewriting blindly.
- Use examples only when they materially improve reliability.
- Put conclusions/results after analysis when the task needs reasoning.
- Distinguish GPT-style prompts, which benefit from explicit instructions, from reasoning-model prompts, which can be higher-level.

## Decision Flow

1. Classify the request:
   - New prompt from an idea.
   - Improvement of an existing prompt.
   - Prompt for a reusable assistant/system/developer instruction.
   - Prompt for an agentic workflow, coding task, RAG, data analysis, research, writing, sales, or consulting.

2. Check if enough information exists:
   - Objective: what should the model accomplish?
   - User/audience: who is the output for?
   - Context/data: what facts, files, or inputs will be provided?
   - Output: format, language, length, structure, tone.
   - Constraints: must/avoid, tools, citations, privacy, success criteria.
   - Model/workflow: ChatGPT conversation, API prompt, Codex task, agent, RAG pipeline, image/audio, structured output.

3. Ask clarifying questions when required:
   - Ask 1-5 questions, no more.
   - Prioritize questions that materially change the final prompt.
   - If the user wants speed, make reasonable assumptions and list them.
   - Do not ask questions whose answers are already inferable from the request.

4. Produce the final prompt:
   - Write in the target language unless the user requests otherwise.
   - Use clear Markdown sections.
   - Include placeholders in `{braces}` for user-supplied variables.
   - Add a short "How to use" note only when helpful.
   - Do not execute the prompt's task unless the user explicitly asks.

## Final Output Format

When no clarification is needed, return:

```md
## Final Prompt

[ready-to-use prompt]

## Improvements Made
- ...
```

When clarification is needed, return:

```md
I need answers to 1-3 questions to make the prompt precise:

1. ...
2. ...
3. ...
```

After the user answers, return the final prompt.

## Prompt Skeleton

Use this structure unless the domain profile suggests otherwise:

```md
# Role
You are ...

# Goal
...

# Context
...

# Input Data
...

# Task
1. ...
2. ...
3. ...

# Constraints
- ...

# Output Format
...

# Quality Criteria
- ...

# If Information Is Missing
Ask up to 3 clarifying questions first. If reasonable assumptions are possible, list them explicitly and continue.
```

## Domain Profiles

Read `references/domain-profiles.md` when the topic is specific enough to benefit from a tailored structure. Use only the relevant profile and do not load unrelated detail into the final prompt.

## Quality Checklist

Before finalizing, verify that the prompt includes:

- Explicit goal.
- Necessary context.
- Target audience or user.
- Output format.
- Scope and non-goals when relevant.
- Constraints and success criteria.
- Clarification behavior.
- Examples or rubrics only when useful.
- No vague filler such as "be helpful" unless tied to a concrete behavior.

## Common Mistakes

- Asking too many questions before helping.
- Creating a beautiful prompt that does not specify the output format.
- Omitting the user's real business objective.
- Mixing instructions and source context without delimiters.
- Adding chain-of-thought requests; ask for concise reasoning summaries or decision rationale instead.
- Rewriting a complex prompt so aggressively that existing important behavior is lost.
- Producing a prompt in English when the user's working language should be Russian.

## Citations

When asked why a prompt is structured this way, cite the official OpenAI guidance used: prompt engineering, prompt generation/meta-prompts, and ChatGPT prompt engineering best practices.
