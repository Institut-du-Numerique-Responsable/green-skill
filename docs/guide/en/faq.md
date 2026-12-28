---
layout: guide
lang: en
ref: faq
order: 9
section: users
nav: "FAQ"
title: "Green Skill FAQ: ignored rules, privacy, tokens, licence"
description: "Ignored rules, privacy, tokens, RGESN compliance, business use and the choice between Green Skill and Green Claude: the answers."
---

This page answers common questions about Green Skill: ignored rules, privacy, tokens, licence and the choice between the INR tools.

## Why does my assistant ignore the rules?

The files must sit at the root of the project you open. Run the [installation check](check-the-installation.md#1-check-the-files), then open a new session. If the rules worked yesterday, a merge may have replaced your `AGENTS.md` or your `CLAUDE.md`.

## Does my code go anywhere?

Green Skill contains only text files and local scripts, with no network call. Your assistant does send your code to its model provider. With Continue and Ollama, the model runs on your machine.

## Do the rules use tokens?

Yes. The assistant reads each rule it loads. Continue, Cursor and GitHub Copilot load only the rules for the type of file you open. The pre-filter uses none.

## Should I choose Green Skill or Green Claude?

Take Green Claude if the whole team uses Claude Code: it adds an audit and hooks. Take Green Skill to share the same rules between several assistants. The [home page](index.md#green-skill-or-a-specialised-tool) compares the projects.

## Is my project RGESN compliant if the review finds nothing?

You cannot conclude that. The review reads code, and many criteria cover organisation, content or hosting.

## Why is the proposed fix wrong?

A model can invent things. During the tests, one of them called `.filter()` on a Java `List`, which has no such method. Review each fix and run your tests.

## Why does the Continue review print nothing?

Run `cn review` in a real terminal and check that Git sees changes with `git status`. Look at `git diff` too: the agent may already have changed your files.

## Do the rules exist in English?

No. The rules and the agents are in French. This guide and the [README](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/README.en.md) exist in English.

## Can I use it at work?

Yes. The CC BY-SA 4.0 licence allows commercial use. If you redistribute the rules, credit the source and keep the same licence. Read the [licence](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/LICENSE.md).

## Where can I ask another question?

[Open an issue](https://github.com/Institut-du-Numerique-Responsable/green-skill/issues/new/choose), with the name and version of your assistant.
