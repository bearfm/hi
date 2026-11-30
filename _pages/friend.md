---
layout: page
title: 那些还在写博客的赛博朋克们
permalink: /friend/
comments: true
image: https://cos.ezradio.net/theme/hifriend.avif?imageSlim
---

<div class="row justify-content-between">
<div class="col-md-8 pe-5">

<div class="row g-3 links-list">
  {% for link in site.data.links %}
  <div class="col-6 col-md-2">
    <a href="{{ link.url }}" target="_blank" rel="noopener noreferrer nofollow" class="link-card" title="{{ link.desc | default: link.name }}">
      <img src="{{ link.avatar }}" alt="{{ link.name }}" class="link-avatar" loading="lazy">
      <span class="link-name">{{ link.name }}</span>
    </a>
  </div>
  {% endfor %}
</div>

</div>

<div class="col-md-4">

<div class="sticky-top sticky-top-80">
<iframe id='idy_frame' height="100%" width="100%" src="https://wj.qq.com/s2/28890442/n4ra/" frameborder="0" style='min-height:650px' allowfullscreen sandbox="allow-same-origin allow-scripts allow-modals allow-downloads allow-forms allow-popups"></iframe>

</div>
</div>
</div>
