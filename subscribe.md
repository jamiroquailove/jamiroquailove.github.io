---
layout: page
title: Subscribe
permalink: /subscribe/
---
{% if site.substack and site.substack != "" %}
Get new posts by email:

{% include subscribe.html class="post-subscribe" %}
{% endif %}

Or follow with RSS: [{{ '/feed.xml' | absolute_url }}]({{ '/feed.xml' | relative_url }})
