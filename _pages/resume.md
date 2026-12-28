---
title: "Resume"
permalink: /resume/
layout: default
---
<div class="doc resume">
  <div class="title-row">
    <h1>Resume</h1>
    <a class="btn" href="{{ '/assets/files/Resume_Shailesh.pdf' | relative_url }}">Open PDF</a>
  </div>

  <h2>Experience</h2>
  {% assign jobs = site.experience | sort: "weight" %}
  {% include resume-rows.html items=jobs %}

  <h2>Research</h2>
  {% include resume-rows.html items=site.data.resume.research %}

  <h2>Publications</h2>
  <ul class="rows">
    {% for p in site.data.publications %}
    <li><div><a class="title" href="{{ p.page | relative_url }}">{{ p.title }}</a>
      <p>{{ p.authors | replace: "Shailesh Sridhar", "<b>Shailesh Sridhar</b>" }}</p>
      <p>{{ p.venue }}</p></div></li>
    {% endfor %}
  </ul>

  <h2>Skills</h2>
  <ul class="rows tight skills">
    {% for s in site.data.resume.skills %}<li><span class="when">{{ s.name }}</span><div>{{ s.items }}</div></li>{% endfor %}
  </ul>

  <h2>Education</h2>
  {% include resume-rows.html items=site.data.resume.education %}
</div>
