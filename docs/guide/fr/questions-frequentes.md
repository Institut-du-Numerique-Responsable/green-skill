---
layout: guide
lang: fr
ref: faq
order: 9
section: users
nav: "Questions fréquentes"
title: "Questions fréquentes sur Green Skill"
description: "Règles ignorées, code envoyé à un modèle, consommation de tokens, conformité RGESN, licence : les réponses aux questions que pose l'usage de Green Skill."
---

Voici les questions qui reviennent le plus souvent quand on installe Green Skill : pourquoi l'assistant semble ignorer les règles, ce que devient votre code, combien de tokens cela consomme, si une revue sans défaut vaut conformité, et ce que la licence permet en entreprise.

## Pourquoi mon assistant ignore-t-il les règles ?

Le plus souvent, les fichiers ne se trouvent pas à la racine du projet que vous avez ouvert. Le [contrôle d'installation](verifier-l-installation.md#contrôler-les-fichiers) vous le dira. Pensez aussi à ouvrir une session neuve après la copie. Si tout fonctionnait hier, regardez l'historique de votre `AGENTS.md` ou de votre `CLAUDE.md` : une fusion a pu le remplacer.

## Mon code part-il quelque part ?

Green Skill n'envoie rien : le projet se compose de fichiers texte et de scripts locaux, sans appel réseau. Votre assistant, en revanche, transmet votre code au fournisseur de son modèle, comme il le faisait avant. Pour l'éviter, vous pouvez utiliser Continue avec Ollama, qui exécute le modèle sur votre machine.

## Les règles consomment-elles des tokens ?

Oui, puisque l'assistant doit lire chaque règle qu'il charge. Continue, Cursor et GitHub Copilot limitent ce coût en ne chargeant que les règles du type de fichier ouvert. Le préfiltre n'en consomme aucun, car il ne fait pas appel à un modèle.

## Faut-il choisir Green Skill ou Green Claude ?

Green Claude est le meilleur choix si toute l'équipe travaille avec Claude Code, car il y ajoute un audit et des hooks. Green Skill devient intéressant dès que plusieurs assistants cohabitent et que vous voulez leur donner les mêmes règles. La [page d'accueil](index.md#green-skill-ou-un-outil-spécialisé-) présente aussi les versions pour Codex et Vibe.

## Mon projet est-il conforme au RGESN si la revue ne trouve rien ?

Non, on ne peut pas le conclure. La revue ne lit que du code, alors que beaucoup de critères portent sur l'organisation, les contenus ou l'hébergement du service.

## Pourquoi le correctif proposé est-il faux ?

Parce qu'un modèle peut inventer du code plausible qui ne fonctionne pas. Pendant nos essais, l'un d'eux a appelé `.filter()` sur une `List` Java, qui ne possède pas cette méthode. Relisez les correctifs et lancez vos tests avant de les accepter.

## Pourquoi la revue Continue n'affiche-t-elle rien ?

`cn review` n'affiche son rapport complet que dans un vrai terminal, et seulement s'il y a des changements à relire. Vérifiez ce second point avec `git status`, puis regardez `git diff` : l'agent a peut-être déjà modifié vos fichiers.

## Les règles existent-elles en anglais ?

Non, les règles et les agents sont rédigés en français. Seuls ce guide et le [README](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/README.en.md) ont une version anglaise.

## Puis-je utiliser Green Skill en entreprise ?

Oui, la licence CC BY-SA 4.0 autorise l'usage commercial. Si vous redistribuez les règles, modifiées ou non, citez la source et conservez la même licence. Le [texte complet](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/LICENSE.md) se trouve dans le dépôt.

## Où poser une autre question ?

Le plus simple est d'[ouvrir une issue](https://github.com/Institut-du-Numerique-Responsable/green-skill/issues/new/choose) sur GitHub. Précisez le nom et la version de votre assistant, car le comportement change beaucoup d'un outil à l'autre.
