---
layout: guide
lang: fr
ref: contribute
order: 10
section: contributors
nav: "Contribuer"
title: "Contribuer à Green Skill : règles, tests et pull requests"
description: "Signaler un faux positif, proposer une règle d'écoconception ou corriger le guide de Green Skill : préparation, contrôles et pull request."
---

Vous pouvez aider Green Skill en signalant un faux positif, en proposant une règle ou en corrigeant ce guide. Un changement de règle profite à tous les assistants pris en charge.

## Choisir une contribution

| Vous avez | Faites |
| --------- | ------ |
| Un constat faux | [Ouvrez une issue](https://github.com/Institut-du-Numerique-Responsable/green-skill/issues/new/choose) avec un exemple minimal |
| Une règle manquante | Ouvrez une issue, puis lisez [Écrire une règle](ecrire-une-regle.md) |
| Testé un assistant | Donnez sa version, le modèle et votre score sur 18 |
| Une erreur dans ce guide | Corrigez la page dans `docs/guide/` et ouvrez une PR |

## Préparer votre poste

Il vous faut Git, Bash et Python 3. Forkez le dépôt, puis :

```bash
git clone https://github.com/VOTRE-COMPTE/green-skill.git
cd green-skill
bash scripts/installer-hooks.sh
git switch -c regle/mon-sujet
```

Les hooks auditent vos commits et refusent un push direct sur `main`.

## Lancer les contrôles

```bash
bash scripts/verifier-depot.sh
```

La commande doit finir par `Tous les contrôles passent.` La CI la relance sur chaque PR.

## Ouvrir la pull request

1. Traitez un seul sujet.
2. Citez le critère source de chaque consigne.
3. Si vous changez une règle ou un agent, donnez le score avant et après.
4. Attendez la CI et l'approbation d'un mainteneur.

## Modifier ou traduire ce guide

Les pages vivent dans `docs/guide/fr/` et `docs/guide/en/`. Le site les publie après la fusion, et un mainteneur les recopie dans le wiki GitHub :

```bash
python3 scripts/publish-wiki.py          # contrôle les pages et liste les fichiers
python3 scripts/publish-wiki.py --push   # remplace le contenu du wiki
```

Les deux versions d'une page portent le même `ref` dans leur en-tête. Après l'ajout d'une page, complétez `docs/sitemap.xml`. N'éditez pas le wiki en ligne : la copie suivante écrase ces changements.

## Licence

Votre contribution suit la licence du dépôt, [CC BY-SA 4.0](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/LICENSE.md).
