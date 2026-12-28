---
layout: guide
lang: en
ref: recipes
order: 7
section: users
nav: "Recipes"
title: "Code review, Git hook and CI with Green Skill"
description: "Green Skill commands to review a diff with an AI agent, audit files without a model, block a commit and check every pull request in your CI pipeline."
---

With Green Skill, you can have an AI agent review your changes, or run a script that looks for known problems without calling a model. The script also plugs into Git and your CI. This page collects the commands to copy, from a one-off review to a check that runs by itself.

## Have an agent review your changes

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

For an accessibility review, use `accessibilite-check` in place of `eco-check`.

Depending on the tool, the agent may edit files. If you start from a committed state, `git diff` will show you exactly what it touched.

## Audit files without a model

The pre-filter only needs Bash and Python 3. Pass it the files to look at. It reports in French.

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

The command returns 1 when it has an `Élevé` (high) finding and 2 on a technical error, which is what lets Git and CI react to it.

## Block a commit

The hook runs the script from inside your project, so copy both files there before installing it:

```bash
cd "$PROJECT"
mkdir -p scripts
cp "$RULES/scripts/eco-audit.sh" "$RULES/scripts/masquer-commentaires.py" scripts/
bash scripts/eco-audit.sh --installer-hook
```

If you already have a `pre-commit` hook, the script stops and leaves it alone. And if a finding wrongly blocks you on release day, `git commit --no-verify` skips the hook that one time.

## Check a pull request

CI uses the same two files, so commit them in `scripts/`. The step below only looks at files changed by the pull request, which avoids blaming someone for older problems. It compares two branches and needs the full Git history: on GitHub Actions, set `fetch-depth: 0`.

```bash
files=()
while IFS= read -r -d '' file; do
  files+=("$file")
done < <(git diff --name-only --diff-filter=ACM -z origin/main...HEAD)
if [ "${#files[@]}" -gt 0 ]; then
  bash scripts/eco-audit.sh --avertir -- "${files[@]}"
fi
```

`--avertir` prints the findings without blocking anyone. Keep it until the team has formed an opinion of how relevant they are, then remove it if you want the check to be a condition for merging.

## Equip several projects

Start with a pilot project and [make sure the assistant reads the rules there](check-the-installation.md). Then propose the copy to the other repositories through pull requests, so each team can review it and ask questions before adopting it.

Write down which version you copied. The rules change over time, and you'll need to copy them again at each new [release](https://github.com/Institut-du-Numerique-Responsable/green-skill/releases). The [deployment guide](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/docs/guide-deploiement.md) (in French) compares the ways to distribute the rules and the models you can use.
