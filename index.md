---
layout: page
title: Bruce Ng's software development blog
permalink: /
---

An archive of solutions of programming problems I have faced in my career, migrated from WordPress.

{% assign posts = site.pages | where_exp: "page", "page.path contains 'posts/'" | sort: "date" | reverse %}{% assign cur_year = "" %}{% for p in posts %}{% assign year = p.date | slice: 0, 4 %}{% if year != cur_year %}## {{ year }}
{% assign cur_year = year %}{% endif %}- [{{ p.title }}]({{ p.url | relative_url }})
{% endfor %}
