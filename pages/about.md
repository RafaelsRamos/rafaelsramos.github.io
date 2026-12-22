---
layout: page
title: About
permalink: /about/
weight: 3
---

# **About Me**

{% assign career_start = 2020 %}
{% assign current_year = 'now' | date: '%Y' | plus: 0 %}
{% assign current_month = 'now' | date: '%m' | plus: 0 %}
{% assign years_of_experience = current_year | minus: career_start %}
{% if current_month >= 10 %}
{% assign years_of_experience = years_of_experience | plus: 1 | prepend: 'nearly ' %}
{% else %}
{% assign years_of_experience = years_of_experience | prepend: 'over ' %}
{% endif %}

##### Hi I am **{{ site.author.name }}**<br>
Senior Android Engineer based in Lisbon, with {{ years_of_experience }} years of experience building mobile apps for banking, fintech and retail, from Millennium BCP and ActivoBank to Farfetch, and now POS payment terminals for Payzone.<br>
I work mainly with Kotlin, Jetpack Compose and Kotlin Multiplatform, building shared code and UI with Compose Multiplatform for both Android and iOS.<br>
I care about clean architecture, solid testing and code quality, and I'm comfortable with REST and GraphQL integrations.<br>
I enjoy mentoring other engineers and working closely with product, design and other teams to turn ideas into reliable products.<br>
Outside work, you'll find me traveling ✈️, playing padel 🎾 and football, running or hiking, listening to a good audiobook, or contributing to open-source projects with friends.

## How I work with AI

I use AI agents, such as Claude Code, as part of my daily work:

- **Ticket refinement** - Clarifying requirements and acceptance criteria before development starts
- **Development** - Planning and implementing features
- **Code review** - Getting a second look at code changes

I combine agents in workflows with deterministic tools, such as unit tests, Detekt and Maestro UI tests, so that code quality and acceptance criteria are verified and not left to AI alone.<br>
You can read more about it on my [Payzone project page](/projects/payzone-project).

<br>

<div class="row">
{% include about/skills.html title="Programming Expertise" source=site.data.programming-skills %}
{% include about/skills.html title="Professional Competencies" source=site.data.other-skills %}
</div>

<div class="row">
{% include about/timeline.html %}
</div>

## Languages

- **Portuguese** - Native or bilingual
- **English** - Native or bilingual
- **Italian** - Professional working proficiency

## Volunteering

- **Tech Infrastructure Volunteer, [EMPOWER JRC](https://www.empowerjrc.eu/)** (December 2023 - present) - Contributing my skills as a software engineer to help the organization navigate digital services.
- **Volunteer food gatherer, CASA - Centro de Apoio ao Sem Abrigo** (May 2014 - June 2014)
