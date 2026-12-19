---
layout: page
title: Math Books translated into Humanspeak
permalink: /books/
---

<p class="book-directory-intro">Notes and annotations on mathematics books, organized by book and section.</p>

<div class="book-directory">
{% assign ordered_posts = site.posts | reverse %}
{% for book in site.data.books %}
  {% assign book_posts = ordered_posts | where: "book", book.id %}
  <section class="book-entry" aria-labelledby="{{ book.id | slugify }}-heading">
    <header class="book-heading">
      <h2 id="{{ book.id | slugify }}-heading">{{ book.title | escape }}</h2>
      {% if book.author %}<p class="book-author">by {{ book.author | escape }}</p>{% endif %}
    </header>

    {% assign section_series = book.sections | map: "series" %}
    {% assign listed_post_count = 0 %}
    {% for section in book.sections %}
      {% assign section_posts = book_posts | where: "series", section.series %}
      {% assign listed_post_count = listed_post_count | plus: section_posts.size %}
      {% if section_posts.size > 0 %}
    <section class="book-section" aria-labelledby="{{ book.id | slugify }}-{{ section.series | slugify }}-heading">
      <div class="section-heading">
        <h3 id="{{ book.id | slugify }}-{{ section.series | slugify }}-heading">{{ section.title | escape }}</h3>
        <span>{% if section_posts.size == 1 %}1 note{% else %}{{ section_posts.size }} notes{% endif %}</span>
      </div>
      <ol class="notes-list">
        {% for post in section_posts %}
        <li>
          <a href="{{ post.url | relative_url }}">
            <span>{{ post.title | escape }}</span>
            <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d, %Y" }}</time>
          </a>
        </li>
        {% endfor %}
      </ol>
    </section>
      {% endif %}
    {% endfor %}

    {% assign unlisted_post_count = book_posts.size | minus: listed_post_count %}
    {% if unlisted_post_count > 0 %}
      <section class="book-section" aria-labelledby="{{ book.id | slugify }}-other-notes-heading">
        <div class="section-heading">
          <h3 id="{{ book.id | slugify }}-other-notes-heading">Other notes</h3>
        </div>
        <ol class="notes-list">
          {% for post in book_posts %}
            {% unless section_series contains post.series %}
          <li>
            <a href="{{ post.url | relative_url }}">
              <span>{{ post.title | escape }}</span>
              <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d, %Y" }}</time>
            </a>
          </li>
            {% endunless %}
          {% endfor %}
        </ol>
      </section>
    {% endif %}
  </section>
{% endfor %}
</div>
