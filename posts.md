---
layout: default
title: Posts
---

<h1>All Posts</h1>

<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ site.github.url }}{{ post.url }}">{{ post.title }}</a>
      <span>— {{ post.date | date: "%B %d, %Y" }}</span>
    </li>
  {% endfor %}
</ul>
