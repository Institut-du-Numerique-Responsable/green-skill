---
layout: guide
lang: en
ref: finding
order: 6
section: users
nav: "Read a finding"
title: "Read an eco-design finding and choose what to fix"
description: "High and medium levels from the pre-filter, FAIL, REVIEW and PASS verdicts from the agents: understand a Green Skill finding and decide."
---

A Green Skill finding names a file, a line, a problem and the source criterion. The pre-filter gives it a level, the agent a verdict. In both cases, read the code before you fix it.

## A pre-filter finding

```text
verification/exemple-a-corriger.sql:6 [Élevé] SELECT * : lister les colonnes réellement lues
    → GR491_Backend_3
```

| Element | Meaning |
| ------- | ------- |
| `exemple-a-corriger.sql:6` | File and line |
| `[Élevé]` | Level. `Élevé` (high) makes the command fail, `Moyen` (medium) informs |
| The text | The pattern found and how to fix it, in French |
| `GR491_Backend_3` | Source criterion, listed in the [frameworks](frameworks-and-languages.md) |

## An agent verdict

| Verdict | Meaning | Your action |
| ------- | ------- | ----------- |
| `FAIL` | The agent read the code and confirms the defect | Check the evidence, then fix it |
| `REVIEW` | Information or a measurement is missing | Find it, or decide with the team |
| `PASS` | The agent checked this point | Read the scope of the check |

## Choose what to fix

1. Start with the `FAIL` verdicts and the `Élevé` findings.
2. Open the line cited and confirm the problem.
3. Handle the code your users hit most first.
4. Ask the assistant for the fix, then review it as you would a colleague's.
5. Run your tests.

A good rule can be wrong for one case. `loading="lazy"` delays an image that is visible when the page opens. Pagination can break an API contract.

## Keep a decision

You accept a trade-off? Write it in `.nr/decisions.md`: rule, file, reason and review date. The agent consults this file during its reviews. The pre-filter does not read it and will still print the finding.

## When nothing comes out

The pre-filter found no pattern from its table. It cannot see an absence, such as missing pagination or data kept with no limit. This result does not prove compliance with a framework.
