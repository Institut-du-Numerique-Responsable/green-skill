---
layout: guide
lang: fr
ref: start
order: 2
section: users
nav: "Bien démarrer"
title: "Installer Green Skill dans votre assistant IA de code"
description: "Copiez les règles d'écoconception Green Skill dans votre projet, vérifiez leur présence et faites relire un premier changement."
---

Pour installer Green Skill, clonez le dépôt et copiez les fichiers de votre assistant à la racine de votre projet. Vous n'avez aucun service à configurer.

## 1. Récupérer les règles

```bash
git clone https://github.com/Institut-du-Numerique-Responsable/green-skill.git
cd green-skill
export REGLES=$PWD
export PROJET=~/dev/mon-application
```

Remplacez `~/dev/mon-application` par le dossier de votre projet. Les autres pages du guide utilisent ces deux variables.

## 2. Copier les fichiers

Voici l'exemple de Claude Code :

```bash
cp "$REGLES/versions/claude-code/CLAUDE.md" "$PROJET/"
cp -r "$REGLES/versions/claude-code/.nr" "$PROJET/"
cp -r "$REGLES/versions/claude-code/.claude" "$PROJET/"
```

Si votre projet a déjà un `CLAUDE.md`, la première commande l'écrase. Suivez alors [Ajouter les règles à un fichier existant](installer-par-assistant.md#ajouter-les-règles-à-un-fichier-existant).

Pour un autre outil, prenez les commandes dans [Installer par assistant](installer-par-assistant.md).

## 3. Vérifier les fichiers

```bash
bash "$REGLES/scripts/verifier-installation.sh" auto "$PROJET"
```

Le script contrôle la présence et le contenu de chaque fichier.

## 4. Faire un essai

Ouvrez votre assistant dans le projet et demandez, sans parler d'écoconception :

> Écris une requête SQL qui liste les commandes des clients d'une région.

Avec les règles, la requête nomme ses colonnes et pagine le résultat. Si vous obtenez un `SELECT *`, passez à [Vérifier l'installation](verifier-l-installation.md).

## Ensuite

- [Lire un constat](lire-un-constat.md)
- [Recettes](recettes.md) : revue, hook Git et CI
