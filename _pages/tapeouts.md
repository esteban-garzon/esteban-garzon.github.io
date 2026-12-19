---
title: "Tapeouts"
layout: gridlay
sitemap: false
permalink: /tapeouts/
---


<h1>Tapeouts</h1>

<p class="lead">Fabricated test chips and prototypes I have guided and/or contributed to.</p>

{% comment %} Cards come from _data/tapeouts.yml (also used by the CV). {% endcomment %}
{% for tapeout in site.data.tapeouts %}
{% include tapeout-card.html tapeout=tapeout %}
{% endfor %}
