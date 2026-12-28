---
layout: guide
lang: fr
ref: rule
order: 11
section: contributors
nav: "Écrire une règle"
title: "Écrire une règle d'écoconception pour assistant IA"
description: "Choisir le fichier, rédiger une consigne vérifiable, citer le critère, générer les versions et mesurer l'effet sur 18 écarts connus."
---

Une règle Green Skill est un fichier Markdown de `.continue/rules/`. Elle donne à l'assistant des consignes vérifiables, reliées à un critère source. Un script la convertit ensuite pour les autres outils.

## 1. Choisir le fichier

| Votre consigne vaut pour | Fichier |
| ------------------------ | ------- |
| Un langage | `.continue/rules/ecoconception-<langage>.md` |
| Toute interface web | `.continue/rules/ecoconception-frontend.md` |
| Tout code serveur | `.continue/rules/ecoconception-backend.md` |
| Tous les projets | `.continue/rules/numerique-responsable.md` |
| La revue d'un diff | `.continue/agents/eco-check.md` |

Pour un nouveau fichier, ajoutez aussi son nom à la liste `ORDRE` de `scripts/generer-versions.py`. Le contrôle du dépôt refuse une règle oubliée.

## 2. Rédiger la consigne

Le début de la règle SQL montre la forme attendue :

```markdown
---
name: Écoconception SQL
description: Règles d'écoconception pour SQL et PL/SQL, sobriété des lectures, index, pagination, traitements ensemblistes, cycle de vie des données
globs: "**/*.{sql,pks,pkb,prc,fnc,trg}"
---

- Jamais de `SELECT *` : liste explicitement les colonnes nécessaires au besoin.
```

- Écrivez en français, à l'impératif.
- Décrivez un comportement qu'on peut vérifier : « pagine toute requête sur un volume non borné » plutôt que « optimise les requêtes ».
- Nommez le défaut du langage ou donnez un seuil.
- Citez un identifiant présent dans `referentiels/`.
- Coupez ce qui ne change pas la réponse de l'assistant : chaque ligne consomme du contexte.

## 3. Générer les autres versions

```bash
python3 scripts/generer-versions.py
```

Le script réécrit les dossiers de `versions/`. N'y modifiez pas les règles à la main.

## 4. Mesurer l'effet

La branche `test-eco` contient des fichiers fautifs par langage. Ajoutez-y un cas pour votre consigne. Comparez ensuite le score avant et après, en suivant [Vérifier l'installation](verifier-l-installation.md#2-tester-lassistant) dans un dossier isolé.

## 5. Ajouter un motif au préfiltre

Si `grep` peut repérer le défaut, ajoutez une ligne à la table de `scripts/eco-audit.sh`. Écrivez le motif en ERE POSIX, sans `\b` ni lookahead. Ajoutez un cas fautif et un cas correct à `verification/eco-audit-cases.json`.

## 6. Contrôler

```bash
bash scripts/verifier-depot.sh
```

Ouvrez ensuite votre [pull request](contribuer.md#ouvrir-la-pull-request). Le guide [Développer un skill](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/docs/developper-un-skill.md) détaille le format des agents et les pièges connus.
