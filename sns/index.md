---
layout: page
title: SNSリンク集
description: 労働衛生×AIラボのYouTube・X・note公式アカウントと、最近の解説動画・学習記事へのリンクをまとめています。
lead: 動画で学ぶならYouTube、図解や練習問題を読むならnote。更新のお知らせはXで確認できます。
permalink: /sns-links/
---

{% assign recent_media = site.data.content_library | sort: "published_at" | reverse %}
<div class="sns-collection">
  <section aria-labelledby="social-accounts">
    <h2 id="social-accounts">公式アカウント</h2>
    <div class="sns-links">
      {% for link in site.data.home.sns %}
      <a href="{{ link.url }}" target="_blank" rel="noopener noreferrer" class="sns-link-card">
        <span class="sns-icon" aria-hidden="true">{{ link.icon }}</span>
        <div><strong>{{ link.title }}</strong><p>{{ link.description }}</p></div>
        <span>{{ link.action }}<span class="sr-only">（外部サイト）</span></span>
      </a>
      {% endfor %}
    </div>
  </section>

  <section aria-labelledby="recent-social-media">
    <h2 id="recent-social-media">最近の動画・note記事</h2>
    <div class="library-grid">
      {% assign shown_media = 0 %}
      {% for item in recent_media %}
        {% if item.youtube_id or item.note.url %}
          {% include content-library-card.html item=item %}
          {% assign shown_media = shown_media | plus: 1 %}
          {% if shown_media == 2 %}{% break %}{% endif %}
        {% endif %}
      {% endfor %}
    </div>
    <p><a class="btn-step" href="{{ '/videos/' | relative_url }}">動画・記事を分野や媒体から探す</a></p>
  </section>

  <section aria-labelledby="site-inquiries">
    <h2 id="site-inquiries">サイトへのお問い合わせ</h2>
    <p>記事の誤りや取り上げてほしいテーマは、<a href="{{ '/contact/' | relative_url }}">お問い合わせページ</a>または<a href="{{ site.community.issues_url }}" target="_blank" rel="noopener noreferrer">GitHub Issues<span class="sr-only">（外部サイト）</span></a>へお寄せください。</p>
  </section>
</div>
