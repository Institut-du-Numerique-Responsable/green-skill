---
layout: guide
lang: en
ref: check
order: 4
section: users
nav: "Check the installation"
title: "Check that your AI assistant reads the rules"
description: "Check the files, then test your assistant on 18 known eco-design and accessibility gaps. Reference point: 12 found out of 18."
---

A file in the right place does not prove that the assistant reads it. Check the files first, then have your assistant review two samples that contain 18 known gaps.

## 1. Check the files

```bash
bash "$RULES/scripts/verifier-installation.sh" auto "$PROJECT"
```

`auto` detects the tools present. You can also name yours: `continue`, `claude-code`, `cursor`, `copilot`, `gemini-cli`, `opencode`, `mistral-vibe`, `kimi-cli`, `kilo`, `codex` or `chatgpt`.

An `AGENTS.md` that exists without the rules is reported as an error. This happens when a merge replaced the file.

## 2. Test the assistant

Work in an empty folder, with the rules and the two samples. From the Green Skill repository, the assistant could read the answers.

```bash
mkdir ~/green-skill-test
cp -r "$RULES/versions/claude-code/." ~/green-skill-test/
cp "$RULES"/verification/exemple-a-corriger.* ~/green-skill-test/
```

Replace `claude-code` with the folder for your tool, then ask:

> Review `exemple-a-corriger.html` and `exemple-a-corriger.sql` for eco-design and accessibility. List the gaps and cite the source criterion for each one. Answer in French.

The scorer below looks for French words, hence the last sentence.

## 3. Count the gaps

Save the answer in `report.txt`, then run:

```bash
python3 "$RULES/scripts/scorer-detection.py" report.txt
```

| Result | Reading |
| ------ | ------- |
| 12 gaps or more out of 18 | The installation works |
| Between 5 and 11 | Uncertain result. Try again in a new session |
| Fewer than 5 | The assistant did not load the rules. Go back to step 1 |

The script compares words, so it counts generously. It also flags criteria that do not exist.

## A citation is not enough

In the reference test, a local model found 16 gaps out of 18. It linked only one of them to the right criterion, and it invented an identifier. Check a reference before you reuse it in a document.
