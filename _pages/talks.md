---
title: "Talks"
layout: gridlay
sitemap: false
permalink: /talks/
toc:
  - title: Personal Talks in Conferences
    id: personal
  - title: Invited Talks / Seminars
    id: invited
---

{% assign conf_talk_count = site.data.conference_talks | size %}
{% assign invited_talk_count = site.data.invited_talks | size %}
{% assign talk_count = conf_talk_count | plus: invited_talk_count %}

<h1>Talks</h1>

<p class="lead">
  {{ talk_count }} talks &mdash;
  {{ conf_talk_count }} personal talk{% if conf_talk_count != 1 %}s{% endif %} in conferences and
  {{ invited_talk_count }} invited talk{% if invited_talk_count != 1 %}s{% endif %} &amp; seminars.
  See where these talks took me on the <a href="{{ site.baseurl }}/travel-map/">travel map</a>.
</p>

{% include toc.html %}

{% if site.data.conference_talks %}
<h2 class="section-heading" id="personal">Personal Talks in Conferences</h2>

<ul class="stack-list">
{% for talk in site.data.conference_talks %}
<li><strong>{{ talk.title }}</strong><br/><em>{{ talk.authors }}</em><br/>{{ talk.conf }} ({{ talk.year }})</li>
{% endfor %}
</ul>
{% endif %}

{% if site.data.invited_talks %}
<h2 class="section-heading" id="invited">Invited Talks &amp; Seminars</h2>

<ul class="stack-list">
{% for talk in site.data.invited_talks %}
<li>{{ talk.name }}</li>
{% endfor %}
</ul>
{% endif %}
