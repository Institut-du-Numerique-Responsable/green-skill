---
layout: guide
lang: fr
ref: faq
order: 9
section: users
nav: "Questions fréquentes"
title: "Questions fréquentes sur Green Skill"
description: "Règles ignorées, confidentialité, tokens, conformité RGESN, usage en entreprise et choix entre Green Skill et Green Claude : les réponses."
---

Cette page répond aux questions courantes sur Green Skill : règles ignorées, confidentialité, tokens, licence et choix entre les outils de l'INR.

## Pourquoi mon assistant ignore-t-il les règles ?

Les fichiers doivent se trouver à la racine du projet que vous ouvrez. Lancez le [contrôle d'installation](verifier-l-installation.md#1-contrôler-les-fichiers), puis ouvrez une session neuve. Si les règles marchaient hier, une fusion a peut-être remplacé votre `AGENTS.md` ou votre `CLAUDE.md`.

## Mon code part-il quelque part ?

Green Skill ne contient que des fichiers texte et des scripts locaux, sans appel réseau. Votre assistant, lui, envoie votre code au fournisseur de son modèle. Avec Continue et Ollama, le modèle tourne sur votre machine.

## Les règles consomment-elles des tokens ?

Oui. L'assistant lit chaque règle qu'il charge. Continue, Cursor et GitHub Copilot ne chargent que les règles du type de fichier ouvert. Le préfiltre n'en consomme aucun.

## Faut-il choisir Green Skill ou Green Claude ?

Prenez Green Claude si toute l'équipe utilise Claude Code : il ajoute un audit et des hooks. Prenez Green Skill pour partager les mêmes règles entre plusieurs assistants. La [page d'accueil](index.md#green-skill-ou-un-outil-spécialisé-) compare les projets.

## Mon projet est-il conforme au RGESN si la revue ne trouve rien ?

Vous ne pouvez pas le conclure. La revue lit du code, et beaucoup de critères portent sur l'organisation, les contenus ou l'hébergement.

## Pourquoi le correctif proposé est-il faux ?

Un modèle peut inventer. Pendant les essais, l'un d'eux a appelé `.filter()` sur une `List` Java, qui n'a pas cette méthode. Relisez chaque correctif et lancez vos tests.

## Pourquoi la revue Continue n'affiche-t-elle rien ?

Lancez `cn review` dans un vrai terminal et vérifiez que Git voit des changements avec `git status`. Regardez aussi `git diff` : l'agent a peut-être déjà modifié vos fichiers.

## Les règles existent-elles en anglais ?

Non. Les règles et les agents sont en français. Ce guide et le [README](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/README.en.md) existent en anglais.

## Puis-je l'utiliser en entreprise ?

Oui. La licence CC BY-SA 4.0 autorise l'usage commercial. Si vous redistribuez les règles, citez la source et gardez la même licence. Lisez la [licence](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/LICENSE.md).

## Où poser une autre question ?

[Ouvrez une issue](https://github.com/Institut-du-Numerique-Responsable/green-skill/issues/new/choose), avec le nom et la version de votre assistant.
