---
layout: guide
lang: en
ref: faq
order: 9
section: users
nav: "FAQ"
title: "Green Skill FAQ: ignored rules, privacy, tokens, licence"
description: "Why the assistant ignores the rules, where your code goes, how many tokens it costs, RGESN compliance and licensing: common questions about Green Skill."
---

These are the questions that come up most often when people install Green Skill: why the assistant seems to ignore the rules, what happens to your code, whether it uses more tokens, whether a clean review means compliance, and what the licence allows at work.

## Why does my assistant ignore the rules?

Most often, the files aren't at the root of the project you opened. The [installation check](check-the-installation.md#check-the-files) will tell you. Remember to open a new session after copying them, too. If everything worked yesterday, look at the history of your `AGENTS.md` or `CLAUDE.md`, since a merge may have replaced it.

## Does my code go anywhere?

Green Skill sends nothing: it consists of text files and local scripts that make no network calls. Your assistant does send your code to its model provider, just as it did before. To avoid that, you can use Continue with Ollama, which runs the model on your machine.

## Do the rules use tokens?

Yes, because the assistant has to read every rule it loads. Continue, Cursor and GitHub Copilot keep the cost down by loading only the rules for the type of file you have open. The pre-filter uses none, as it never calls a model.

## Should I choose Green Skill or Green Claude?

Green Claude is the better choice if your whole team works with Claude Code, since it adds an audit and hooks. Green Skill becomes useful once you have several assistants and want them to follow the same rules. The [home page](index.md#green-skill-or-a-specialised-tool) also mentions the Codex and Vibe versions.

## Is my project RGESN compliant if the review finds nothing?

No, you can't draw that conclusion. The review only reads code, while many of the criteria are about how the service is organised, its content or its hosting.

## Why is the proposed fix wrong?

Because a model can invent plausible code that doesn't work. During our tests, one of them called `.filter()` on a Java `List`, which has no such method. Review the fixes and run your tests before accepting them.

## Why does the Continue review print nothing?

`cn review` only prints its full report in a real terminal, and only when there are changes to review. Check the second point with `git status`, then look at `git diff`: the agent may already have edited your files.

## Do the rules exist in English?

No, the rules and the agents are written in French. Only this guide and the [README](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/README.en.md) are available in English.

## Can I use Green Skill at work?

Yes, the CC BY-SA 4.0 licence allows commercial use. If you redistribute the rules, modified or not, credit the source and keep the same licence. The [full text](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/LICENSE.md) is in the repository.

## Where can I ask another question?

The easiest way is to [open an issue](https://github.com/Institut-du-Numerique-Responsable/green-skill/issues/new/choose) on GitHub. Mention the name and version of your assistant, because behaviour varies a lot between tools.
