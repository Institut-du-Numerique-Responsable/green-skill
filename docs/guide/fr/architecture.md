---
layout: guide
lang: fr
ref: architecture
order: 12
section: contributors
nav: "Architecture"
title: "Architecture de Green Skill : une source, 11 assistants"
description: "Comment Green Skill génère ses règles pour 11 assistants IA depuis une source unique, et ce que la CI vérifie à chaque pull request."
---

Green Skill part d'une source unique, le dossier `.continue/`. Un script Python la convertit aux formats des autres assistants, et la CI refuse une version générée qui s'écarte de la source.

## Le dépôt

| Dossier | Contenu |
| ------- | ------- |
| `.continue/rules/` | Les 15 règles source |
| `.continue/agents/` | Les deux agents de revue |
| `referentiels/` | Les extraits du RGESN, du GR491 et d'Opquast |
| `versions/` | Les formats générés, avec un README écrit à la main |
| `verification/` | Les exemples fautifs et les résultats attendus |
| `scripts/` | Génération, préfiltre, contrôles, wiki |
| `docs/` | Le site, dont ce guide |

## De la source aux assistants

1. Vous modifiez `.continue/rules/` ou `.continue/agents/`.
2. `generer-versions.py` écrit neuf dossiers dans `versions/`.
3. Codex réutilise le `AGENTS.md` d'OpenCode. Continue lit la source.
4. L'utilisateur copie le dossier de son outil dans son projet.

Les versions à fichier unique contiennent un socle et un index. Les règles par langage restent dans `.nr/regles/`, pour que le modèle n'ouvre que les fichiers utiles.

## Les scripts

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

- Les versions générées correspondent à la source.
- Les identifiants RGESN, GR491 et Opquast cités existent.
- Les liens relatifs et les pages de ce guide sont valides.
- Le préfiltre trouve au moins 10 des 18 écarts du corpus.
- Le numéro de version concorde entre les fichiers.

Sur une PR, un second job lance le préfiltre sur les fichiers modifiés et commente le résultat, sans bloquer.

La CI n'ouvre aucun assistant. Pour savoir si une règle change une réponse, testez-la dans l'outil concerné.

## Le site et le wiki

GitHub Pages construit `docs/` avec Jekyll. Les pages d'accueil sont en HTML ; celles de ce guide sont en Markdown et suivent `docs/_layouts/guide.html`. Le wiki reçoit une copie des mêmes fichiers.
