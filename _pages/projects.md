---
layout: page
permalink: /projects/
title: Projects
description: Selected open-source projects.
nav: true
nav_order: 2
---

{% assign github_url = site.github_username | prepend: 'https://github.com/' %}

<div class="row row-cols-1 row-cols-md-2">
  {% for repo in site.data.repositories.github_repos %}
    <div class="col mb-3">
      <div class="card h-100">
        <div class="card-body">
          <h2 class="h5 card-title">
            <a href="{{ github_url }}/{{ repo.name }}">{{ repo.name }}</a>
          </h2>
          <p class="card-text">{{ repo.description }}</p>
          <p class="card-text"><small class="text-muted">{{ repo.language }}</small></p>
        </div>
      </div>
    </div>
  {% endfor %}
</div>

[View all repositories on GitHub]({{ github_url }}?tab=repositories)
