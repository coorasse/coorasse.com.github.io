---
layout: page
title: Projects
permalink: /projects/
projects:
  - id: gitto
    name: gitto
    url: https://gitto.app
    image: /assets/projects/gitto.webp
    description: >-
      A fast and friendly git client for macOS and Linux, written in Rust.
      It also opens repositories on other machines over SSH.
  - id: kidsos
    name: KidsOS
    url: https://github.com/coorasse/onionKidsOS
    image: /assets/kidsos/kid-ui.png
    description: >-
      I turned a Miyoo Mini Plus into a console a small kid can use alone: turn it on, pick a game, play. Nothing else.
  - id: bootstrap_as_a_service
    name: Bootstrap as a Service
    url: /bootstrap_as_a_service/
    description: >-
      A way to use Bootstrap in a Rails app without nodejs and without compiling SCSS files.
  - id: agreeder
    name: Agreeder
    url: /agreeder/
    image: /assets/projects/agreeder.png
    description: >-
      A voting platform that uses the Schulze Method to aggregate the votes and show the results in a user-friendly way.
---

Here are some of the projects I built in my free time.

{% for project in page.projects %}
## [{{ project.name }}]({{ project.url }})

{{ project.description }}

{% if project.image -%}
<a href="{{ project.url }}"><img src="{{ project.image }}" alt="{{ project.name }}" width="480" loading="lazy"></a>
{%- endif %}

{% assign related = site.posts | where: "project", project.id -%}
{% if related.size > 0 -%}
Related articles:

{% for post in related -%}
* [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}
{%- endif %}
{% endfor %}
