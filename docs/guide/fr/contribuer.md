---
layout: guide
lang: fr
ref: contribute
order: 10
section: contributors
nav: "Contribuer"
title: "Contribuer à Green Skill, du faux positif à la règle"
description: "Comment signaler un faux positif, proposer une règle d'écoconception ou corriger le guide de Green Skill, et ce qu'il faut vérifier avant la pull request."
---

Vous pouvez contribuer à Green Skill en signalant une erreur de détection, en proposant une règle, en testant un assistant ou en corrigeant ce guide. Les règles partent d'une source unique : une amélioration apportée une fois profite aux utilisateurs des 11 assistants.

## Par où entrer

**Une règle s'est déclenchée à tort**, ou a raté un cas évident ? [Ouvrez une issue](https://github.com/Institut-du-Numerique-Responsable/green-skill/issues/new/choose) avec le plus petit morceau de code qui reproduit le problème. Indiquez l'outil et le modèle utilisés, ils changent souvent le diagnostic.

**Il manque une règle ?** Passez aussi par une issue, avec un exemple de code concret. Nous pourrons discuter du besoin avant que vous n'y consacriez du temps. [Écrire une règle](ecrire-une-regle.md) décrit la suite.

**Vous avez testé un assistant ?** Votre retour nous intéresse, même sans proposition de changement. Donnez sa version, le modèle et le [score obtenu sur 18](verifier-l-installation.md#interpréter-le-score).

**Une page de ce guide se trompe ?** Corrigez-la dans `docs/guide/` et ouvrez directement une pull request.

## Préparer votre poste

Vous aurez besoin de Git, Bash et Python 3. Forkez le dépôt sur GitHub, puis :

```bash
git clone https://github.com/VOTRE-COMPTE/green-skill.git
cd green-skill
bash scripts/installer-hooks.sh
git switch -c regle/mon-sujet
```

Les hooks auditent vos commits et refusent un push direct sur `main`. Ils vous donnent le même retour que la CI, sans attendre.

## Lancer les contrôles

```bash
bash scripts/verifier-depot.sh
```

Cette commande rejoue en local ce que la CI vérifiera sur votre pull request. Tout va bien quand elle se termine par `Tous les contrôles passent.`

## Ouvrir la pull request

Limitez-vous à un sujet par pull request, la relecture sera plus rapide. Pour chaque consigne ajoutée, citez le critère dont elle découle. Si vous modifiez une règle ou un agent, donnez le score avant et après : une reformulation qui paraît meilleure peut dégrader la détection sans que personne ne le remarque.

La fusion a lieu une fois la CI passée et la proposition relue par un mainteneur.

## Modifier ou traduire ce guide

Les pages se trouvent dans `docs/guide/fr/` et `docs/guide/en/`. Une page et sa traduction portent le même `ref` dans leur en-tête. Si vous en ajoutez une, écrivez-la dans les deux langues et complétez `docs/sitemap.xml`.

Le site publie les changements après la fusion. Un mainteneur les recopie ensuite dans le wiki GitHub :

```bash
python3 scripts/publish-wiki.py          # contrôle les pages et liste les fichiers
python3 scripts/publish-wiki.py --push   # remplace le contenu du wiki
```

Ne modifiez pas le wiki en ligne, car la copie suivante effacerait votre travail.

## Licence de votre contribution

Elle suit celle du dépôt, [CC BY-SA 4.0](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/LICENSE.md).
