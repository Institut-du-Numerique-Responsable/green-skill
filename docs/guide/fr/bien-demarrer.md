---
layout: guide
lang: fr
ref: start
order: 2
section: users
nav: "Bien démarrer"
title: "Installer Green Skill et faire un premier essai"
description: "Récupérez les règles d'écoconception de Green Skill, copiez-les dans votre projet, puis voyez si votre assistant IA écrit une requête plus sobre."
---

Installer Green Skill consiste à cloner le dépôt, puis à copier à la racine de votre projet les fichiers prévus pour votre assistant IA. Il n'y a ni compte à créer ni service à configurer. Cette page prend Claude Code comme exemple et se termine par un essai qui montre l'effet des règles.

## Récupérer les règles

```bash
git clone https://github.com/Institut-du-Numerique-Responsable/green-skill.git
cd green-skill
export REGLES=$PWD
export PROJET=~/dev/mon-application
```

Remplacez `~/dev/mon-application` par le dossier de votre projet. Les commandes du reste du guide s'appuient sur ces deux variables : si vous ouvrez un nouveau terminal, pensez à les redéfinir.

## Copier les fichiers dans votre projet

Pour Claude Code, il faut le fichier `CLAUDE.md` et deux dossiers : `.nr` contient les règles détaillées, `.claude` les agents de revue.

```bash
cp "$REGLES/versions/claude-code/CLAUDE.md" "$PROJET/"
cp -r "$REGLES/versions/claude-code/.nr" "$PROJET/"
cp -r "$REGLES/versions/claude-code/.claude" "$PROJET/"
```

Attention si votre projet possède déjà un `CLAUDE.md`, car la première commande l'écraserait. Dans ce cas, [ajoutez les règles à la suite du fichier existant](installer-par-assistant.md#ajouter-les-règles-à-un-fichier-existant).

Les autres outils attendent d'autres fichiers. Leurs commandes sont réunies dans [Installer par assistant](installer-par-assistant.md).

## Contrôler la copie

Un script vérifie que rien ne manque et que chaque fichier contient bien ce qu'il doit contenir :

```bash
bash "$REGLES/scripts/verifier-installation.sh" auto "$PROJET"
```

## Voir la différence

Ouvrez votre assistant dans le projet et posez-lui une demande ordinaire, sans prononcer le mot écoconception :

> Écris une requête SQL qui liste les commandes des clients d'une région.

S'il a lu les règles, sa requête nomme les colonnes dont elle a besoin et pagine le résultat. S'il répond par un `SELECT *`, il ne les a sans doute pas chargées : la page [Vérifier l'installation](verifier-l-installation.md) vous aidera à trouver pourquoi.

Une fois l'assistant en place, vous pouvez lui faire relire vos changements ou ajouter un contrôle à chaque commit. Les [recettes](recettes.md) donnent les commandes, et [Lire un constat](lire-un-constat.md) explique ce qu'elles affichent.
