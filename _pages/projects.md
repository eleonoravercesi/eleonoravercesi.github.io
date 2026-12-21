---
layout: page
title: Ongoing Projects
permalink: /projects/
description:
nav: true
nav_order: 4
---

<style>
  .projects-intro {
    margin-bottom: 2rem;
  }
  .project-entry {
    border-left: 3px solid var(--global-theme-color);
    padding: 0.25rem 0 0.25rem 1.25rem;
    margin-bottom: 2rem;
  }
  .project-entry h3 {
    font-size: 1.25rem;
    font-weight: bold;
    margin: 0 0 0.25rem 0;
  }
  .project-entry .project-collab {
    font-style: italic;
    color: var(--global-text-color-light);
    margin-bottom: 0.5rem;
  }
  .project-entry .project-body p:last-child {
    margin-bottom: 0;
  }
</style>

<p class="projects-intro">
These are the projects I am currently working on. I love collaborating with peers: if you are interested in any of
these topics, or would like to start something new together, feel free to
<a href="mailto:{{ site.email }}">get in touch</a>!
</p>

<div class="projects">
{%- assign sorted_projects = site.projects | sort: "importance" -%}
{%- for project in sorted_projects %}
  <div class="project-entry">
    <h3>{{ project.title }}</h3>
    {%- if project.description and project.description != "" %}
    <div class="project-collab">{{ project.description }}</div>
    {%- endif %}
    <div class="project-body">{{ project.content | markdownify }}</div>
  </div>
{%- endfor %}
</div>
