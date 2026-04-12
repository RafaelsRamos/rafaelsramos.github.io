---
layout: page
title: About
permalink: /about/
weight: 3
---

# **About Me**

{% assign career_start = 2017 %}
{% assign current_year = 'now' | date: '%Y' | plus: 0 %}
{% assign years_of_experience = current_year | minus: career_start %}

##### Hi I am **{{ site.author.name }}** :wave:<br>
Android Engineer with more than {{ years_of_experience }} years of experience in Android Development.<br>
I love helping others and keeping up to speed on new developments in the industry.<br>
I have a track record of creating tools to help teams improve both their efficiency and output quality.<br>
I love traveling ✈️, exploring new cultures, eating good food, and staying active through sports like Padel and Tennis 🎾

<div class="row">
{% include about/skills.html title="Programming Expertise" source=site.data.programming-skills %}
{% include about/skills.html title="Professional Competencies" source=site.data.other-skills %}
</div>

<div class="row">
{% include about/timeline.html %}
</div>
