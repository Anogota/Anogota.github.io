---
layout: default
title: PortSwigger Writeups
permalink: /portswigger/
---

{% assign labs = site.data.portswigger_labs %}
{% assign solved_labs = labs | where: "solved", true %}
<section class="posts-0xdf ps-page" data-testid="portswigger-labs">
  <h2 class="posts-0xdf-heading">PortSwigger</h2>
  <div class="pwn-counter" data-testid="ps-solved-counter"><span class="pc-ps">{{ solved_labs | size }}</span> / <span class="pc-total">{{ labs | size }}</span> labs solved</div>
  <ul class="ps-labs">
    {% for lab in labs %}
    {% if lab.writeup %}{% assign lab_href = lab.writeup | relative_url %}{% else %}{% assign lab_href = lab.url %}{% endif %}
    <li class="ps-lab" data-testid="ps-lab">
      <span class="ps-level ps-level-{{ lab.level | downcase }}">{{ lab.level }}</span>
      <a class="ps-title" href="{{ lab_href }}"{% unless lab.writeup %} target="_blank" rel="noopener"{% endunless %}>{{ lab.title | markdownify | remove: '<p>' | remove: '</p>' | strip }}</a>
      {% if lab.solved %}<span class="ps-status ps-solved">&#10003; Solved</span>{% else %}<span class="ps-status ps-unsolved">Not solved</span>{% endif %}
    </li>
    {% endfor %}
  </ul>
</section>
