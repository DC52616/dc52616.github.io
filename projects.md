---
layout: default
title: Projects
permalink: /projects/
---

<div class="projects-showcase">
  <div class="container">
    <div class="section-header">
      <h2>All Projects</h2>
      <p class="section-subtitle">Research, startup, coursework, and personal builds</p>
    </div>

    <div class="projects-grid-featured">
      {% assign all_projects = site.projects | sort: "date" | reverse %}
      {% for project in all_projects %}
        <div class="project-card-featured">
          <div class="project-media">
            {% if project.featured_image %}
              <img src="{{ project.featured_image | relative_url }}" alt="{{ project.title }}" class="project-image">
            {% else %}
              <div class="project-placeholder-small"><i class="fas fa-robot"></i></div>
            {% endif %}
            <div class="project-overlay">
              <a href="{{ project.url | relative_url }}" class="project-link-overlay"><i class="fas fa-arrow-right"></i></a>
            </div>
          </div>
          <div class="project-info-featured">
            <div class="project-categories-small">
              {% for category in project.categories limit:2 %}
                <span class="category-tag-small">{{ category }}</span>
              {% endfor %}
            </div>
            <h3 class="project-title-featured"><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h3>
            <p class="project-excerpt-small">{{ project.description | truncate: 110 }}</p>
          </div>
        </div>
      {% endfor %}
    </div>
  </div>
</div>
