---
layout: guide
lang: fr
ref: recipes
order: 7
section: users
nav: "Recettes"
title: "Commandes Green Skill : revue de code, hook Git et CI"
description: "Commandes à copier pour relire un diff avec un agent IA, auditer des fichiers sans modèle, bloquer un commit et contrôler une pull request."
---

Ces commandes servent à relire vos changements avec un agent, à chercher des motifs connus sans modèle et à placer ce contrôle dans Git ou en CI.

## Relire vos changements

| Assistant | Commande ou demande |
| --------- | ------------------- |
| Continue | `cn review --review-agents .continue/agents/eco-check.md` |
| Claude Code | « Lance l'agent eco-check sur mes changements » |
| Cursor, GitHub Copilot, Gemini CLI | `/eco-check` |
| OpenCode | Mentionnez l'agent `eco-check` |
| Mistral Vibe | `vibe --agent eco-check` |
| Kimi CLI | `kimi --agent-file .kimi/agents/eco-check.yaml` |
| Kilo Code | `@eco-check` |
| Codex, ChatGPT | « Relis ce diff sous l'angle écoconception » |

Pour l'accessibilité, remplacez `eco-check` par `accessibilite-check`. Partez d'un état committé : `git diff` montrera ce que l'agent a modifié.

## Auditer sans modèle

Le préfiltre demande Bash et Python 3.

```bash
bash "$REGLES/scripts/eco-audit.sh" src/api.sql src/page.html
```

| Option | Effet |
| ------ | ----- |
| `--index` | Lit le contenu préparé pour le commit |
| `--depot` | Lit tous les fichiers suivis par Git |
| `--tout` | Ajoute les motifs qui produisent plus de faux positifs |
| `--avertir` | Affiche les constats sans faire échouer la commande |
| `--motifs` | Affiche la table des motifs |

La commande sort avec le code 1 si elle trouve un constat `Élevé`, et 2 en cas d'erreur technique.

## Bloquer un commit

Le hook cherche le script dans votre projet. Copiez-y les deux fichiers, puis installez-le :

```bash
cd "$PROJET"
mkdir -p scripts
cp "$REGLES/scripts/eco-audit.sh" "$REGLES/scripts/masquer-commentaires.py" scripts/
bash scripts/eco-audit.sh --installer-hook
```

Si un hook `pre-commit` existe déjà, le script s'arrête sans le modifier. Pour passer outre une fois : `git commit --no-verify`.

## Contrôler une pull request

Après avoir copié les deux fichiers ci-dessus, ajoutez cette étape à votre CI. Récupérez tout l'historique Git, avec `fetch-depth: 0` sur GitHub Actions.

```bash
fichiers=()
while IFS= read -r -d '' fichier; do
  fichiers+=("$fichier")
done < <(git diff --name-only --diff-filter=ACM -z origin/main...HEAD)
if [ "${#fichiers[@]}" -gt 0 ]; then
  bash scripts/eco-audit.sh --avertir -- "${fichiers[@]}"
fi
```

Commencez avec `--avertir`. Retirez l'option quand l'équipe fait confiance aux constats.

## Équiper plusieurs projets

1. Installez Green Skill dans un projet pilote et [vérifiez-le](verifier-l-installation.md).
2. Proposez la copie par pull request dans chaque dépôt, pour que chaque équipe la relise.
3. Notez la version copiée, puis refaites la copie à chaque nouvelle [version](https://github.com/Institut-du-Numerique-Responsable/green-skill/releases).

Le [guide de déploiement](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/docs/guide-deploiement.md) compare les canaux et les modèles possibles.
