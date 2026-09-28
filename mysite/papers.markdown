---
layout: page
title: Papers
permalink: /papers/
---
<ul class="paper-list">
  {%- for paper in site.data.papers -%}
  <li>
    <span class="paper-title">{{ paper.title }}</span><br>
    {{ paper.authors | replace: "O. Tsang", "<strong>O. Tsang</strong>" }}<br>
    <em>{{ paper.venue }}</em>, {{ paper.year }}
    <span class="paper-links">
      {%- if paper.preprint %} [<a href="{{ paper.preprint }}">Pre-print</a>]{% endif -%}
      {%- if paper.paper %} [<a href="{{ paper.paper }}">Paper</a>]{% endif -%}
      {%- if paper.pdf %} [<a href="{{ paper.pdf }}">PDF</a>]{% endif -%}
      {%- if paper.doi %} [<a href="{{ paper.doi }}">DOI</a>]{% endif -%}
      {%- if paper.code %} [<a href="{{ paper.code }}">Code</a>]{% endif -%}
      {%- if paper.data %} [<a href="{{ paper.data }}">Data</a>]{% endif -%}
      {%- if paper.post %} [<a href="{{ paper.post | relative_url }}">Blog post</a>]{% endif -%}
    </span>
  </li>
  {%- endfor -%}
</ul>
