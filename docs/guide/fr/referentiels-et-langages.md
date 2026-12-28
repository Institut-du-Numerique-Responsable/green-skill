---
layout: guide
lang: fr
ref: frameworks
order: 8
section: users
nav: "Référentiels et langages"
title: "RGESN, GR491, Opquast et RGAA dans Green Skill"
description: "De quels référentiels viennent les règles de Green Skill, quelle part en est couverte, comment lire un identifiant et quels sont les 13 langages concernés."
---

Les règles de Green Skill s'appuient sur quatre référentiels : le RGESN et le GR491 pour l'écoconception, Opquast pour la qualité web et le RGAA pour l'accessibilité. Elles couvrent 13 langages de programmation. Le projet n'en reprend pas la totalité, et cette page précise où il s'arrête.

## Ce qui est repris de chaque référentiel

| Référentiel | Éditeur | Dans le dépôt |
| ----------- | ------- | ------------------------ |
| [RGESN 2024](https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/) | Arcep et Arcom, avec l'ADEME | Les [78 critères](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/referentiels/rgesn.md), avec leur identifiant et leur intitulé |
| [GR491](https://gr491.isit-europe.org/) | Institut du Numérique Responsable | [47 recommandations sur 61](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/referentiels/gr491.md) |
| [Opquast](https://checklists.opquast.com/fr/qualite-numerique/) | Opquast | Les [35 règles](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/referentiels/opquast-ecoconception.md) liées à l'écoconception |
| [RGAA 4](https://accessibilite.numerique.gouv.fr/) | État français | Pas d'extrait, mais l'agent `accessibilite-check` s'y réfère |

Le GR491 comprend aussi deux familles, Stratégie et Spécifications, que nous avons laissées de côté. Elles concernent le cadrage du projet, un moment où l'assistant de code n'a pas encore grand-chose à lire.

## Comprendre un identifiant

Quand l'assistant signale un problème, il cite le critère correspondant. `RGESN 4.2` désigne le critère 2 de la thématique 4 du RGESN, `GR491_Backend_1` la première recommandation de la famille Backend du GR491, et `Opquast n°124` la règle 124 de la checklist Opquast.

Notre CI vérifie que tous les identifiants RGESN, GR491 et Opquast cités dans les règles existent. Elle ne voit évidemment pas ceux que votre assistant écrit de son côté, et un modèle peut en inventer. Contrôlez-les avant de les reprendre ailleurs.

## Les langages couverts

Pour le web, Green Skill traite HTML, CSS, JavaScript et TypeScript. Côté données, les règles SQL valent aussi pour PL/SQL. Les langages d'application sont Java, C#, Python, PHP et Ruby. Rust, C et C++ ont également leurs règles.

D'autres règles ne se rattachent à aucun langage en particulier : numérique responsable, backend, frontend, qualité web, usage sobre de l'assistant. Celle du backend se charge également pour Go et Kotlin, même si ces deux langages n'ont pas encore de règle à eux.

## Green Skill rend-il un projet conforme ?

Non, et aucun outil qui se limite au code ne le peut. Ces référentiels portent aussi sur l'utilité du service, ses contenus et son hébergement. Green Skill vous aide à traiter la partie technique. Pour publier une déclaration, faites évaluer l'ensemble du service par une personne.
