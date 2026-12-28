---
layout: guide
lang: fr
ref: finding
order: 6
section: users
nav: "Lire un constat"
title: "Lire un constat Green Skill et décider s'il faut corriger"
description: "Que signifient Élevé, Moyen, FAIL, REVIEW et PASS dans une revue Green Skill ? Comment vérifier un constat d'écoconception et choisir les priorités."
---

Un constat Green Skill indique un fichier, une ligne, un problème et le critère dont il découle. Le préfiltre lui attribue un niveau, l'agent de revue un verdict. Aucun des deux ne connaît votre projet aussi bien que vous : un constat désigne un endroit à examiner, et la décision de corriger vous revient.

## Ce qu'affiche le préfiltre

```text
verification/exemple-a-corriger.sql:6 [Élevé] SELECT * : lister les colonnes réellement lues
    → GR491_Backend_3
```

On lit ici que la ligne 6 du fichier contient un `SELECT *`, et qu'il vaudrait mieux nommer les colonnes. Le niveau `Élevé` fait échouer la commande, donc bloque un commit si vous avez installé le hook. Le niveau `Moyen` se contente d'informer. La seconde ligne donne le critère source, que vous pouvez retrouver dans les [référentiels](referentiels-et-langages.md).

## Ce que répond l'agent

L'agent lit le code autour du problème avant de se prononcer. Il utilise trois verdicts :

| Verdict | Ce qu'il veut dire | Ce que vous pouvez faire |
| ------- | ---- | ------------ |
| `FAIL` | L'agent a lu le code et confirme le défaut | Vérifier la preuve qu'il donne, puis corriger |
| `REVIEW` | Il lui manque une information ou une mesure | La chercher, ou en discuter avec l'équipe |
| `PASS` | Il a contrôlé ce point sans rien trouver | Lire ce qu'il a réellement contrôlé |

## Par quoi commencer

Les `FAIL` et les constats `Élevé` passent en premier. Parmi eux, le code le plus sollicité mérite votre attention avant le reste : une requête exécutée à chaque page vue pèse plus qu'un script lancé une fois par mois.

Ouvrez la ligne citée et assurez-vous que le problème existe. Une bonne règle peut mal s'appliquer à votre cas. `loading="lazy"`, par exemple, retarde une image visible dès l'ouverture de la page, et ajouter une pagination peut casser le contrat d'une API que d'autres utilisent.

Si le constat est juste, demandez la correction à l'assistant, puis relisez-la comme celle d'un collègue et lancez vos tests.

## Quand vous choisissez de ne pas corriger

Certains compromis sont légitimes. Notez-les dans `.nr/decisions.md` avec la règle, le fichier, la raison et une date de réexamen. L'agent consulte ce fichier pendant ses revues, et vos collègues comprendront le choix dans six mois. Le préfiltre, lui, ne le lit pas : il continuera d'afficher le constat.

## Quand la revue ne trouve rien

Un préfiltre muet signifie qu'aucun motif de sa table n'apparaît dans vos fichiers. Il ne peut pas voir une absence, comme une pagination oubliée ou des données conservées sans limite de durée. Vous ne pouvez donc pas en conclure que le projet respecte un référentiel.
