---
layout: guide
lang: fr
ref: install
order: 3
section: users
nav: "Installer par assistant"
title: "Installer Green Skill dans Cursor, Copilot, Claude Code…"
description: "La commande pour installer les règles Green Skill dans Continue, Claude Code, Cursor, Copilot, Gemini CLI, Vibe, Codex ou ChatGPT, et les pièges à éviter."
---

Chaque assistant IA cherche ses consignes dans un fichier ou un dossier qui lui est propre. Green Skill fournit donc une version pour chacun, à copier à la racine de votre projet. Une seule commande suffit dans la plupart des cas, à condition de ne pas écraser un fichier que votre équipe utilise déjà.

Les commandes ci-dessous supposent que vous avez défini `$REGLES` et `$PROJET`, comme indiqué dans [Bien démarrer](bien-demarrer.md#récupérer-les-règles).

## Les commandes de copie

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

Codex lit le même `AGENTS.md` qu'OpenCode, d'où sa commande un peu différente.

Avant de copier, regardez si votre projet contient déjà un `CLAUDE.md`, un `GEMINI.md` ou un `AGENTS.md`. Un fichier du même nom serait remplacé sans avertissement.

## Ajouter les règles à un fichier existant

Si ce fichier existe, ajoutez les règles à la fin plutôt que de le remplacer. Voici comment faire avec `AGENTS.md` et OpenCode :

```bash
cat "$REGLES/versions/opencode/AGENTS.md" >> "$PROJET/AGENTS.md"
cp -r "$REGLES/versions/opencode/.nr" "$REGLES/versions/opencode/.opencode" "$PROJET/"
```

La démarche est la même pour `CLAUDE.md` et `GEMINI.md`. N'oubliez pas le dossier `.nr/` : le fichier principal ne contient que les règles communes et renvoie vers lui pour celles de chaque langage.

## Quelques réglages selon l'outil

**Mistral Vibe** a besoin de savoir quel modèle utiliser pour les revues. Dans `.vibe/agents/eco-check.toml` et `accessibilite-check.toml`, remplacez la valeur de `active_model` par un modèle auquel vous avez accès.

**Kimi CLI** associe un fichier `.yaml` et un fichier `.md` pour chaque agent. Laissez-les ensemble dans `.kimi/agents/`.

**Kilo Code** découvre les skills tout seul au démarrage, vous n'avez donc rien à ajouter dans `kilo.jsonc`.

**Continue en ligne de commande** exige un modèle déclaré dans `~/.continue/config.yaml`. Le [guide développeur](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/docs/guide-developpeur.md) donne un exemple avec Ollama, qui fait tourner le modèle sur votre machine.

## Le cas de ChatGPT

ChatGPT ne lit pas votre dépôt. Il faut lui donner les règles à la main, dans un GPT personnalisé ou un Projet :

1. Collez le contenu de `versions/chatgpt/instructions-gpt.md` dans les instructions.
2. Téléversez les 5 fichiers de `versions/chatgpt/connaissances/`.
3. Pour chaque demande, collez dans la conversation le code à écrire ou à relire.

## Mettre à jour ou retirer les règles

Pour passer à une version plus récente, lancez `git pull` dans `$REGLES` et refaites la copie. Elle remplace aussi les fichiers que vous avez réglés, comme les `.toml` de Vibe : notez votre `active_model` avant.

Pour retirer Green Skill, supprimez les fichiers copiés. Rien n'a été écrit ailleurs que dans votre projet. Si vous aviez installé le [hook de commit](recettes.md#bloquer-un-commit), effacez également `.git/hooks/pre-commit`.
