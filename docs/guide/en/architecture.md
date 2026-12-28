---
layout: guide
lang: en
ref: architecture
order: 12
section: contributors
nav: "Repository architecture"
title: "Green Skill architecture: one source, 11 assistants"
description: "How Green Skill generates its rules for 11 AI assistants from a single source, and what CI checks on each pull request."
---

Green Skill starts from a single source, the `.continue/` folder. A Python script converts it to the formats of the other assistants, and CI refuses a generated version that differs from the source.

## The repository

| Folder | Content |
| ------ | ------- |
| `.continue/rules/` | The 15 source rules |
| `.continue/agents/` | The two review agents |
| `referentiels/` | The extracts from RGESN, GR491 and Opquast |
| `versions/` | The generated formats, with a README written by hand |
| `verification/` | The faulty samples and the expected results |
| `scripts/` | Generation, pre-filter, checks, wiki |
| `docs/` | The site, including this guide |

## From the source to the assistants

1. You change `.continue/rules/` or `.continue/agents/`.
2. `generer-versions.py` writes nine folders in `versions/`.
3. Codex reuses the OpenCode `AGENTS.md`. Continue reads the source.
4. The user copies the folder for their tool into their project.

The single-file versions hold a core and an index. The rules for each language stay in `.nr/regles/`, so that the model opens only the useful files.

## The scripts

| Script | Role |
| ------ | ---- |
| `generer-versions.py` | Writes `versions/`. With `--check`, compares without writing |
| `eco-audit.sh` | Searches for known patterns |
| `masquer-commentaires.py` | Removes SQL, HTML and Python comments before the search |
| `verifier-installation.sh` | Checks the files copied into a project |
| `scorer-detection.py` | Counts the gaps found in a report |
| `verifier-depot.sh` | Runs all the repository checks |
| `publish-wiki.py` | Checks this guide and copies it to the wiki |

## What CI checks

- The generated versions match the source.
- The RGESN, GR491 and Opquast identifiers cited exist.
- The relative links and the pages of this guide are valid.
- The pre-filter finds at least 10 of the 18 gaps in the corpus.
- The version number agrees between the files.

On a PR, a second job runs the pre-filter on the changed files and comments the result, without blocking.

CI opens no assistant. To know whether a rule changes an answer, test it in the tool concerned.

## The site and the wiki

GitHub Pages builds `docs/` with Jekyll. The home pages are in HTML; the pages of this guide are in Markdown and follow `docs/_layouts/guide.html`. The wiki receives a copy of the same files.
