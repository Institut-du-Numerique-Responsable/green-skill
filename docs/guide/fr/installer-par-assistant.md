---
layout: guide
lang: fr
ref: install
order: 3
section: users
nav: "Installer par assistant"
title: "Règles d'écoconception pour Cursor, Copilot, Claude, Gemini…"
description: "Commandes d'installation de Green Skill pour Continue, Claude Code, Cursor, Copilot, Gemini CLI, OpenCode, Vibe, Codex, Kimi, Kilo et ChatGPT."
---

Chaque assistant lit les règles à un endroit précis. Copiez les fichiers de votre outil à la racine de votre projet, après avoir défini `$REGLES` et `$PROJET` ([Bien démarrer](bien-demarrer.md#1-récupérer-les-règles)).

## Commandes de copie

| Assistant | Commande |
| --------- | -------- |
| [Continue](https://continue.dev) | `cp -r "$REGLES/.continue" "$PROJET/"` |
| [Claude Code](https://claude.com/claude-code) | `cp -r "$REGLES/versions/claude-code/." "$PROJET/"` |
| [Cursor](https://cursor.com) | `cp -r "$REGLES/versions/cursor/." "$PROJET/"` |
| [GitHub Copilot](https://github.com/features/copilot) | `cp -r "$REGLES/versions/copilot/." "$PROJET/"` |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | `cp -r "$REGLES/versions/gemini-cli/." "$PROJET/"` |
| [OpenCode](https://opencode.ai) | `cp -r "$REGLES/versions/opencode/." "$PROJET/"` |
| [Mistral Vibe](https://docs.mistral.ai/vibe) | `cp -r "$REGLES/versions/mistral-vibe/." "$PROJET/"` |
| [Kimi CLI](https://github.com/MoonshotAI/kimi-cli) | `cp -r "$REGLES/versions/kimi-cli/." "$PROJET/"` |
| [Kilo Code](https://kilo.ai) | `cp -r "$REGLES/versions/kilo/." "$PROJET/"` |
| [OpenAI Codex](https://developers.openai.com/codex) | `cp -r "$REGLES/versions/opencode/AGENTS.md" "$REGLES/versions/opencode/.nr" "$PROJET/"` |

Ces commandes remplacent les fichiers du même nom. Avant de les lancer, regardez si votre projet contient déjà un `CLAUDE.md`, un `GEMINI.md` ou un `AGENTS.md`.

## Ajouter les règles à un fichier existant

Ajoutez le contenu à la suite de votre fichier, puis copiez les dossiers :

```bash
cat "$REGLES/versions/opencode/AGENTS.md" >> "$PROJET/AGENTS.md"
cp -r "$REGLES/versions/opencode/.nr" "$REGLES/versions/opencode/.opencode" "$PROJET/"
```

Le principe vaut pour `CLAUDE.md` et `GEMINI.md`. Copiez toujours le dossier `.nr/` avec le fichier principal : il contient les règles par langage.

## Réglages propres à un outil

- **Mistral Vibe** : dans `.vibe/agents/eco-check.toml` et `accessibilite-check.toml`, remplacez `active_model` par un modèle disponible chez vous.
- **Kimi CLI** : gardez les fichiers `.yaml` et `.md` ensemble dans `.kimi/agents/`.
- **Kilo Code** : n'ajoutez rien à `kilo.jsonc`. Kilo découvre les skills au démarrage.
- **Continue en ligne de commande** : déclarez un modèle dans `~/.continue/config.yaml`. Le [guide développeur](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/docs/guide-developpeur.md) donne un exemple avec Ollama.

## ChatGPT

ChatGPT ne lit pas votre dépôt. Créez un GPT personnalisé ou un Projet :

1. Collez `versions/chatgpt/instructions-gpt.md` dans les instructions.
2. Téléversez les 5 fichiers de `versions/chatgpt/connaissances/`.
3. Collez ensuite votre code dans la conversation.

## Mettre à jour ou retirer

Pour mettre à jour, lancez `git pull` dans `$REGLES`, puis refaites la copie. Reportez vos réglages, comme `active_model`.

Pour retirer Green Skill, supprimez les fichiers copiés. L'installation n'écrit rien hors de votre projet.
