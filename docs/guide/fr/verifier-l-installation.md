---
layout: guide
lang: fr
ref: check
order: 4
section: users
nav: "Vérifier l'installation"
title: "Vérifier que votre assistant IA applique les règles"
description: "Votre assistant lit-il vraiment les règles de Green Skill ? Contrôlez les fichiers, puis testez-le sur deux exemples qui cachent 18 défauts connus."
---

Pour savoir si votre assistant applique les règles de Green Skill, contrôlez d'abord que les fichiers sont en place, puis faites-lui relire deux exemples volontairement mal écrits. Ils contiennent 18 défauts connus. S'il en trouve au moins 12, l'installation fonctionne ; s'il en trouve moins de 5, il n'a pas chargé les règles.

Ce second contrôle compte, car un fichier bien placé ne prouve pas que l'assistant l'ouvre.

## Contrôler les fichiers

```bash
bash "$REGLES/scripts/verifier-installation.sh" auto "$PROJET"
```

Avec `auto`, le script reconnaît lui-même les outils présents. Vous pouvez aussi nommer le vôtre : `continue`, `claude-code`, `cursor`, `copilot`, `gemini-cli`, `opencode`, `mistral-vibe`, `kimi-cli`, `kilo`, `codex` ou `chatgpt`.

Le script signale notamment un `AGENTS.md` présent mais vide de nos règles. C'est ce qui arrive quand quelqu'un a remplacé le fichier lors d'une fusion.

## Tester l'assistant

Faites l'essai dans un dossier vide où vous ne placez que les règles et les deux exemples. Si vous le lancez depuis le dépôt Green Skill, l'assistant risque de tomber sur le corrigé et d'afficher un score parfait.

```bash
mkdir ~/essai-green-skill
cp -r "$REGLES/versions/claude-code/." ~/essai-green-skill/
cp "$REGLES"/verification/exemple-a-corriger.* ~/essai-green-skill/
```

Remplacez `claude-code` par le dossier de votre outil. Ouvrez ensuite l'assistant dans ce dossier et demandez-lui :

> Relis `exemple-a-corriger.html` et `exemple-a-corriger.sql` sous l'angle écoconception et accessibilité. Liste les écarts et cite le critère source pour chacun.

## Interpréter le score

Enregistrez sa réponse dans `rapport.txt`. Un script compte les défauts retrouvés :

```bash
python3 "$REGLES/scripts/scorer-detection.py" rapport.txt
```

| Résultat | Ce que cela indique |
| -------- | ------- |
| 12 écarts ou plus sur 18 | L'installation fonctionne |
| Entre 5 et 11 | On ne peut pas trancher. Refaites l'essai dans une session neuve |
| Moins de 5 | L'assistant n'a pas chargé les règles. Revenez au contrôle des fichiers |

Le script rapproche des mots, sans juger la qualité de l'explication. Le score est donc plutôt généreux, et il sert surtout à comparer deux essais entre eux.

## Se méfier des critères cités

Le script signale aussi les critères qui n'existent pas, et ce n'est pas un cas d'école. Lors de notre essai de référence, un modèle local a trouvé 16 défauts sur 18, mais il n'en a rattaché qu'un seul au bon critère et il a inventé un identifiant. Avant de reprendre une référence dans un document, vérifiez-la à la source.
