---
layout: guide
lang: fr
ref: how
order: 5
section: users
nav: "Comment ça marche"
title: "Comment Green Skill aide l'IA à écrire un code plus sobre"
description: "Des règles pendant l'écriture, un agent à la revue, un script avant le commit : comment les trois contrôles de Green Skill se complètent, et leurs limites."
---

Green Skill intervient à trois moments. Pendant que l'assistant écrit, des règles orientent ses choix. Quand vous le demandez, un agent relit vos changements. Avant un commit ou en CI, un script cherche dans le code des défauts connus, sans faire appel à un modèle d'IA.

Prenons un exemple. Vous demandez le rapport des opérations d'un client, et l'assistant propose :

```sql
SELECT * FROM operations;
```

La requête fonctionne, mais elle lit toutes les colonnes de toutes les opérations. Avec les règles, il choisit les colonnes, ne garde que le client concerné et limite le nombre de lignes :

```sql
SELECT id, client_id, date_operation, montant
FROM operations
WHERE client_id = :id
ORDER BY date_operation DESC
LIMIT 50;
```

## Trois contrôles qui se complètent

Les **règles** agissent le plus tôt, au moment où corriger ne coûte rien. Elles dépendent toutefois de l'attention du modèle, qui peut en oublier une.

Les **agents** `eco-check` et `accessibilite-check` relisent un changement terminé. Ils comprennent le contexte et remarquent ce qui manque, par exemple une pagination. Il leur arrive aussi de se tromper de critère ou de proposer une mauvaise correction.

Le **préfiltre** `eco-audit.sh` est un script. Il donne toujours le même résultat, mais ne reconnaît que les motifs inscrits dans sa table.

Nous les avons comparés sur un corpus de 18 défauts. Le préfiltre en trouve 12 et les rattache tous au bon critère. Un modèle local en trouve 16, avec un seul critère juste. L'un voit davantage, l'autre cite mieux, et c'est pourquoi nous conseillons d'utiliser les deux.

## Quelles règles l'assistant charge

Green Skill contient 15 règles, mais charger tout le lot à chaque demande gaspillerait du contexte. La sélection dépend de votre outil :

- **Continue, Cursor et GitHub Copilot** choisissent selon le type de fichier. Ouvrir un `.sql` charge les règles SQL, sans intervention du modèle.
- **Claude Code, Gemini CLI, OpenCode, Mistral Vibe, Kimi CLI et Codex** lisent un socle commun. Le modèle ouvre ensuite, dans `.nr/regles/`, les fichiers utiles au langage.
- **Kilo Code** présente les règles comme des skills, que le modèle ouvre d'après leur description.
- **ChatGPT** reçoit des instructions courtes et va chercher le reste dans les fichiers de connaissances.

En dehors du premier groupe, c'est donc le modèle qui décide d'ouvrir une règle ou non. Le seul moyen d'en avoir le cœur net est de [tester votre installation](verifier-l-installation.md).

## Ce que Green Skill ne mesure pas

Green Skill ne calcule ni énergie ni carbone, et un code qui respecte toutes les règles peut rester coûteux s'il fait un travail inutile. Pour démontrer un gain, mesurez votre application avant et après le changement : nombre de requêtes, octets transférés, temps CPU.
