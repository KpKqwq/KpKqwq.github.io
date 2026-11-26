---
title: Blog
permalink: /blog/
author_profile: true
---

# Blog

Notes on AI, research, and the institutions that shape knowledge.

{% for post in site.posts %}
## [{{ post.title }}]({{ post.url | relative_url }})

{{ post.date | date: '%Y-%m-%d' }} · {{ post.status | default: 'Essay' }}

{{ post.description }}
{% else %}
文章正在准备中。
{% endfor %}
