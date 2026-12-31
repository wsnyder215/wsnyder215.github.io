---
layout: page
permalink: /repositories/
title: repositories
nav: true
nav_order: 4
---

{% if site.data.repositories.github_users %}

## GitHub users

<ul class="list-unstyled">
  {% for user in site.data.repositories.github_users %}
    <li><a href="https://github.com/{{ user }}"><i class="fa-brands fa-github" aria-hidden="true"></i> {{ user }}</a></li>
  {% endfor %}
</ul>
{% endif %}

{% if site.data.repositories.github_repos %}

## GitHub repositories

<ul class="list-unstyled">
  {% for repo in site.data.repositories.github_repos %}
    <li class="mb-2"><a href="https://github.com/{{ repo }}"><i class="fa-solid fa-book" aria-hidden="true"></i> {{ repo }}</a></li>
  {% endfor %}
</ul>
{% endif %}
