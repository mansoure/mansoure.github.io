---
title: Team
description: "Current members of the CoDS Lab at Concordia University, and alumni with their current positions in academia and industry."
heading: "Team"
lede: "The Concordia Data Systems (CoDS) Lab: four PhD students, two MSc students (one incoming) and one undergraduate researcher. Photos are on the <a href=\"https://codslab.ca/people/\">lab website</a>."
---

{%- comment %} Topic strings may end in "(co-supervised with X)"; that part is shown on its own line. {% endcomment %}

## Current members

{% assign groups = "phd|PhD students,msc|Master’s students,undergrad|Undergraduate researcher" | split: "," %}
{%- for g in groups %}
{%- assign gp = g | split: "|" %}
<h3>{{ gp[1] }}</h3>
<ul class="rows people">
{%- case gp[0] %}
{%- when "phd" %}{% assign members = site.data.team.phd %}
{%- when "msc" %}{% assign members = site.data.team.msc %}
{%- else %}{% assign members = site.data.team.undergrad %}
{%- endcase %}
{%- for m in members %}
  {%- assign tp = m.topic | split: " (co-supervised with " %}
  <li>
    <span class="name">{% if m.linkedin %}<a href="{{ m.linkedin }}">{{ m.name }}</a>{% else %}{{ m.name }}{% endif %}</span>
    <span>{{ tp[0] }}{% if tp[1] %}<span class="d">Co-supervised with {{ tp[1] | remove: ")" }}</span>{% endif %}{% if m.work != "" %}<span class="d">Work: {{ m.work }}</span>{% endif %}</span>
    <span class="r">{{ m.until }}</span>
  </li>
{%- endfor %}
</ul>
{%- endfor %}
<p class="small sub">Two PhD students and one MSc student joined in September 2026.</p>

## Former postdoctoral researcher

<ul class="rows alumni">
{%- for a in site.data.team.postdoc_alumni %}
  <li>
    <span class="name">{% if a.linkedin %}<a href="{{ a.linkedin }}">{{ a.name }}</a>{% else %}{{ a.name }}{% endif %}</span>
    <span>Postdoctoral Fellow, {{ a.years }}<span class="d">At CoDS: {{ a.work }}</span></span>
    <span class="r">{{ a.where }}</span>
  </li>
{%- endfor %}
</ul>

## Graduated PhD students

<ul class="rows alumni">
{%- for a in site.data.team.phd_alumni %}
  <li>
    <span class="name">{% if a.linkedin %}<a href="{{ a.linkedin }}">{{ a.name }}</a>{% else %}{{ a.name }}{% endif %}</span>
    <span>PhD {{ a.year }}{% if a.honour %}, {{ a.honour }}{% endif %}<span class="d">At CoDS: {{ a.work }}</span></span>
    <span class="r">{{ a.where }}</span>
  </li>
{%- endfor %}
</ul>

## Master’s and undergraduate graduates

<ul class="rows alumni">
{%- for a in site.data.team.msc_alumni %}
  <li>
    <span class="name">{% if a.linkedin %}<a href="{{ a.linkedin }}">{{ a.name }}</a>{% else %}{{ a.name }}{% endif %}</span>
    <span>{{ a.degree }}{% if a.year != "" %} {{ a.year }}{% endif %}{% if a.work != "" %}<span class="d">At CoDS: {{ a.work }}</span>{% endif %}</span>
    <span class="r">{{ a.where }}</span>
  </li>
{%- endfor %}
</ul>

## Join the lab

See [contact and recruitment](/contact/) for what the lab looks for.
