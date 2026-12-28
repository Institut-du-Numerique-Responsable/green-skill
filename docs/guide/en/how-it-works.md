---
layout: guide
lang: en
ref: how
order: 5
section: users
nav: "How it works"
title: "How Green Skill makes AI-generated code leaner"
description: "Rules while the code is written, agents at review time, a pre-filter at commit: what each Green Skill layer sees and what it misses."
---

Green Skill acts at three moments: rules guide the assistant while it writes, agents review your changes, and a script searches for known patterns before the commit.

## Three layers

| Layer | When | Calls a model | Limit |
| ----- | ---- | ------------- | ----- |
| Rules | While the code is written | Yes, your assistant | The assistant can forget one |
| `eco-check` and `accessibilite-check` agents | When you ask for a review | Yes | They can pick the wrong criterion or the wrong fix |
| `eco-audit.sh` pre-filter | At commit, in CI or on demand | No | It sees only the patterns in its table |

On the 18 gaps of the test corpus, the pre-filter finds 12 and a local model 16. The pre-filter links all of them to the right criterion; the model managed it only once. Use both.

## An example

You ask for the report of a customer's operations. With no instruction, an assistant may write:

```sql
SELECT * FROM operations;
```

With the rules, it picks the columns, filters and limits:

```sql
SELECT id, client_id, date_operation, montant
FROM operations
WHERE client_id = :id
ORDER BY date_operation DESC
LIMIT 50;
```

## Which rules the assistant loads

Green Skill holds 15 rules. Your tool determines which ones it reads:

| Assistant | Loading |
| --------- | ------- |
| Continue, Cursor, GitHub Copilot | By file type. A `.sql` file loads the SQL rules |
| Claude Code, Gemini CLI, OpenCode, Mistral Vibe, Kimi CLI, Codex | A common core, then the `.nr/regles/` files that the model opens for the language |
| Kilo Code | Skills that the model opens from their description |
| ChatGPT | Short instructions and knowledge files |

In the last three cases, the model decides. [Check the installation](check-the-installation.md) in your tool.

## What Green Skill does not measure

Green Skill calculates neither energy nor carbon. Code that follows the rules can still be costly. To prove a gain, measure before and after: number of requests, bytes transferred, CPU time.
