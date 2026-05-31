# GPT Prompt Refiner for Codex

Russian documentation: [README.ru.md](README.ru.md)

GPT Prompt Refiner is a Codex plugin that packages one reusable skill:
`$gpt-prompt-refiner`.

Use it to turn rough requests into precise prompts for GPT, ChatGPT, Codex,
agentic workflows, RAG, coding, research, consulting, sales, writing, and data
analysis. The skill asks clarifying questions when the goal, context, audience,
constraints, or output format is unclear.

## What It Does

- Improves rough prompts into ready-to-use prompts.
- Selects a domain-specific prompt structure.
- Asks 1-5 clarifying questions when needed.
- Preserves the user's language unless instructed otherwise.
- Produces prompts with clear role, goal, context, task, constraints, output
  format, and quality criteria.
- Avoids asking for hidden chain-of-thought; requests concise rationale instead.

## Repository Structure

```text
.
├── .agents/
│   └── plugins/
│       └── marketplace.json
├── plugins/
│   └── gpt-prompt-refiner/
│       ├── .codex-plugin/
│       │   └── plugin.json
│       └── skills/
│           └── gpt-prompt-refiner/
│               ├── SKILL.md
│               ├── agents/
│               │   └── openai.yaml
│               └── references/
│                   └── domain-profiles.md
├── LICENSE
└── README.md
```

## Install From GitHub

After this repository is published to GitHub, users can add it as a Codex
plugin marketplace:

```bash
codex plugin marketplace add sergeyapozdnyakov/gpt-prompt-refiner
```

Or pin a specific branch:

```bash
codex plugin marketplace add sergeyapozdnyakov/gpt-prompt-refiner --ref main
```

Then open Codex and install the plugin:

```text
/plugins
```

Find **GPT Prompt Refiner** in the marketplace, open it, and choose install.
Start a new Codex thread after installation so the skill is loaded.

## Install From a Local Clone

Clone the repository:

```bash
git clone https://github.com/sergeyapozdnyakov/gpt-prompt-refiner.git
cd gpt-prompt-refiner
```

Add the local marketplace root:

```bash
codex plugin marketplace add .
```

Then install from the Codex plugin browser:

```text
/plugins
```

If the plugin does not appear immediately, restart Codex.

## Direct Skill Install

For quick local experimentation without the plugin marketplace, copy the skill
folder directly into your user skills directory:

```bash
mkdir -p ~/.agents/skills
cp -R plugins/gpt-prompt-refiner/skills/gpt-prompt-refiner ~/.agents/skills/
```

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills"
Copy-Item -Recurse ".\plugins\gpt-prompt-refiner\skills\gpt-prompt-refiner" "$HOME\.agents\skills\"
```

Restart Codex if the skill does not appear.

## Usage

Explicit invocation:

```text
Use $gpt-prompt-refiner to improve this prompt before execution:

I want to ask GPT to help me plan an AI consulting offer for SMB clients.
```

Russian example:

```text
Используй $gpt-prompt-refiner и улучши этот промпт. Если цели или контекста
не хватает, сначала задай уточняющие вопросы:

Мне нужен промпт для анализа рынка AI-консалтинга.
```

Implicit invocation also works when the user's request matches the skill
description, for example:

```text
Improve this prompt for a Codex coding agent.
```

## Example Output

If the request is unclear, the skill asks focused questions first:

```text
I need answers to 1-3 questions to make the prompt precise:

1. Who is the target audience?
2. What format should the final answer use?
3. Should the prompt optimize for speed, depth, or accuracy?
```

If enough context is available, it returns a ready-to-use prompt:

```md
# Role
You are ...

# Goal
...

# Context
...

# Task
1. ...
2. ...

# Output Format
...

# Quality Criteria
- ...
```

## Updating the Plugin

For local development, edit files under:

```text
plugins/gpt-prompt-refiner/
```

Then reinstall or refresh the plugin from the Codex plugin directory. Start a
new thread after reinstalling so Codex picks up the changed skill.

## License

MIT
