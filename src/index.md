---
title: music blog | draft730
layout: blog-base.njk
---

<div class="header-row">
  <img src="/assets/avatar.png" alt="avatar" width="75" height="75">
  <h1>draft730's music blog</h1>
</div>

_experimental music reviews and more_

<ul>
{%- for post in collections.post reversed -%}
  <li><a href="{{ post.url }}">{{ post.data.title }}</a></li>
{%- endfor -%}
</ul>

<p><a href="/feed.xml">rss feed</a></p>
