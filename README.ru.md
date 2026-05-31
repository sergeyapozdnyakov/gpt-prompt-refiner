# GPT Prompt Refiner для Codex

`GPT Prompt Refiner` - это Codex plugin, который устанавливает skill
`$gpt-prompt-refiner`.

Skill улучшает черновые запросы и превращает их в готовые промпты для GPT,
ChatGPT, Codex, RAG, агентных workflow, разработки, исследований, консалтинга,
продаж, текстов и анализа данных. Если цели, контекста или формата ответа не
хватает, skill сначала задает короткие уточняющие вопросы.

## Что внутри

```text
.
├── .agents/plugins/marketplace.json
├── plugins/gpt-prompt-refiner/.codex-plugin/plugin.json
├── plugins/gpt-prompt-refiner/skills/gpt-prompt-refiner/SKILL.md
├── plugins/gpt-prompt-refiner/skills/gpt-prompt-refiner/agents/openai.yaml
└── plugins/gpt-prompt-refiner/skills/gpt-prompt-refiner/references/domain-profiles.md
```

## Установка из GitHub

После публикации репозитория в GitHub пользователь добавляет его как marketplace:

```bash
codex plugin marketplace add sergeyapozdnyakov/gpt-prompt-refiner
```

Или с привязкой к ветке:

```bash
codex plugin marketplace add sergeyapozdnyakov/gpt-prompt-refiner --ref main
```

Дальше в Codex:

```text
/plugins
```

Найти **GPT Prompt Refiner**, открыть карточку plugin и нажать install.
После установки лучше открыть новый thread, чтобы Codex подхватил skill.

## Локальная установка из clone

```bash
git clone https://github.com/sergeyapozdnyakov/gpt-prompt-refiner.git
cd gpt-prompt-refiner
codex plugin marketplace add .
```

Потом открыть:

```text
/plugins
```

И установить **GPT Prompt Refiner** из локального marketplace.

## Быстрая установка только skill

Если plugin marketplace не нужен, можно скопировать skill напрямую:

```bash
mkdir -p ~/.agents/skills
cp -R plugins/gpt-prompt-refiner/skills/gpt-prompt-refiner ~/.agents/skills/
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills"
Copy-Item -Recurse ".\plugins\gpt-prompt-refiner\skills\gpt-prompt-refiner" "$HOME\.agents\skills\"
```

## Использование

Явный вызов:

```text
Используй $gpt-prompt-refiner и улучши этот промпт. Если цели или контекста
не хватает, сначала задай уточняющие вопросы:

Мне нужен промпт для анализа рынка AI-консалтинга.
```

Английский пример:

```text
Use $gpt-prompt-refiner to improve this prompt before execution:

I want GPT to help me design an AI consulting offer for SMB clients.
```

Можно также попросить Codex обычным языком:

```text
Улучши этот промпт для Codex coding agent.
```

Если skill установлен и описание подходит под задачу, Codex может выбрать его
самостоятельно.

## Публикация репозитория

Перед публикацией создайте GitHub repository:

```text
https://github.com/sergeyapozdnyakov/gpt-prompt-refiner
```

Пример публикации:

```bash
git add .
git commit -m "Initial GPT Prompt Refiner plugin"
git branch -M main
git remote add origin https://github.com/sergeyapozdnyakov/gpt-prompt-refiner.git
git push -u origin main
```

## Лицензия

MIT
