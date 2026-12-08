---
layout: page
title: Team
permalink: /team/
---

*The AI Safety & Interpretability Lab is currently being established. This page will be updated as soon as new members join.*

{% assign sorted_team = site.team | sort: "order" %}
{% for member in sorted_team %}
## {{ member.name }}

*{{ member.role }}*

{{ member.content }}

{% assign links = "" | split: "" %}
{% if member.email %}{% capture l %}[Email](mailto:{{ member.email }}){% endcapture %}{% assign links = links | push: l %}{% endif %}
{% if member.website %}{% capture l %}[Website]({{ member.website }}){% endcapture %}{% assign links = links | push: l %}{% endif %}
{% if member.github %}{% capture l %}[GitHub]({{ member.github }}){% endcapture %}{% assign links = links | push: l %}{% endif %}
{% if member.scholar %}{% capture l %}[Google Scholar]({{ member.scholar }}){% endcapture %}{% assign links = links | push: l %}{% endif %}
{% if member.linkedin %}{% capture l %}[LinkedIn]({{ member.linkedin }}){% endcapture %}{% assign links = links | push: l %}{% endif %}
{% if links.size > 0 %}
{{ links | join: " &#124; " }}
{% endif %}

{% endfor %}
