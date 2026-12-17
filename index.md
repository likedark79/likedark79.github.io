---
layout: page
title: "최신 글"
---

<ul class="post-list">
  {%- assign date_format = site.minima.date_format | default: "%Y년 %-m월 %-d일" -%}
  {%- for post in site.posts -%}
  <li>
    <span class="post-meta">{{ post.date | date: date_format }}</span>
    <h3>
      <a class="post-link" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
    </h3>
    {%- if site.show_excerpts -%}
      {{ post.excerpt }}
    {%- endif -%}
  </li>
  {%- endfor -%}
</ul>
