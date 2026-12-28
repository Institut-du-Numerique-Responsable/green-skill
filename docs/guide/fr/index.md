---
layout: guide
lang: fr
ref: home
order: 1
section: users
nav: "Accueil"
title: "Green Skill, règles d'écoconception pour assistants IA"
description: "Green Skill donne à 11 assistants IA de code les mêmes règles d'écoconception et d'accessibilité. Ce guide explique comment l'installer et y contribuer."
---

Green Skill est un jeu de règles d'écoconception et d'accessibilité destiné aux assistants IA qui écrivent du code. L'Institut du Numérique Responsable (INR) le rédige une seule fois, puis un script l'adapte au format de 11 assistants, parmi lesquels Claude Code, Cursor, GitHub Copilot et Mistral Vibe.

En pratique, vous copiez quelques fichiers dans votre projet. Votre assistant y trouve de quoi faire des choix plus sobres pendant qu'il code : ne lire que les colonnes utiles, paginer une liste, charger une image au moment où elle devient visible. Vous pouvez aussi lui demander de relire vos changements avec ces mêmes règles.

## Prendre le projet en main

[Bien démarrer](bien-demarrer.md) vous conduit de la copie des fichiers à un premier essai. Si vous savez déjà quel outil vous voulez équiper, [Installer par assistant](installer-par-assistant.md) donne directement la commande. Un détour par [Vérifier l'installation](verifier-l-installation.md) vaut la peine, car un assistant peut très bien ignorer un fichier pourtant placé au bon endroit.

Les règles ne font pas tout. [Comment ça marche](comment-ca-marche.md) présente les trois niveaux de contrôle du projet et ce que chacun laisse passer. Quand une revue vous signale un problème, [Lire un constat](lire-un-constat.md) vous aide à décider s'il faut le corriger, et les [recettes](recettes.md) montrent comment placer ces contrôles dans Git ou en CI.

Vous trouverez aussi le détail des [référentiels et des langages couverts](referentiels-et-langages.md), ainsi que les réponses aux [questions fréquentes](questions-frequentes.md).

## Green Skill ou un outil spécialisé ?

Green Skill convient surtout aux équipes qui utilisent plusieurs assistants, ou un outil pour lequel l'INR n'a pas de version dédiée. Si tout le monde travaille avec le même, regardez d'abord s'il existe une intégration faite pour lui :

- [Green Claude](https://github.com/Institut-du-Numerique-Responsable/green-claude) pour Claude Code ;
- [Green Codex](https://github.com/Institut-du-Numerique-Responsable/green-codex) pour OpenAI Codex ;
- [Green Vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe) pour Mistral Vibe.

Ces projets ajoutent des fonctions propres à leur outil. Ils évoluent séparément et leurs règles peuvent différer de celles de Green Skill. Mieux vaut donc en choisir un seul par projet, sans quoi l'assistant lira deux fois des consignes voisines.

## Participer au projet

Un faux positif bien décrit nous aide autant qu'une nouvelle règle. La page [Contribuer](contribuer.md) explique comment signaler l'un ou proposer l'autre. Avant de modifier une consigne, lisez [Écrire une règle](ecrire-une-regle.md). L'organisation du dépôt et le travail de la CI sont décrits dans [Architecture](architecture.md).
