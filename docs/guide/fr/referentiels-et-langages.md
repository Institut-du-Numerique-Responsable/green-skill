---
layout: guide
lang: fr
ref: frameworks
order: 8
section: users
nav: "Référentiels et langages"
title: "RGESN, GR491, Opquast et RGAA dans votre assistant IA"
description: "Les quatre référentiels que Green Skill traduit en règles, leur part couverte et les 13 langages, de SQL et JavaScript à Rust et C++."
---

Green Skill traduit quatre référentiels, le RGESN, le GR491, Opquast et le RGAA, en consignes pour assistants IA. Ses règles couvrent 13 langages.

## Les référentiels

| Référentiel | Éditeur | Ce que le dépôt contient |
| ----------- | ------- | ------------------------ |
| [RGESN 2024](https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/) | Arcep et Arcom, avec l'ADEME | Les [78 critères](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/referentiels/rgesn.md), par identifiant et intitulé |
| [GR491](https://gr491.isit-europe.org/) | Institut du Numérique Responsable | [47 recommandations sur 61](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/referentiels/gr491.md) |
| [Opquast](https://checklists.opquast.com/fr/qualite-numerique/) | Opquast | [35 règles](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/referentiels/opquast-ecoconception.md) liées à l'écoconception |
| [RGAA 4](https://accessibilite.numerique.gouv.fr/) | État français | Pas d'extraction. L'agent `accessibilite-check` s'y réfère |

Le GR491 compte aussi les familles Stratégie et Spécifications. Le dépôt les laisse de côté : elles se traitent au cadrage du projet.

## Lire un identifiant

| Exemple | Source |
| ------- | ------ |
| `RGESN 4.2` | Critère 2 de la thématique 4 du RGESN |
| `GR491_Backend_1` | Recommandation 1 de la famille Backend |
| `Opquast n°124` | Règle 124 de la checklist Opquast |

La CI du dépôt vérifie que les identifiants RGESN, GR491 et Opquast cités par les règles existent. Elle ne peut pas vérifier ceux que votre assistant écrit.

## Les langages

| Famille | Langages |
| ------- | -------- |
| Web | HTML, CSS, JavaScript, TypeScript |
| Données | SQL, avec PL/SQL |
| Applications | Java, C#, Python, PHP, Ruby |
| Système | Rust, C, C++ |

Des règles générales s'ajoutent : numérique responsable, backend, frontend, qualité web et usage sobre de l'assistant. Le backend s'applique aussi aux fichiers Go et Kotlin, sans règle propre à ces langages.

## Suis-je conforme ?

Green Skill ne délivre aucune conformité. Les référentiels portent aussi sur vos besoins, vos contenus et votre hébergement. Pour une déclaration, faites évaluer le service complet par une personne.
