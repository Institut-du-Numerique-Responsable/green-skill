---
layout: guide
lang: en
ref: install
order: 3
section: users
nav: "Install by assistant"
title: "Install Green Skill in Cursor, Copilot, Claude Code…"
description: "The command that installs the Green Skill rules in Continue, Claude Code, Cursor, Copilot, Gemini CLI, Vibe, Codex or ChatGPT, and what to watch out for."
---

Every AI assistant looks for its instructions in a file or folder of its own, so Green Skill ships a version for each one. You copy it to the root of your project. In most cases that takes a single command, as long as you don't overwrite a file your team already relies on.

The commands below assume you have set `$RULES` and `$PROJECT` as shown in [Getting started](getting-started.md#get-the-rules).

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

Codex reads the same `AGENTS.md` as OpenCode, which is why its command looks a little different.

Before copying, check whether your project already has a `CLAUDE.md`, `GEMINI.md` or `AGENTS.md`. A file with the same name would be replaced without warning.

## Add the rules to an existing file

If you already have one of these files, append the rules to it. Here is how that works with `AGENTS.md` and OpenCode:

```bash
cat "$RULES/versions/opencode/AGENTS.md" >> "$PROJECT/AGENTS.md"
cp -r "$RULES/versions/opencode/.nr" "$RULES/versions/opencode/.opencode" "$PROJECT/"
```

`CLAUDE.md` and `GEMINI.md` work the same way. Don't leave out the `.nr/` folder: the main file only contains the common rules and points there for the ones specific to each language.

## Settings for some tools

**Mistral Vibe** needs to know which model to use for reviews. In `.vibe/agents/eco-check.toml` and `accessibilite-check.toml`, set `active_model` to a model you have access to.

**Kimi CLI** pairs a `.yaml` file with a `.md` file for each agent. Keep them together in `.kimi/agents/`.

**Kilo Code** finds the skills by itself when it starts, so there is nothing to add to `kilo.jsonc`.

**Continue on the command line** requires a model declared in `~/.continue/config.yaml`. The [developer guide](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/docs/guide-developpeur.md) (in French) has an example with Ollama, which runs the model on your own machine.

## ChatGPT is a special case

ChatGPT doesn't read your repository. You have to hand it the rules through a custom GPT or a Project:

1. Paste the contents of `versions/chatgpt/instructions-gpt.md` into the instructions.
2. Upload the 5 files from `versions/chatgpt/connaissances/`.
3. For each request, paste the code you want written or reviewed into the conversation.

## Updating or removing the rules

To move to a newer version, run `git pull` in `$RULES` and copy the files again. The copy also replaces files you have adjusted, such as Vibe's `.toml` files, so make a note of your `active_model` first.

To remove Green Skill, delete the copied files. Nothing was written outside your project. If you had installed the [commit hook](recipes.md#block-a-commit), delete `.git/hooks/pre-commit` as well.
