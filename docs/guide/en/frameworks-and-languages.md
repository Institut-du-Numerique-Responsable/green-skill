---
layout: guide
lang: en
ref: frameworks
order: 8
section: users
nav: "Frameworks and languages"
title: "RGESN, GR491, Opquast and RGAA in Green Skill"
description: "Which frameworks the Green Skill rules come from, how much of each is covered, how to read a criterion identifier and which 13 languages are supported."
---

The Green Skill rules draw on four French frameworks: RGESN and GR491 for eco-design, Opquast for web quality and RGAA for accessibility. They cover 13 programming languages. The project doesn't include every criterion of every framework, and this page spells out where it stops.

## What we take from each framework

| Framework | Publisher | In the repository |
| --------- | --------- | ------------------------- |
| [RGESN 2024](https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/), eco-design | Arcep and Arcom, with ADEME | The [78 criteria](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/referentiels/rgesn.md), with their identifier and title |
| [GR491](https://gr491.isit-europe.org/), responsible design | Institut du Numérique Responsable | [47 recommendations out of 61](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/referentiels/gr491.md) |
| [Opquast](https://checklists.opquast.com/fr/qualite-numerique/), web quality | Opquast | The [35 rules](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/referentiels/opquast-ecoconception.md) related to eco-design |
| [RGAA 4](https://accessibilite.numerique.gouv.fr/), accessibility | French State | No extract, but the `accessibilite-check` agent refers to it |

GR491 has two more families, Strategy and Specifications, which we left out. They deal with framing the project, a stage where a coding assistant has little to read yet.

## Making sense of an identifier

When the assistant reports a problem, it cites the matching criterion. `RGESN 4.2` is criterion 2 of RGESN theme 4, `GR491_Backend_1` is the first recommendation in the GR491 Backend family, and `Opquast n°124` is rule 124 of the Opquast checklist.

Our CI verifies that every RGESN, GR491 and Opquast identifier cited in the rules exists. It obviously can't see the ones your assistant writes, and a model may invent some. Look them up before you quote them elsewhere.

## Languages covered

On the web side, Green Skill handles HTML, CSS, JavaScript and TypeScript. For data, the SQL rules also apply to PL/SQL. Application languages are Java, C#, Python, PHP and Ruby, and there are rules for Rust, C and C++ too.

Other rules aren't tied to one language: responsible digital practices, backend, frontend, web quality and frugal use of the assistant itself. The backend rule also loads for Go and Kotlin, although neither has a rule of its own yet.

## Does Green Skill make a project compliant?

No, and no tool that only looks at code can. These frameworks also cover how useful the service is, its content and its hosting. Green Skill helps with the technical part. If you need to publish a declaration, have a person assess the whole service.
