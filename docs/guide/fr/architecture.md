---
layout: guide
lang: fr
ref: architecture
order: 12
section: contributors
nav: "Architecture"
title: "Architecture de Green Skill : une source, 11 assistants"
description: "Où se trouvent les règles de Green Skill, comment un script les convertit pour 11 assistants IA et ce que la CI contrôle à chaque pull request."
---

Toutes les règles de Green Skill partent du dossier `.continue/`, au format de l'assistant Continue. Un script Python les convertit pour les autres outils et écrit le résultat dans `versions/`. À chaque pull request, la CI refait la conversion et refuse un dossier généré qui ne correspond plus à la source.

Ce choix évite d'entretenir onze copies à la main, qui finiraient par se contredire.

## De la source au projet de l'utilisateur

Quand vous modifiez une règle ou un agent, `generer-versions.py` écrit neuf dossiers dans `versions/`. Continue n'en a pas besoin, puisqu'il lit la source, et Codex réutilise le `AGENTS.md` d'OpenCode : cela fait bien onze assistants. L'utilisateur copie ensuite le dossier de son outil dans son projet.

Certains outils n'acceptent qu'un seul fichier de consignes. Y mettre les 15 règles alourdirait toutes les demandes, même celles qui ne concernent qu'un langage. Leur version contient donc un socle commun et un index, et les règles par langage restent dans `.nr/regles/`, où le modèle ouvre ce qui lui sert.

## Où trouver quoi

| Dossier | Contenu |
| ------- | ------- |
| `.continue/rules/` | Les 15 règles source |
| `.continue/agents/` | Les deux agents de revue |
| `referentiels/` | Les extraits du RGESN, du GR491 et d'Opquast |
| `versions/` | Les formats générés, avec un README écrit à la main |
| `verification/` | Les exemples fautifs et les résultats attendus |
| `scripts/` | Génération, préfiltre, contrôles, wiki |
| `docs/` | Le site, dont ce guide |

Les scripts que vous croiserez le plus souvent :

| Script | Rôle |
| ------ | ---- |
| `generer-versions.py` | Écrit `versions/`. Avec `--check`, compare sans écrire |
| `eco-audit.sh` | Cherche les motifs connus |
| `masquer-commentaires.py` | Retire les commentaires SQL, HTML et Python avant la recherche |
| `verifier-installation.sh` | Contrôle les fichiers copiés dans un projet |
| `scorer-detection.py` | Compte les écarts trouvés dans un rapport |
| `verifier-depot.sh` | Lance tous les contrôles du dépôt |
| `publish-wiki.py` | Contrôle ce guide et le recopie dans le wiki |

## Ce que la CI vérifie

Le premier job lance `verifier-depot.sh`, le même script que sur votre poste. Il s'assure que :

- les versions générées correspondent à la source ;
- les identifiants RGESN, GR491 et Opquast cités existent ;
- les liens relatifs et les pages de ce guide sont valides ;
- le préfiltre trouve toujours au moins 10 des 18 défauts du corpus ;
- le numéro de version est le même partout.

Sur une pull request, un second job passe le préfiltre sur les fichiers modifiés et publie le résultat en commentaire. Il informe sans bloquer.

La CI n'ouvre aucun assistant. Elle peut garantir qu'une règle est bien distribuée, mais seul un essai dans l'outil concerné dira si elle change les réponses.

## Le site et le wiki

GitHub Pages construit `docs/` avec Jekyll. Les pages d'accueil sont écrites en HTML, celles de ce guide en Markdown avec la mise en page `docs/_layouts/guide.html`. Le wiki reçoit une copie des mêmes fichiers Markdown, ce qui évite d'avoir deux textes à tenir à jour.
