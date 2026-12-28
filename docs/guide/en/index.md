---
layout: guide
lang: en
ref: home
order: 1
section: users
nav: "Home"
title: "Green Skill guide: eco-design rules for AI coding assistants"
description: "Green Skill guide: install eco-design and accessibility rules in 11 AI coding assistants, review code and contribute to the rules."
---

Green Skill is a set of eco-design and accessibility rules for AI coding assistants. The Institut du Numérique Responsable writes it once, then a script converts it for 11 assistants, including Claude Code, Cursor, GitHub Copilot and Mistral Vibe.

You copy files into your project. Your assistant reads the rules there while it codes, and it can review your changes.

## Use Green Skill

| You want to | Page |
| ----------- | ---- |
| Install the rules and try them | [Getting started](getting-started.md) |
| Find the commands for your tool | [Install by assistant](install-by-assistant.md) |
| Know whether your assistant reads the rules | [Check the installation](check-the-installation.md) |
| Understand who does what: rules, agents, pre-filter | [How it works](how-it-works.md) |
| Read a review and choose what to fix | [Read a finding](read-a-finding.md) |
| Copy commands: review, hook, CI | [Recipes](recipes.md) |
| See the frameworks and languages covered | [Frameworks and languages](frameworks-and-languages.md) |
| Solve a problem | [FAQ](faq.md) |

## Contribute to the project

| You want to | Page |
| ----------- | ---- |
| Report a false positive or propose a change | [Contributing](contributing.md) |
| Add or change a rule | [Write a rule](write-a-rule.md) |
| Understand how the repository is organised | [Repository architecture](architecture.md) |

## Green Skill or a specialised tool?

| Your situation | Project |
| -------------- | ------- |
| Your team uses several assistants, or a tool with no dedicated version | Green Skill |
| You work with Claude Code | [Green Claude](https://github.com/Institut-du-Numerique-Responsable/green-claude) |
| You work with OpenAI Codex | [Green Codex](https://github.com/Institut-du-Numerique-Responsable/green-codex) |
| You work with Mistral Vibe | [Green Vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe) |

The specialised tools add their own features. The INR maintains them separately, and their rules can differ. Avoid two rule sets in one project: the assistant would read duplicate instructions.
