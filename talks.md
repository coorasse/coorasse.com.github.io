---
layout: page
title: Talks
permalink: /talks/
---

Here are the talks I gave at conferences and meetups.
The list comes from my [RubyEvents profile](https://www.rubyevents.org/profiles/coorasse).

{% assign talks_by_year = site.data.talks.talks | group_by_exp: "talk", "talk.date | date: '%Y'" -%}
{% for year in talks_by_year %}
## {{ year.name }}

{% for talk in year.items -%}
* [{{ talk.title }}]({{ talk.url }}), {{ talk.event }}
  {%- if talk.video_url %} · [video]({{ talk.video_url }}){% endif %}
  {%- if talk.slides_url %} · [slides]({{ talk.slides_url }}){% endif %}
{% endfor %}
{% endfor %}
