---
layout: guide
lang: en
ref: contribute
order: 10
section: contributors
nav: "Contributing"
title: "Contribute to Green Skill: rules, tests and pull requests"
description: "Report a false positive, propose an eco-design rule or fix the Green Skill guide: setup, checks and pull request."
---

You can help Green Skill by reporting a false positive, proposing a rule or fixing this guide. A rule change benefits all the supported assistants.

## Choose a contribution

| You have | Do this |
| -------- | ------- |
| A wrong finding | [Open an issue](https://github.com/Institut-du-Numerique-Responsable/green-skill/issues/new/choose) with a minimal example |
| A missing rule | Open an issue, then read [Write a rule](write-a-rule.md) |
| Tested an assistant | Give its version, the model and your score out of 18 |
| A mistake in this guide | Fix the page in `docs/guide/` and open a PR |

## Set up your machine

You need Git, Bash and Python 3. Fork the repository, then:

```bash
git clone https://github.com/YOUR-ACCOUNT/green-skill.git
cd green-skill
bash scripts/installer-hooks.sh
git switch -c regle/my-topic
```

The hooks audit your commits and refuse a direct push to `main`.

## Run the checks

```bash
bash scripts/verifier-depot.sh
```

The command must end with `Tous les contrôles passent.` (all checks pass). CI runs it again on each PR.

## Open the pull request

1. Handle one topic.
2. Cite the source criterion of each instruction.
3. If you change a rule or an agent, give the score before and after.
4. Wait for CI and the approval of a maintainer.

## Edit or translate this guide

The pages live in `docs/guide/fr/` and `docs/guide/en/`. The site publishes them after the merge, and a maintainer copies them to the GitHub wiki:

```bash
python3 scripts/publish-wiki.py          # checks the pages and lists the files
python3 scripts/publish-wiki.py --push   # replaces the wiki content
```

Both versions of a page carry the same `ref` in their header. After you add a page, complete `docs/sitemap.xml`. Do not edit the wiki online: the next copy overwrites those changes.

## Licence

Your contribution follows the repository licence, [CC BY-SA 4.0](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/LICENSE.md).
