---
layout: page
title: Audible Ready
subtitle: Essays on solutions engineering
permalink: /audible-ready/
css: ["/assets/css/sections.css"]
cover-img: /assets/img/audible-cover.jpg
share-img: /assets/img/audible-cover.jpg
---

*Audible*, from the Latin *audire*, to hear. Solutions engineering is the job of being ready to talk: to explain, to whiteboard, to answer, at a moment's notice. A series of essays on doing that well.

{% assign essays = site.tags["audible-ready"] | sort: "date" %}
{% if essays.size == 0 %}
<p class="section-group"><em>Nothing here yet.</em></p>
{% else %}
<div class="section-group">
  <ul class="section-list">
    {% for post in essays %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <span class="section-year">{{ post.date | date: "%Y" }}</span>
    </li>
    {% endfor %}
  </ul>
</div>
{% endif %}
