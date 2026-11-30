---
title: Browse By
layout: page
permalink: /word-cloud.html
---

Use this word cloud visualization to browse the coins by creator, subjects, military rank, shape, and language. The terms' size is determined by frequency. Each term is a link that will execute a search.

<style>
  .browse-by-category { scroll-margin-top: 6rem; }
</style>

<section id="creator" class="browse-by-category mb-5" aria-labelledby="creator-heading">
<h2 id="creator-heading">Creator</h2>
{% include feature/cloud.html fields="creator" min=1 button="outline-primary" %}
</section>

<section id="subjects" class="browse-by-category mb-5" aria-labelledby="subjects-heading">
<h2 id="subjects-heading">Subjects</h2>
{% include feature/cloud.html fields="subject" min=1 button="outline-primary" %}
</section>

<section id="rank" class="browse-by-category mb-5" aria-labelledby="rank-heading">
<h2 id="rank-heading">Military Rank</h2>
{% include feature/cloud.html fields="rank" min=1 button="outline-primary" %}
</section>

<section id="shape" class="browse-by-category mb-5" aria-labelledby="shape-heading">
<h2 id="shape-heading">Shape</h2>
{% include feature/cloud.html fields="shape" min=1 button="outline-primary" %}
</section>

<section id="language" class="browse-by-category mb-5" aria-labelledby="language-heading">
<h2 id="language-heading">Language</h2>
{% include feature/cloud.html fields="language" min=1 button="outline-primary" %}
</section>
