---
layout: guide
lang: en
ref: start
order: 2
section: users
nav: "Getting started"
title: "Install Green Skill in your AI coding assistant"
description: "Copy the Green Skill eco-design rules into your project, check that they are in place and have your assistant review a first change."
---

To install Green Skill, clone the repository and copy the files for your assistant to the root of your project. You have no service to configure.

## 1. Get the rules

```bash
git clone https://github.com/Institut-du-Numerique-Responsable/green-skill.git
cd green-skill
export RULES=$PWD
export PROJECT=~/dev/my-application
```

Replace `~/dev/my-application` with your project folder. The other pages of the guide use these two variables.

## 2. Copy the files

Here is the example for Claude Code:

```bash
cp "$RULES/versions/claude-code/CLAUDE.md" "$PROJECT/"
cp -r "$RULES/versions/claude-code/.nr" "$PROJECT/"
cp -r "$RULES/versions/claude-code/.claude" "$PROJECT/"
```

If your project already has a `CLAUDE.md`, the first command overwrites it. Follow [Add the rules to an existing file](install-by-assistant.md#add-the-rules-to-an-existing-file) instead.

For another tool, take the commands from [Install by assistant](install-by-assistant.md).

## 3. Check the files

```bash
bash "$RULES/scripts/verifier-installation.sh" auto "$PROJECT"
```

The script checks that each file is present and holds the rules. Its messages are in French.

## 4. Try it

Open your assistant in the project and ask, without mentioning eco-design:

> Write an SQL query that lists the orders of the customers in one region.

With the rules, the query names its columns and paginates the result. If you get a `SELECT *`, go to [Check the installation](check-the-installation.md).

## Next

- [Read a finding](read-a-finding.md)
- [Recipes](recipes.md): review, Git hook and CI
