---
layout: home
permalink: /
excerpt: "Xiangtao Meng, Ph.D. student at Shandong University. Research on AI security and safety, language models, autonomous agents, and deepfake forensics."
redirect_from:
  - /about/
  - /about.html
  - /mengxiangtao.github.io/about/
  - /mengxiangtao.github.io/about.html
---

{% assign guo = "https://scholar.google.com/citations?user=zsoQa0cAAAAJ&hl=en" %}
{% assign usenix = "https://www.usenix.org/conference/usenixsecurity27" %}
<div class="intro">
  <p>I am a Ph.D. student at Shandong University, advised by <a href="{{ guo | escape }}">Prof. Shanqing Guo</a> and <a href="https://www.ias.tsinghua.edu.cn/en/info/1059/1173.htm">Prof. Xiaoyun Wang</a> and co-advised by <a href="https://zhenglisec.github.io/">Prof. Zheng Li</a>.</p>
  <p>I study <strong>AI security and safety</strong>, especially how LLM defenses interact and how feedback shapes agent planning. I also work on safe image generation and deepfake forensics.</p>
</div>

<section id="news">
  <h2>News</h2>
  <ul>
    <li><time datetime="2026-12">Dec 2026</time><span><a href="#triagefuzz">TriageFuzz</a> and <a href="#initanchor">InitAnchor</a> accepted to USENIX Security 2027 (Cycle&nbsp;1).</span></li>
    <li><time datetime="2026-12">Dec 2026</time><span><a href="#defenses-at-odds">Defenses at Odds</a> accepted to ICLR 2027.</span></li>
    <li><time datetime="2026-08">Aug 2026</time><span>I will serve on the <a href="{{ usenix }}">USENIX Security 2027</a> Program Committee.</span></li>
    <li><time datetime="2026-04">Apr 2026</time><span><a href="#safepatch">SafePatch</a> accepted to Findings of ACL 2026.</span></li>
  </ul>
  <details>
    <summary>Earlier news</summary>
    <ul>
      <li><time datetime="2025-11">Nov 2025</time><span><a href="https://wap.mittrchina.com/news/detail/15426">MIT Technology Review China</a> featured our work on text-to-image safety.</span></li>
      <li><time datetime="2025-09">Sep 2025</time><span><a href="#errortrace">ErrorTrace</a> accepted as a spotlight paper at NeurIPS 2025.</span></li>
      <li><time datetime="2025-09">Sep 2025</time><span>Launched a joint project with Topsec on LLM security testing and risk assessment.</span></li>
      <li><time datetime="2025-08">Aug 2025</time><span><a href="#dcmi">DCMI</a> accepted to ACM CCS 2025.</span></li>
      <li><time datetime="2025-03">Mar 2025</time><span><a href="#fuzz-testing">Fuzz-testing Meets LLM-based Agents</a> accepted to IEEE S&amp;P 2025.</span></li>
      <li><time datetime="2024-11">Nov 2024</time><span>Received the Outstanding Master's Thesis Award for research on robust deepfake detection.</span></li>
    </ul>
  </details>
</section>

<section id="publications">
  <div class="section-heading">
    <h2>Publications</h2>
    <p class="legend">* Equal contribution <span>✉ Corresponding author</span></p>
  </div>
  {% assign groups = "papers,preprints" | split: "," %}
  {% capture author_name %}<strong>{{ site.author.name | escape }}</strong>{% endcapture %}
  {% for year in site.data.publications %}
  <h3 id="year-{{ year.year }}">{{ year.year }}</h3>
  {% for group in groups %}
    {% if group == "preprints" and year.preprints %}<h4>Preprints</h4>{% endif %}
    {% for paper in year[group] %}
    <article class="{{ group }}"{% if paper.id %} id="{{ paper.id }}"{% endif %}>
      {% if paper.image %}
      <img src="{{ paper.image | relative_url }}" alt="{{ paper.alt | escape }}" loading="lazy" decoding="async">
      {% endif %}
      <div>
        <a class="paper-title" href="{{ paper.url }}">{{ paper.title | escape }}</a>
        <p class="authors">{{ paper.authors | escape | replace: site.author.name, author_name | replace: "*", "<sup>*</sup>" | replace: "✉", "<sup>✉</sup>" }}</p>
        <p class="resources">
          {% if paper.venue %}<strong>{{ paper.venue | escape }}</strong>{% else %}arXiv{% endif %}
          {% if paper.url contains "arxiv.org/abs/" %}<a href="{{ paper.url | replace: '/abs/', '/pdf/' }}" aria-label="PDF of {{ paper.title | escape }}">PDF</a>{% endif %}
          {% if paper.code %}<a href="{{ paper.code }}">Code</a>{% endif %}
        </p>
      </div>
    </article>
    {% endfor %}
  {% endfor %}
  {% endfor %}
</section>

<section id="education">
  <h2>Education</h2>
  <dl>
    <dt>Sep 2023 – Present</dt>
    <dd>Ph.D. student, School of Cyber Science and Technology, Shandong University, Qingdao, China</dd>
    <dt>Sep 2020 – Jun 2023</dt>
    <dd>Master’s degree, Shandong University<br>
      Advisor · <a href="{{ guo | escape }}">Prof. Shanqing Guo</a>
      <p id="honors-and-awards">Outstanding Master’s Thesis Award for robust deepfake detection (Nov&nbsp;2024)</p>
    </dd>
  </dl>
</section>

<section id="academic-services">
  <h2>Academic Services</h2>
  <dl>
    <dt>Program Committee</dt>
    <dd><a href="{{ usenix }}">USENIX Security 2027</a></dd>
    <dt>Conference Reviewer</dt>
    <dd>ICLR 2027, WWW 2027, CVPR 2027</dd>
    <dt>Journal Reviewer</dt>
    <dd>IEEE Transactions on Information Forensics and Security (TIFS), 2025</dd>
  </dl>
</section>
