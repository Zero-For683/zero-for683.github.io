---
layout: single
permalink: /
title: Research, Projects & Writeups
description: Writeups, labs, and projects from my security work.
---

<div class="intro-note"><span class="note-label">GABRIEL BARBIR</span><p>Cybersecurity professional · OSCP · GCIH · GSEC · U.S. Navy veteran</p><p>I focus on detection engineering, incident response, and offensive security. This site collects the writeups, labs, and projects behind my résumé, and each one shows the setup, the evidence, and what I learned.</p><div class="inline-links"><a href="/about/">More about me <span aria-hidden="true">→</span></a><a href="https://www.linkedin.com/in/gabriel-barbir/">LinkedIn ↗</a><a href="https://github.com/Zero-For683">GitHub ↗</a></div></div>

## Recent writing

<div class="article-list">
{% for post in site.posts limit:6 %}
<a class="article-row" href="{{ post.url | relative_url }}"><div><span class="overline">{{ post.categories.first | replace: '-', ' ' | capitalize }}</span><h3>{{ post.title }}</h3><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%B %-d, %Y' }}</time></div><span class="row-arrow" aria-hidden="true">→</span></a>
{% endfor %}
</div>

<a class="text-link" href="/writeups/">View all writeups →</a>
