---
layout: guide
lang: fr
ref: how
order: 5
section: users
nav: "Comment ça marche"
title: "Comment Green Skill rend le code généré par l'IA plus sobre"
description: "Règles pendant l'écriture, agents à la revue, préfiltre au commit : ce que chaque étage de Green Skill voit et ce qu'il rate."
---

Green Skill agit à trois moments : des règles guident l'assistant pendant l'écriture, des agents relisent vos changements, et un script cherche des motifs connus avant le commit.

## Trois étages

| Étage | Quand | Appelle un modèle | Limite |
| ----- | ----- | ----------------- | ------ |
| Règles | Pendant l'écriture | Oui, votre assistant | L'assistant peut en oublier une |
| Agents `eco-check` et `accessibilite-check` | Quand vous demandez une revue | Oui | Ils peuvent se tromper de critère ou de correctif |
| Préfiltre `eco-audit.sh` | Au commit, en CI ou à la demande | Non | Il ne voit que les motifs de sa table |

Sur les 18 écarts du corpus de test, le préfiltre en trouve 12 et un modèle local 16. Le préfiltre les rattache tous au bon critère ; le modèle n'y est parvenu qu'une fois. Utilisez les deux.

## Un exemple

Vous demandez le rapport des opérations d'un client. Sans consigne, un assistant peut écrire :

```sql
SELECT * FROM operations;
```

Avec les règles, il choisit les colonnes, filtre et limite :

```sql
SELECT id, client_id, date_operation, montant
FROM operations
WHERE client_id = :id
ORDER BY date_operation DESC
LIMIT 50;
```

## Quelles règles l'assistant charge

Green Skill contient 15 règles. Votre outil détermine celles qu'il lit :

| Assistant | Chargement |
| --------- | ---------- |
| Continue, Cursor, GitHub Copilot | Selon le type de fichier. Un fichier `.sql` charge les règles SQL |
| Claude Code, Gemini CLI, OpenCode, Mistral Vibe, Kimi CLI, Codex | Un socle commun, puis les fichiers de `.nr/regles/` que le modèle ouvre selon le langage |
| Kilo Code | Des skills que le modèle ouvre selon leur description |
| ChatGPT | Des instructions courtes et des fichiers de connaissances |

Dans les trois derniers cas, le modèle décide. [Vérifiez l'installation](verifier-l-installation.md) dans votre outil.

## Ce que Green Skill ne mesure pas

Green Skill ne calcule ni énergie ni carbone. Un code qui suit les règles peut rester coûteux. Pour prouver un gain, mesurez avant et après : nombre de requêtes, octets transférés, temps CPU.
