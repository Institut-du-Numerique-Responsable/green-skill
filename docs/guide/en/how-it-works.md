---
layout: guide
lang: en
ref: how
order: 5
section: users
nav: "How it works"
title: "How Green Skill helps AI assistants write leaner code"
description: "Rules while the code is written, an agent at review time, a script before the commit: how Green Skill's three checks work together, and where they fall short."
---

Green Skill steps in at three points. While the assistant writes, rules guide its choices. When you ask for a review, an agent reads through your changes. Before a commit or in CI, a script looks for known problems in the code without calling an AI model at all.

Say you ask for a report on one customer's operations, and the assistant suggests:

```sql
SELECT * FROM operations;
```

This works, but it reads every column of every operation. With the rules loaded, the assistant picks its columns, keeps only the customer in question and caps the number of rows:

```sql
SELECT id, client_id, date_operation, montant
FROM operations
WHERE client_id = :id
ORDER BY date_operation DESC
LIMIT 50;
```

## Three checks that cover for each other

The **rules** act earliest, when changing course costs nothing. They depend on the model paying attention, though, and it can miss one.

The **agents**, `eco-check` and `accessibilite-check`, review a finished change. They understand context and can notice what is missing, such as pagination. They also sometimes name the wrong criterion or suggest a bad fix.

The **pre-filter**, `eco-audit.sh`, is a plain script. It gives the same answer every time, but it only recognises the patterns listed in its table.

We compared them on a set of 18 known gaps. The pre-filter finds 12 and matches every one to the right criterion. A local model finds 16 but gets only one criterion right. One sees more, the other cites better, so we recommend using both.

## Which rules the assistant loads

Green Skill has 15 rules, and loading them all for every request would waste context. How they are selected depends on your tool:

- **Continue, Cursor and GitHub Copilot** go by file type. Opening a `.sql` file loads the SQL rules, and the model has no say in it.
- **Claude Code, Gemini CLI, OpenCode, Mistral Vibe, Kimi CLI and Codex** read a common core. The model then opens the files it needs for the language in `.nr/regles/`.
- **Kilo Code** exposes the rules as skills, which the model opens based on their description.
- **ChatGPT** gets short instructions and looks up the rest in its knowledge files.

Outside the first group, then, the model decides whether to open a rule. The only way to be sure is to [test your installation](check-the-installation.md).

## What Green Skill doesn't measure

Green Skill calculates neither energy nor carbon, and code that follows every rule can still be expensive if it does work nobody needs. To demonstrate a gain, measure your application before and after the change: number of requests, bytes transferred, CPU time.
