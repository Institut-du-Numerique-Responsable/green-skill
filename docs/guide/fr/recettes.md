---
layout: guide
lang: fr
ref: recipes
order: 7
section: users
nav: "Recettes"
title: "Revue de code, hook Git et CI avec Green Skill"
description: "Les commandes Green Skill pour relire un diff avec un agent IA, auditer des fichiers sans modèle, bloquer un commit et contrôler vos pull requests."
---

Avec Green Skill, vous pouvez faire relire vos changements par un agent IA, ou lancer un script qui cherche des défauts connus sans appeler de modèle. Ce script se branche aussi sur Git et sur votre CI. Cette page réunit les commandes à copier, de la revue ponctuelle au contrôle automatique.

## Faire relire vos changements par un agent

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

Pour une revue d'accessibilité, remplacez `eco-check` par `accessibilite-check`.

Selon l'outil, l'agent peut modifier des fichiers. Si vous partez d'un état déjà committé, `git diff` vous montrera exactement ce qu'il a touché.

## Auditer des fichiers sans modèle

Le préfiltre n'a besoin que de Bash et de Python 3. Donnez-lui les fichiers à examiner :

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

La commande renvoie le code 1 quand elle trouve un constat `Élevé`, et le code 2 en cas d'erreur technique. C'est ce qui permet à Git et à la CI de réagir.

## Bloquer un commit

Le hook appelle le script depuis votre projet. Il faut donc y copier les deux fichiers avant de l'installer :

```bash
cd "$PROJET"
mkdir -p scripts
cp "$REGLES/scripts/eco-audit.sh" "$REGLES/scripts/masquer-commentaires.py" scripts/
bash scripts/eco-audit.sh --installer-hook
```

Si vous avez déjà un hook `pre-commit`, le script s'arrête et n'y touche pas. Et si un constat vous bloque à tort un jour de livraison, `git commit --no-verify` permet de passer outre pour cette fois.

## Contrôler une pull request

La CI utilise les deux mêmes fichiers, que vous aurez donc committés dans `scripts/`. L'étape ci-dessous n'examine que les fichiers modifiés par la pull request, pour ne pas reprocher à quelqu'un des défauts plus anciens. Elle compare deux branches et a besoin de tout l'historique Git : sur GitHub Actions, réglez `fetch-depth: 0`.

```bash
fichiers=()
while IFS= read -r -d '' fichier; do
  fichiers+=("$fichier")
done < <(git diff --name-only --diff-filter=ACM -z origin/main...HEAD)
if [ "${#fichiers[@]}" -gt 0 ]; then
  bash scripts/eco-audit.sh --avertir -- "${fichiers[@]}"
fi
```

L'option `--avertir` affiche les constats sans bloquer personne. Gardez-la le temps que l'équipe se fasse un avis sur leur pertinence, puis retirez-la si vous voulez en faire une condition de fusion.

## Équiper plusieurs projets

Commencez par un projet pilote et [vérifiez que l'assistant y lit les règles](verifier-l-installation.md). Proposez ensuite la copie aux autres dépôts par pull request : chaque équipe peut la relire et poser ses questions avant de l'adopter.

Notez quelque part la version copiée. Les règles évoluent, et il faudra refaire la copie à chaque nouvelle [version](https://github.com/Institut-du-Numerique-Responsable/green-skill/releases). Le [guide de déploiement](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/docs/guide-deploiement.md) compare les différentes façons de diffuser les règles et les modèles à utiliser.
