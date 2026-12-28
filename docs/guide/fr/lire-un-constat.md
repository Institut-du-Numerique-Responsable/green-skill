---
layout: guide
lang: fr
ref: finding
order: 6
section: users
nav: "Lire un constat"
title: "Lire un constat d'écoconception et choisir quoi corriger"
description: "Niveaux Élevé et Moyen du préfiltre, verdicts FAIL, REVIEW et PASS des agents : comprendre un constat Green Skill et décider."
---

Un constat Green Skill désigne un fichier, une ligne, un problème et le critère source. Le préfiltre lui donne un niveau, l'agent un verdict. Dans les deux cas, lisez le code avant de corriger.

## Un constat du préfiltre

```text
verification/exemple-a-corriger.sql:6 [Élevé] SELECT * : lister les colonnes réellement lues
    → GR491_Backend_3
```

| Élément | Sens |
| ------- | ---- |
| `exemple-a-corriger.sql:6` | Fichier et ligne |
| `[Élevé]` | Niveau. `Élevé` fait échouer la commande, `Moyen` informe |
| Le texte | Le motif trouvé et la piste de correction |
| `GR491_Backend_3` | Critère source, à lire dans les [référentiels](referentiels-et-langages.md) |

## Un verdict de l'agent

| Verdict | Sens | Votre action |
| ------- | ---- | ------------ |
| `FAIL` | L'agent a lu le code et confirme le défaut | Vérifiez la preuve, puis corrigez |
| `REVIEW` | Il manque une information ou une mesure | Cherchez-la, ou décidez avec l'équipe |
| `PASS` | L'agent a contrôlé ce point | Lisez la portée du contrôle |

## Choisir quoi corriger

1. Commencez par les `FAIL` et les constats `Élevé`.
2. Ouvrez la ligne citée et confirmez le problème.
3. Traitez d'abord le code que vos utilisateurs sollicitent le plus.
4. Demandez la correction à l'assistant, puis relisez-la comme celle d'un collègue.
5. Lancez vos tests.

Une bonne règle peut mal convenir à un cas. `loading="lazy"` retarde une image visible dès l'ouverture de la page. Une pagination peut casser le contrat d'une API.

## Garder une décision

Vous acceptez un compromis ? Notez-le dans `.nr/decisions.md` : règle, fichier, raison et date de réexamen. L'agent consulte ce fichier pendant ses revues. Le préfiltre ne le lit pas et affichera encore le constat.

## Quand rien ne sort

Le préfiltre n'a trouvé aucun motif de sa table. Il ne voit pas une absence, comme une pagination oubliée ou des données gardées sans limite. Ce résultat ne prouve pas la conformité à un référentiel.
