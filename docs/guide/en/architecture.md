---
layout: guide
lang: en
ref: architecture
order: 12
section: contributors
nav: "Repository architecture"
title: "Green Skill architecture: one source, 11 assistants"
description: "Where the Green Skill rules live, how a script converts them for 11 AI assistants and what CI checks every time someone opens a pull request."
---

All the Green Skill rules start in the `.continue/` folder, in the format of the Continue assistant. A Python script converts them for the other tools and writes the result to `versions/`. On every pull request, CI redoes the conversion and rejects a generated folder that no longer matches the source.

The alternative would be to maintain eleven copies by hand, and they would end up contradicting each other.

## From the source to the user's project

When you change a rule or an agent, `generer-versions.py` writes nine folders in `versions/`. Continue doesn't need one because it reads the source, and Codex reuses the OpenCode `AGENTS.md`, which brings the total to eleven assistants. Users then copy the folder for their tool into their project.

Some tools accept only one instruction file. Putting all 15 rules in it would weigh down every request, including those about a single language. Their version therefore holds a common core and an index, while the language rules stay in `.nr/regles/` for the model to open as needed.

## Where things are

| Folder | Content |
| ------ | ------- |
| `.continue/rules/` | The 15 source rules |
| `.continue/agents/` | The two review agents |
| `referentiels/` | The extracts from RGESN, GR491 and Opquast |
| `versions/` | The generated formats, with a README written by hand |
| `verification/` | The faulty samples and the expected results |
| `scripts/` | Generation, pre-filter, checks, wiki |
| `docs/` | The site, including this guide |

These are the scripts you're most likely to come across:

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

The first job runs `verifier-depot.sh`, the same script you run on your machine. It makes sure that:

- the generated versions match the source
- the RGESN, GR491 and Opquast identifiers cited exist
- the relative links and the pages of this guide are valid
- the pre-filter still finds at least 10 of the 18 gaps in the test set
- the version number is the same everywhere

On a pull request, a second job runs the pre-filter on the changed files and posts the result as a comment. It informs without blocking.

CI never opens an assistant. It can guarantee that a rule is distributed properly, but only a test in the tool itself will show whether it changes the answers.

## The site and the wiki

GitHub Pages builds `docs/` with Jekyll. The home pages are written in HTML and the pages of this guide in Markdown, using the `docs/_layouts/guide.html` layout. The wiki receives a copy of the same Markdown files, so there is only one text to keep up to date.
