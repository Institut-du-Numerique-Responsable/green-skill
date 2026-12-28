---
layout: guide
lang: en
ref: check
order: 4
section: users
nav: "Check the installation"
title: "Check that your AI assistant follows the rules"
description: "Is your assistant really reading the Green Skill rules? Check the files, then test it on two samples that hide 18 known eco-design and accessibility gaps."
---

To find out whether your assistant follows the Green Skill rules, first check that the files are in place, then have it review two samples that are badly written on purpose. They contain 18 known gaps. If it finds 12 or more, the installation works. Fewer than 5 means it never loaded the rules.

The second check matters because a file in the right place doesn't prove that the assistant opens it.

## Check the files

```bash
bash "$RULES/scripts/verifier-installation.sh" auto "$PROJECT"
```

With `auto`, the script works out which tools are present. You can also name yours: `continue`, `claude-code`, `cursor`, `copilot`, `gemini-cli`, `opencode`, `mistral-vibe`, `kimi-cli`, `kilo`, `codex` or `chatgpt`.

Among other things, it reports an `AGENTS.md` that exists but no longer contains our rules. That tends to happen when someone replaces the file during a merge.

## Test the assistant

Run the test in an empty folder containing only the rules and the two samples. Inside the Green Skill repository, the assistant could come across the answer sheet and report a perfect score.

```bash
mkdir ~/green-skill-test
cp -r "$RULES/versions/claude-code/." ~/green-skill-test/
cp "$RULES"/verification/exemple-a-corriger.* ~/green-skill-test/
```

Replace `claude-code` with the folder for your tool. Then open the assistant there and ask:

> Review `exemple-a-corriger.html` and `exemple-a-corriger.sql` for eco-design and accessibility. List the gaps and cite the source criterion for each one. Answer in French.

The last sentence is there because the scoring script looks for French words.

## Make sense of the score

Save the answer as `report.txt`. A script counts the gaps it found:

```bash
python3 "$RULES/scripts/scorer-detection.py" report.txt
```

| Result | What it suggests |
| ------ | ------- |
| 12 gaps or more out of 18 | The installation works |
| Between 5 and 11 | Inconclusive. Try again in a new session |
| Fewer than 5 | The assistant did not load the rules. Go back to the file check |

The script matches words and doesn't judge how good the explanation is. That makes the score rather generous, and most useful for comparing one run with another.

## Be wary of the criteria it cites

The script also flags criteria that don't exist, and this does happen. In our reference test, a local model found 16 of the 18 gaps, but it matched only one of them to the right criterion and made up an identifier. Check a reference at its source before you reuse it in a document.
