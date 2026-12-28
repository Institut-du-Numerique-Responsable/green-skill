---
layout: guide
lang: fr
ref: rule
order: 11
section: contributors
nav: "Écrire une règle"
title: "Écrire une règle d'écoconception pour assistant IA"
description: "Comment rédiger une consigne d'écoconception qu'un assistant IA suivra vraiment, la relier à un critère et mesurer son effet avant de la proposer."
---

Une règle Green Skill est un fichier Markdown rangé dans `.continue/rules/`. Elle donne à l'assistant des consignes qu'on peut vérifier, chacune reliée à un critère d'un référentiel. Pour en ajouter une, vous modifiez ce fichier, un script produit les versions des autres assistants, puis vous mesurez l'effet obtenu.

## Choisir le bon fichier

La plupart des consignes trouvent leur place dans une règle existante :

| Votre consigne concerne | Fichier |
| ------------------------ | ------- |
| Un langage | `.continue/rules/ecoconception-<langage>.md` |
| Toute interface web | `.continue/rules/ecoconception-frontend.md` |
| Tout code serveur | `.continue/rules/ecoconception-backend.md` |
| Tous les projets | `.continue/rules/numerique-responsable.md` |
| La revue d'un diff | `.continue/agents/eco-check.md` |

Si vous créez un fichier, ajoutez son nom à la liste `ORDRE` de `scripts/generer-versions.py`. Sans cela, la règle n'arriverait jamais dans les autres assistants, et le contrôle du dépôt vous le rappellera.

## Rédiger la consigne

Voici le début de la règle SQL :

```markdown
---
name: Écoconception SQL
description: Règles d'écoconception pour SQL et PL/SQL, sobriété des lectures, index, pagination, traitements ensemblistes, cycle de vie des données
globs: "**/*.{sql,pks,pkb,prc,fnc,trg}"
---

- Jamais de `SELECT *` : liste explicitement les colonnes nécessaires au besoin.
```

L'en-tête nomme la règle et indique à quels fichiers elle s'applique. La consigne elle-même s'écrit en français, à l'impératif.

Un modèle suit mieux une demande précise qu'un principe général. « Pagine toute requête sur un volume non borné » lui dit quoi faire, et permet au relecteur de constater que c'est fait. « Optimise les requêtes » ne permet ni l'un ni l'autre. Quand vous le pouvez, nommez le défaut tel qu'il apparaît dans le langage ou fixez un seuil.

Citez aussi l'identifiant du critère, à choisir dans `referentiels/`. Enfin, relisez-vous en vous demandant si chaque ligne change vraiment la réponse de l'assistant. Celles qui ne changent rien occupent du contexte à chaque demande, chez tous les utilisateurs.

## Générer les autres versions

```bash
python3 scripts/generer-versions.py
```

Le script réécrit les dossiers de `versions/`. Une règle corrigée à la main à cet endroit serait perdue à la génération suivante.

## Mesurer l'effet

La branche `test-eco` rassemble des fichiers fautifs dans plusieurs langages. Ajoutez-y un cas qui correspond à votre consigne. Pour savoir si votre changement améliore ou dégrade l'ensemble, faites passer le test des 18 défauts avant et après, dans un dossier isolé, comme l'explique [Vérifier l'installation](verifier-l-installation.md#tester-lassistant).

## Ajouter un motif au préfiltre

Certains défauts se repèrent au simple aspect du texte, comme un `SELECT *`. Autant les confier au préfiltre, qui les trouvera à chaque fois sans appeler de modèle. Ajoutez une ligne à la table de `scripts/eco-audit.sh`, avec un motif en ERE POSIX : ni `\b` ni lookahead, que certaines versions de `grep` ne connaissent pas. Complétez ensuite `verification/eco-audit-cases.json` avec un cas fautif, que le motif doit trouver, et un cas correct, qu'il doit ignorer.

## Contrôler le tout

```bash
bash scripts/verifier-depot.sh
```

Quand tout passe, vous pouvez ouvrir votre [pull request](contribuer.md#ouvrir-la-pull-request). Pour le format des agents et les pièges que nous avons déjà rencontrés, consultez [Développer un skill](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/docs/developper-un-skill.md).
