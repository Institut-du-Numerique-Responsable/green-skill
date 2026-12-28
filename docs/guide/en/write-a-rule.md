---
layout: guide
lang: en
ref: rule
order: 11
section: contributors
nav: "Write a rule"
title: "Write an eco-design rule for AI coding assistants"
description: "How to word an eco-design instruction that an AI assistant will actually follow, tie it to a criterion and measure its effect before you propose it."
---

A Green Skill rule is a Markdown file in `.continue/rules/`. It gives the assistant instructions that someone can verify, each tied to a criterion from a framework. To add one, you edit that file, let a script produce the versions for the other assistants, and then measure what changed.

## Pick the right file

Most instructions belong in a rule that already exists:

| Your instruction is about | File |
| --------------------------- | ---- |
| One language | `.continue/rules/ecoconception-<language>.md` |
| Any web interface | `.continue/rules/ecoconception-frontend.md` |
| Any server code | `.continue/rules/ecoconception-backend.md` |
| All projects | `.continue/rules/numerique-responsable.md` |
| The review of a diff | `.continue/agents/eco-check.md` |

If you create a file, add its name to the `ORDRE` list in `scripts/generer-versions.py`. Otherwise the rule would never reach the other assistants, and the repository check will remind you.

## Write the instruction

Here is how the SQL rule begins:

```markdown
---
name: Écoconception SQL
description: Règles d'écoconception pour SQL et PL/SQL, sobriété des lectures, index, pagination, traitements ensemblistes, cycle de vie des données
globs: "**/*.{sql,pks,pkb,prc,fnc,trg}"
---

- Jamais de `SELECT *` : liste explicitement les colonnes nécessaires au besoin.
```

The header names the rule and says which files it applies to. The instruction itself (here, "never use `SELECT *`, list the columns you need") is written in French, in the imperative.

A model follows a precise request better than a general principle. "Paginate any query on an unbounded volume" tells it what to do and lets a reviewer see that it was done. "Optimise queries" does neither. Where you can, name the defect as it appears in the language, or set a threshold.

Cite the identifier of the criterion too, choosing one that exists in `referentiels/`. Finally, reread your text and ask whether each line really changes the assistant's answer. The ones that don't take up context on every request, for every user.

## Generate the other versions

```bash
python3 scripts/generer-versions.py
```

The script rewrites the folders in `versions/`. A rule corrected there by hand would be lost the next time someone runs it.

## Measure the effect

The `test-eco` branch holds faulty files in several languages. Add a case there that matches your instruction. To see whether your change helps or hurts overall, run the 18-gap test before and after in an isolated folder, as described in [Check the installation](check-the-installation.md#test-the-assistant).

## Add a pattern to the pre-filter

Some defects can be spotted from the text alone, `SELECT *` being the obvious one. Those are better left to the pre-filter, which finds them every time without calling a model. Add a line to the table in `scripts/eco-audit.sh`, with a pattern in POSIX ERE: no `\b` and no lookahead, since some versions of `grep` don't support them. Then add two cases to `verification/eco-audit-cases.json`, a faulty one that the pattern must catch and a correct one that it must leave alone.

## Check everything

```bash
bash scripts/verifier-depot.sh
```

Once it all passes, open your [pull request](contributing.md#open-the-pull-request). For the agent format and the pitfalls we have already run into, see the [skill development guide](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/docs/developper-un-skill.md) (in French).
