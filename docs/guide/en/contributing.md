---
layout: guide
lang: en
ref: contribute
order: 10
section: contributors
nav: "Contributing"
title: "Contribute to Green Skill, from bug report to new rule"
description: "How to report a false positive, propose an eco-design rule or fix the Green Skill guide, and what to check before you open the pull request."
---

You can contribute to Green Skill by reporting a detection error, proposing a rule, testing an assistant or fixing this guide. All the rules come from a single source, so an improvement made once reaches the users of all 11 assistants.

## Ways to help

**A rule fired when it shouldn't have**, or missed an obvious case? [Open an issue](https://github.com/Institut-du-Numerique-Responsable/green-skill/issues/new/choose) with the smallest piece of code that reproduces it. Name the tool and the model you used, since they often change the diagnosis.

**A rule is missing?** Start with an issue here too, and include a concrete code example. We can then discuss the need before you put time into it. [Write a rule](write-a-rule.md) covers what comes next.

**You tested an assistant?** We'd like to hear about it even if you have no change to propose. Give its version, the model and your [score out of 18](check-the-installation.md#make-sense-of-the-score).

**A page of this guide is wrong?** Fix it in `docs/guide/` and open a pull request straight away.

## Set up your machine

You need Git, Bash and Python 3. Fork the repository on GitHub, then:

```bash
git clone https://github.com/YOUR-ACCOUNT/green-skill.git
cd green-skill
bash scripts/installer-hooks.sh
git switch -c regle/my-topic
```

The hooks audit your commits and refuse a direct push to `main`. They tell you what CI would, without the wait.

## Run the checks

```bash
bash scripts/verifier-depot.sh
```

This runs the same checks locally that CI will run on your pull request. You're good to go when it ends with `Tous les contrôles passent.` (all checks pass).

## Open the pull request

Stick to one topic per pull request so it can be reviewed quickly. For each instruction you add, cite the criterion it comes from. If you change a rule or an agent, give the score before and after: wording that looks better can make detection worse without anyone noticing.

We merge once CI has passed and a maintainer has reviewed the change.

## Edit or translate this guide

The pages are in `docs/guide/fr/` and `docs/guide/en/`. A page and its translation share the same `ref` in their header. If you add one, write it in both languages and update `docs/sitemap.xml`.

The site publishes changes after the merge. A maintainer then copies them to the GitHub wiki:

```bash
python3 scripts/publish-wiki.py          # checks the pages and lists the files
python3 scripts/publish-wiki.py --push   # replaces the wiki content
```

Please don't edit the wiki online, because the next copy would erase your work.

## Licence of your contribution

It is the same as the repository's, [CC BY-SA 4.0](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/LICENSE.md).
