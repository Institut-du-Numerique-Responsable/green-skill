---
layout: guide
lang: en
ref: rule
order: 11
section: contributors
nav: "Write a rule"
title: "Write an eco-design rule for an AI coding assistant"
description: "Choose the file, write an instruction you can check, cite the criterion, generate the versions and measure the effect on 18 known gaps."
---

A Green Skill rule is a Markdown file in `.continue/rules/`. It gives the assistant instructions you can check, linked to a source criterion. A script then converts it for the other tools.

## 1. Choose the file

| Your instruction applies to | File |
| --------------------------- | ---- |
| One language | `.continue/rules/ecoconception-<language>.md` |
| Any web interface | `.continue/rules/ecoconception-frontend.md` |
| Any server code | `.continue/rules/ecoconception-backend.md` |
| All projects | `.continue/rules/numerique-responsable.md` |
| The review of a diff | `.continue/agents/eco-check.md` |

For a new file, also add its name to the `ORDRE` list in `scripts/generer-versions.py`. The repository check refuses a forgotten rule.

## 2. Write the instruction

The start of the SQL rule shows the expected form:

```markdown
---
name: Écoconception SQL
description: Règles d'écoconception pour SQL et PL/SQL, sobriété des lectures, index, pagination, traitements ensemblistes, cycle de vie des données
globs: "**/*.{sql,pks,pkb,prc,fnc,trg}"
---

- Jamais de `SELECT *` : liste explicitement les colonnes nécessaires au besoin.
```

- Write in French, in the imperative.
- Describe a behaviour someone can check: "paginate any query on an unbounded volume" rather than "optimise queries".
- Name the defect of the language or give a threshold.
- Cite an identifier that exists in `referentiels/`.
- Cut what does not change the assistant's answer: each line uses context.

## 3. Generate the other versions

```bash
python3 scripts/generer-versions.py
```

The script rewrites the folders in `versions/`. Do not edit the rules there by hand.

## 4. Measure the effect

The `test-eco` branch holds faulty files for each language. Add a case for your instruction there. Then compare the score before and after, following [Check the installation](check-the-installation.md#2-test-the-assistant) in an isolated folder.

## 5. Add a pattern to the pre-filter

If `grep` can spot the defect, add a line to the table in `scripts/eco-audit.sh`. Write the pattern in POSIX ERE, with no `\b` and no lookahead. Add a faulty case and a correct case to `verification/eco-audit-cases.json`.

## 6. Check

```bash
bash scripts/verifier-depot.sh
```

Then open your [pull request](contributing.md#open-the-pull-request). The [skill development guide](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/docs/developper-un-skill.md) (in French) details the agent format and the known pitfalls.
