---
layout: page
title: Team
permalink: /team/
---

<style>
    .member-tags { margin: 0.25rem 0 0.75rem; }
    .member-tag {
        display: inline-block;
        font-size: 0.8rem;
        border: 1px solid;
        padding: 0 0.4rem;
        margin: 0.2rem 0.3rem 0 0;
        text-decoration: none;
        color: inherit;
    }
    .member-tag:hover { text-decoration: underline; }
</style>

{% assign sorted_team = site.team | sort: "order" %}
{% for member in sorted_team %}
## {{ member.name }}

*{{ member.role }}*

{% if member.tags %}<div class="member-tags">{% for t in member.tags %}<a class="member-tag" href="{{ '/research/' | relative_url }}#tag={{ t | uri_escape }}">{{ t }}</a>{% endfor %}</div>{% endif %}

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
