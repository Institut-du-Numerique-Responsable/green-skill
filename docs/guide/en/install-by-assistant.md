---
layout: guide
lang: en
ref: install
order: 3
section: users
nav: "Install by assistant"
title: "Eco-design rules for Cursor, Copilot, Claude Code, Gemini…"
description: "Commands to install Green Skill for Continue, Claude Code, Cursor, Copilot, Gemini CLI, OpenCode, Vibe, Codex, Kimi, Kilo and ChatGPT."
---

Each assistant reads the rules from a specific place. Copy the files for your tool to the root of your project, after you set `$RULES` and `$PROJECT` ([Getting started](getting-started.md#1-get-the-rules)).

## Copy commands

| Assistant | Command |
| --------- | ------- |
| [Continue](https://continue.dev) | `cp -r "$RULES/.continue" "$PROJECT/"` |
| [Claude Code](https://claude.com/claude-code) | `cp -r "$RULES/versions/claude-code/." "$PROJECT/"` |
| [Cursor](https://cursor.com) | `cp -r "$RULES/versions/cursor/." "$PROJECT/"` |
| [GitHub Copilot](https://github.com/features/copilot) | `cp -r "$RULES/versions/copilot/." "$PROJECT/"` |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | `cp -r "$RULES/versions/gemini-cli/." "$PROJECT/"` |
| [OpenCode](https://opencode.ai) | `cp -r "$RULES/versions/opencode/." "$PROJECT/"` |
| [Mistral Vibe](https://docs.mistral.ai/vibe) | `cp -r "$RULES/versions/mistral-vibe/." "$PROJECT/"` |
| [Kimi CLI](https://github.com/MoonshotAI/kimi-cli) | `cp -r "$RULES/versions/kimi-cli/." "$PROJECT/"` |
| [Kilo Code](https://kilo.ai) | `cp -r "$RULES/versions/kilo/." "$PROJECT/"` |
| [OpenAI Codex](https://developers.openai.com/codex) | `cp -r "$RULES/versions/opencode/AGENTS.md" "$RULES/versions/opencode/.nr" "$PROJECT/"` |

These commands replace files with the same name. Before you run them, check whether your project already has a `CLAUDE.md`, a `GEMINI.md` or an `AGENTS.md`.

## Add the rules to an existing file

Append the content to your file, then copy the folders:

```bash
cat "$RULES/versions/opencode/AGENTS.md" >> "$PROJECT/AGENTS.md"
cp -r "$RULES/versions/opencode/.nr" "$RULES/versions/opencode/.opencode" "$PROJECT/"
```

The same approach works for `CLAUDE.md` and `GEMINI.md`. Always copy the `.nr/` folder with the main file: it holds the rules for each language.

## Settings for some tools

- **Mistral Vibe**: in `.vibe/agents/eco-check.toml` and `accessibilite-check.toml`, replace `active_model` with a model you can use.
- **Kimi CLI**: keep the `.yaml` and `.md` files together in `.kimi/agents/`.
- **Kilo Code**: add nothing to `kilo.jsonc`. Kilo finds the skills when it starts.
- **Continue on the command line**: declare a model in `~/.continue/config.yaml`. The [developer guide](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/docs/guide-developpeur.md) (in French) shows an example with Ollama.

## ChatGPT

ChatGPT does not read your repository. Create a custom GPT or a Project:

1. Paste `versions/chatgpt/instructions-gpt.md` into the instructions.
2. Upload the 5 files from `versions/chatgpt/connaissances/`.
3. Then paste your code into the conversation.

## Update or remove

To update, run `git pull` in `$RULES`, then copy the files again. Reapply your own settings, such as `active_model`.

To remove Green Skill, delete the copied files. The installation writes nothing outside your project.
