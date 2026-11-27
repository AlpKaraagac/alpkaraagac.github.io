---
layout: portfolio
title: Writing archive
permalink: /year-archive/
---
<header class="page-intro"><h1>Writing archive</h1><p>Earlier project notes. Current articles are collected under <a href="{{ '/research/' | relative_url }}">Research</a> and <a href="{{ '/projects/' | relative_url }}">Projects</a>.</p></header>
<ul class="archive-list">{% for post in site.posts %}<li><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%B %Y' }}</time><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>{% endfor %}</ul>
