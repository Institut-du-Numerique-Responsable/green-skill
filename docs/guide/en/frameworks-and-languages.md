---
layout: guide
lang: en
ref: frameworks
order: 8
section: users
nav: "Frameworks and languages"
title: "RGESN, GR491, Opquast and RGAA in your AI assistant"
description: "The four frameworks Green Skill turns into rules, how much of each it covers, and its 13 languages, from SQL and JavaScript to Rust and C++."
---

Green Skill turns four French frameworks, RGESN, GR491, Opquast and RGAA, into instructions for AI assistants. Its rules cover 13 languages.

## The frameworks

| Framework | Publisher | What the repository holds |
| --------- | --------- | ------------------------- |
| [RGESN 2024](https://ecoresponsable.numerique.gouv.fr/publications/referentiel-general-ecoconception/), eco-design | Arcep and Arcom, with ADEME | The [78 criteria](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/referentiels/rgesn.md), by identifier and title |
| [GR491](https://gr491.isit-europe.org/), responsible design | Institut du Numérique Responsable | [47 recommendations out of 61](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/referentiels/gr491.md) |
| [Opquast](https://checklists.opquast.com/fr/qualite-numerique/), web quality | Opquast | [35 rules](https://github.com/Institut-du-Numerique-Responsable/green-skill/blob/main/referentiels/opquast-ecoconception.md) linked to eco-design |
| [RGAA 4](https://accessibilite.numerique.gouv.fr/), accessibility | French State | No extract. The `accessibilite-check` agent refers to it |

GR491 also has the Strategy and Specifications families. The repository leaves them out: you handle them when you frame the project.

## Read an identifier

| Example | Source |
| ------- | ------ |
| `RGESN 4.2` | Criterion 2 of RGESN theme 4 |
| `GR491_Backend_1` | Recommendation 1 of the Backend family |
| `Opquast n°124` | Rule 124 of the Opquast checklist |

The repository CI checks that the RGESN, GR491 and Opquast identifiers cited by the rules exist. It cannot check the ones your assistant writes.

## The languages

| Family | Languages |
| ------ | --------- |
| Web | HTML, CSS, JavaScript, TypeScript |
| Data | SQL, with PL/SQL |
| Applications | Java, C#, Python, PHP, Ruby |
| Systems | Rust, C, C++ |

General rules come on top: responsible digital practices, backend, frontend, web quality and lean use of the assistant. The backend rule also applies to Go and Kotlin files, with no rule specific to those languages.

## Am I compliant?

Green Skill does not grant compliance. The frameworks also cover your needs, your content and your hosting. For a declaration, have a person assess the whole service.
