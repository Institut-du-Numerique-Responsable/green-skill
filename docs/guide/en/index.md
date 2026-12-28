---
layout: guide
lang: en
ref: home
order: 1
section: users
nav: "Home"
title: "Green Skill: eco-design rules for AI coding assistants"
description: "Green Skill gives 11 AI coding assistants the same eco-design and accessibility rules. This guide shows how to install it, use it and contribute."
---

Green Skill is a set of eco-design and accessibility rules for AI assistants that write code. The Institut du Numérique Responsable (INR) in France writes the rules once, and a script then adapts them to the format of 11 assistants, including Claude Code, Cursor, GitHub Copilot and Mistral Vibe.

You copy a few files into your project, and your assistant picks up leaner habits from them: reading only the columns it needs, paginating a list, loading an image when it is about to be seen. You can also ask it to review your changes against the same rules.

## Finding your way around

[Getting started](getting-started.md) takes you from copying the files to a first try. If you already know which tool you want to equip, [Install by assistant](install-by-assistant.md) has the command. It is worth stopping at [Check the installation](check-the-installation.md) afterwards, because an assistant can ignore a file that sits in exactly the right place.

Rules alone don't catch everything. [How it works](how-it-works.md) describes the project's three layers of checks and what gets past each one. When a review flags something, [Read a finding](read-a-finding.md) helps you decide whether to fix it, and the [recipes](recipes.md) show how to run the checks from Git or CI.

The guide also covers the [frameworks and languages](frameworks-and-languages.md) behind the rules, and there is an [FAQ](faq.md) for the problems people run into most.

## Green Skill or a specialised tool?

Green Skill makes the most sense for teams that use several assistants, or one that has no dedicated INR version. If everyone works with the same tool, check first whether it has its own integration:

- [Green Claude](https://github.com/Institut-du-Numerique-Responsable/green-claude) for Claude Code
- [Green Codex](https://github.com/Institut-du-Numerique-Responsable/green-codex) for OpenAI Codex
- [Green Vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe) for Mistral Vibe

These projects add features specific to their tool. They are maintained separately and their rules may differ from Green Skill's, so pick one per project. With two, the assistant would read near-duplicate instructions.

## Taking part

A well-described false positive helps us as much as a new rule does. [Contributing](contributing.md) explains how to send either. Read [Write a rule](write-a-rule.md) before you change an instruction, and [Repository architecture](architecture.md) to see how the project is laid out and what CI does.
