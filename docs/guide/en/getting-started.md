---
layout: guide
lang: en
ref: start
order: 2
section: users
nav: "Getting started"
title: "Install Green Skill and try it on a first query"
description: "Get the Green Skill eco-design rules, copy them into your project, then see whether your AI coding assistant writes a leaner SQL query as a result."
---

To install Green Skill, you clone the repository and copy the files made for your AI assistant to the root of your project. There is no account to create and no service to configure. This page uses Claude Code as its example and ends with a quick try that shows what the rules change.

## Get the rules

```bash
git clone https://github.com/Institut-du-Numerique-Responsable/green-skill.git
cd green-skill
export RULES=$PWD
export PROJECT=~/dev/my-application
```

Replace `~/dev/my-application` with your own project folder. The commands in the rest of the guide rely on these two variables, so set them again if you open a new terminal.

## Copy the files into your project

Claude Code needs the `CLAUDE.md` file and two folders: `.nr` holds the detailed rules and `.claude` the review agents.

```bash
cp "$RULES/versions/claude-code/CLAUDE.md" "$PROJECT/"
cp -r "$RULES/versions/claude-code/.nr" "$PROJECT/"
cp -r "$RULES/versions/claude-code/.claude" "$PROJECT/"
```

Be careful if your project already has a `CLAUDE.md`: the first command would overwrite it. In that case, [append the rules to your existing file](install-by-assistant.md#add-the-rules-to-an-existing-file).

Other tools expect different files. You'll find their commands in [Install by assistant](install-by-assistant.md).

## Check the copy

A script confirms that nothing is missing and that each file holds what it should. Its messages are in French.

```bash
bash "$RULES/scripts/verifier-installation.sh" auto "$PROJECT"
```

## See the difference

Open your assistant in the project and give it an ordinary request, without mentioning eco-design:

> Write an SQL query that lists the orders of the customers in one region.

If it has read the rules, the query names the columns it needs and paginates the result. If it comes back with a `SELECT *`, it probably didn't load them, and [Check the installation](check-the-installation.md) will help you find out why.

With the assistant set up, you can have it review your changes or run a check on every commit. The [recipes](recipes.md) have the commands, and [Read a finding](read-a-finding.md) explains their output.
