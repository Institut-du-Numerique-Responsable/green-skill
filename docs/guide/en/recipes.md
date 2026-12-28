---
layout: guide
lang: en
ref: recipes
order: 7
section: users
nav: "Recipes"
title: "Green Skill commands: code review, Git hook and CI"
description: "Commands to copy to review a diff with an AI agent, audit files with no model, block a commit and check a pull request."
---

Use these commands to review your changes with an agent, search for known patterns with no model, and add that check to Git or CI.

## Review your changes

| Assistant | Command or request |
| --------- | ------------------ |
| Continue | `cn review --review-agents .continue/agents/eco-check.md` |
| Claude Code | "Run the eco-check agent on my changes" |
| Cursor, GitHub Copilot, Gemini CLI | `/eco-check` |
| OpenCode | Mention the `eco-check` agent |
| Mistral Vibe | `vibe --agent eco-check` |
| Kimi CLI | `kimi --agent-file .kimi/agents/eco-check.yaml` |
| Kilo Code | `@eco-check` |
| Codex, ChatGPT | "Review this diff for eco-design" |

For accessibility, replace `eco-check` with `accessibilite-check`. Start from a committed state: `git diff` will show what the agent changed.

## Audit with no model

The pre-filter needs Bash and Python 3. It prints its findings in French.

```bash
bash "$RULES/scripts/eco-audit.sh" src/api.sql src/page.html
```

| Option | Effect |
| ------ | ------ |
| `--index` | Reads the content staged for the commit |
| `--depot` | Reads all the files tracked by Git |
| `--tout` | Adds the patterns that produce more false positives |
| `--avertir` | Prints the findings without failing the command |
| `--motifs` | Prints the pattern table |

The command exits with code 1 when it finds an `Élevé` finding, and 2 on a technical error.

## Block a commit

The hook looks for the script in your project. Copy both files there, then install it:

```bash
cd "$PROJECT"
mkdir -p scripts
cp "$RULES/scripts/eco-audit.sh" "$RULES/scripts/masquer-commentaires.py" scripts/
bash scripts/eco-audit.sh --installer-hook
```

If a `pre-commit` hook already exists, the script stops and leaves it unchanged. To skip the hook once: `git commit --no-verify`.

## Check a pull request

After you copy the two files above, add this step to your CI. Fetch the full Git history, with `fetch-depth: 0` on GitHub Actions.

```bash
files=()
while IFS= read -r -d '' file; do
  files+=("$file")
done < <(git diff --name-only --diff-filter=ACM -z origin/main...HEAD)
if [ "${#files[@]}" -gt 0 ]; then
  bash scripts/eco-audit.sh --avertir -- "${files[@]}"
fi
```

Start with `--avertir`. Remove the option when the team trusts the findings.

## Equip several projects

1. Install Green Skill in a pilot project and [check it](check-the-installation.md).
2. Propose the copy through a pull request in each repository, so that each team reviews it.
3. Note the version you copied, then copy again at each new [release](https://github.com/Institut-du-Numerique-Responsable/green-skill/releases).

The [deployment guide](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/docs/guide-deploiement.md) (in French) compares the possible channels and models.
