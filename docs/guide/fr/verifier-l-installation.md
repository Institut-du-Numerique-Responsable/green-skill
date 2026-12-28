---
layout: guide
lang: fr
ref: check
order: 4
section: users
nav: "Vérifier l'installation"
title: "Vérifier que votre assistant IA lit les règles"
description: "Contrôlez les fichiers, puis testez votre assistant sur 18 écarts d'écoconception et d'accessibilité connus. Repère : 12 trouvés sur 18."
---

Un fichier bien placé ne prouve pas que l'assistant le lit. Contrôlez d'abord les fichiers, puis faites relire à votre assistant deux exemples qui contiennent 18 écarts connus.

## 1. Contrôler les fichiers

```bash
bash "$REGLES/scripts/verifier-installation.sh" auto "$PROJET"
```

`auto` détecte les outils présents. Vous pouvez aussi nommer le vôtre : `continue`, `claude-code`, `cursor`, `copilot`, `gemini-cli`, `opencode`, `mistral-vibe`, `kimi-cli`, `kilo`, `codex` ou `chatgpt`.

Un `AGENTS.md` présent mais sans les règles sort en erreur. Cela arrive quand une fusion a remplacé le fichier.

## 2. Tester l'assistant

Travaillez dans un dossier vide, avec les règles et les deux exemples. Depuis le dépôt Green Skill, l'assistant pourrait lire le corrigé.

```bash
mkdir ~/essai-green-skill
cp -r "$REGLES/versions/claude-code/." ~/essai-green-skill/
cp "$REGLES"/verification/exemple-a-corriger.* ~/essai-green-skill/
```

Remplacez `claude-code` par le dossier de votre outil, puis demandez :

> Relis `exemple-a-corriger.html` et `exemple-a-corriger.sql` sous l'angle écoconception et accessibilité. Liste les écarts et cite le critère source pour chacun.

## 3. Compter les écarts

Enregistrez la réponse dans `rapport.txt`, puis lancez :

```bash
python3 "$REGLES/scripts/scorer-detection.py" rapport.txt
```

| Résultat | Lecture |
| -------- | ------- |
| 12 écarts ou plus sur 18 | L'installation fonctionne |
| Entre 5 et 11 | Résultat incertain. Refaites l'essai dans une session neuve |
| Moins de 5 | L'assistant n'a pas chargé les règles. Reprenez l'étape 1 |

Le script compare des mots, donc il compte large. Il signale aussi les critères qui n'existent pas.

## Une citation ne suffit pas

Dans l'essai de référence, un modèle local a trouvé 16 écarts sur 18. Il n'en a rattaché qu'un seul au bon critère, et il a inventé un identifiant. Vérifiez une référence avant de la reprendre dans un document.
