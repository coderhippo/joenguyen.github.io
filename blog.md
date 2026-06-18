---
layout: page
title: Blog
permalink: /blog/
---

### Posts

Welcome to my inner most personal thoughts! Since journaling works, might as well create a website documenting what it. Hope people can relate or understand my POV. (In works - creating a comment section :))

<style>
  .rss-subscribe { display: none !important; }
</style>

---

{% for post in site.posts %}
  ## [{{ post.title }}]({{ post.url }})
  *Last Updated: {% if post.last_updated %}{{ post.last_updated | date: "%B %d, %Y" }}{% else %}{{ post.date | date: "%B %d, %Y" }}{% endif %}*
  
  {{ post.excerpt | strip_html | truncatewords: 40 }}
  
  [👉 Read Full Entry]({{ post.url }})
  
  ---
{% endfor %}
