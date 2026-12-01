---
layout: academic
permalink: /
title: Speech and phonetics
description: Yiming Wang studies speech perception, Mandarin tones and speech representations at the University of Science and Technology of China.
redirect_from:
  - /about/
  - /about.html
---

<section class="hero" aria-labelledby="name">
  <div class="shell hero-inner">
    <div class="introduction">
      <p class="affiliation">University of Science and Technology of China</p>
      <h1 id="name">Yiming Wang <span lang="zh-Hans">王一鸣</span></h1>
      <p class="position">Graduate student, School of Information Science and Technology</p>
      <p class="research-intro">I study how people and speech models perceive Mandarin tones. My research connects acoustic analysis with EEG, and I build tools that align speech recordings with incomplete transcripts.</p>
      <div class="profile-links">
        <a class="contact-link" href="mailto:{{ site.author.email }}">Email me</a>
        <a href="{{ site.author.googlescholar }}">Google Scholar</a>
        <a href="{{ site.author.openreview }}">OpenReview</a>
        <a href="https://github.com/{{ site.author.github }}">GitHub</a>
      </div>
    </div>
    <div class="profile-plate">
      <img class="portrait" src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="Yiming Wang" width="500" height="500" fetchpriority="high">
      <figure class="tone-figure">
        <figcaption>Mandarin citation tones</figcaption>
        <img src="{{ '/images/mandarin-tones.png' | relative_url }}" width="840" height="114" alt="Schematic pitch contours: high and level for mā, rising for má, dipping for mǎ, and falling for mà.">
        <div class="tone-labels" aria-hidden="true"><span>mā</span><span>má</span><span>mǎ</span><span>mà</span></div>
      </figure>
    </div>
  </div>
</section>
<section class="shell home-publications" aria-labelledby="publications">
  <h2 id="publications">Selected publications</h2>
  {% include publication-list.html %}
</section>
