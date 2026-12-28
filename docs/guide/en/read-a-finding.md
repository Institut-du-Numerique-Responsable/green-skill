---
layout: guide
lang: en
ref: finding
order: 6
section: users
nav: "Read a finding"
title: "Read a Green Skill finding and decide what to fix"
description: "What Élevé, Moyen, FAIL, REVIEW and PASS mean in a Green Skill review, how to confirm an eco-design finding and which ones to deal with first."
---

A Green Skill finding gives you a file, a line, a problem and the criterion behind it. The pre-filter assigns a level and the review agent a verdict. Neither knows your project as well as you do, so treat a finding as a place to look. Whether to fix it is up to you.

## What the pre-filter prints

```text
verification/exemple-a-corriger.sql:6 [Élevé] SELECT * : lister les colonnes réellement lues
    → GR491_Backend_3
```

This says that line 6 contains a `SELECT *` and that the query should list the columns it really reads. Messages are in French. `Élevé` means high: it makes the command fail, and so blocks a commit if you installed the hook. `Moyen`, or medium, is for information only. The second line is the source criterion, which you can look up in the [frameworks](frameworks-and-languages.md).

## What the agent answers

The agent reads the code around the problem before giving one of three verdicts:

| Verdict | What it means | What you can do |
| ------- | ------- | ----------- |
| `FAIL` | The agent read the code and confirms the defect | Check the evidence it gives, then fix it |
| `REVIEW` | It lacks a piece of information or a measurement | Find it, or talk it over with the team |
| `PASS` | It checked this point and found nothing | See what it actually checked |

## Where to start

Begin with the `FAIL` verdicts and the `Élevé` findings. Within those, favour the code that runs most: a query behind every page view matters more than a script that runs once a month.

Open the line and make sure the problem is real, because a sound rule can be wrong for your case. `loading="lazy"`, for instance, delays an image that is visible as soon as the page opens, and adding pagination can break an API contract that others depend on.

If the finding holds up, ask the assistant for a fix. Review it as you would a colleague's work and run your tests.

## When you decide not to fix something

Some trade-offs are legitimate. Record them in `.nr/decisions.md` with the rule, the file, the reason and a date to look at it again. The agent consults this file during reviews, and your colleagues will still understand the choice six months from now. The pre-filter doesn't read it and will keep printing the finding.

## When a review finds nothing

A silent pre-filter means that none of the patterns in its table appear in your files. It can't see something that is absent, like forgotten pagination or data kept forever. So don't take silence as evidence that the project complies with a framework.
