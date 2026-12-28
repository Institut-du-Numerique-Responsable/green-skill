---
layout: guide
lang: fr
ref: home
order: 1
section: users
nav: "Accueil"
title: "Guide de Green Skill, règles NR pour assistants IA de code"
description: "Guide de Green Skill : installer les règles d'écoconception et d'accessibilité dans 11 assistants IA, relire du code et contribuer."
---

Green Skill est un jeu de règles d'écoconception et d'accessibilité pour assistants IA de code. L'Institut du Numérique Responsable l'écrit une fois, puis un script le décline pour 11 assistants, dont Claude Code, Cursor, GitHub Copilot et Mistral Vibe.

Vous copiez des fichiers dans votre projet. Votre assistant y lit les règles pendant qu'il code, et peut relire vos changements.

## Utiliser Green Skill

| Vous voulez | Page |
| ----------- | ---- |
| Installer les règles et faire un premier essai | [Bien démarrer](bien-demarrer.md) |
| Trouver les commandes pour votre outil | [Installer par assistant](installer-par-assistant.md) |
| Savoir si votre assistant lit les règles | [Vérifier l'installation](verifier-l-installation.md) |
| Comprendre qui fait quoi : règles, agents, préfiltre | [Comment ça marche](comment-ca-marche.md) |
| Lire une revue et choisir quoi corriger | [Lire un constat](lire-un-constat.md) |
| Copier des commandes : revue, hook, CI | [Recettes](recettes.md) |
| Connaître les référentiels et les langages couverts | [Référentiels et langages](referentiels-et-langages.md) |
| Résoudre un problème | [Questions fréquentes](questions-frequentes.md) |

## Contribuer au projet

| Vous voulez | Page |
| ----------- | ---- |
| Signaler un faux positif ou proposer un changement | [Contribuer](contribuer.md) |
| Ajouter ou modifier une règle | [Écrire une règle](ecrire-une-regle.md) |
| Comprendre l'organisation du dépôt | [Architecture](architecture.md) |

## Green Skill ou un outil spécialisé ?

| Votre situation | Projet |
| --------------- | ------ |
| Votre équipe utilise plusieurs assistants, ou un outil sans version dédiée | Green Skill |
| Vous travaillez avec Claude Code | [Green Claude](https://github.com/Institut-du-Numerique-Responsable/green-claude) |
| Vous travaillez avec OpenAI Codex | [Green Codex](https://github.com/Institut-du-Numerique-Responsable/green-codex) |
| Vous travaillez avec Mistral Vibe | [Green Vibe](https://github.com/Institut-du-Numerique-Responsable/green-vibe) |

Les outils spécialisés ajoutent leurs propres fonctions. L'INR les maintient à part, et leurs règles peuvent différer. Évitez de cumuler deux jeux de règles dans un même projet : l'assistant lirait des consignes en double.
