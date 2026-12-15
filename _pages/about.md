---
permalink: /
title: "Yifan Ding"
seo_title: "Yifan Ding - Homepage"
author_profile: true
sidebar_nav: true
redirect_from: 
  - /about/
  - /about.html
---

About Me
======
I am currently a visiting student at [Hong Kong University of Science and Technology](https://hkust.edu.hk/), where I am fortunate to be advised by [Prof. Yuan Xie](https://ece.hkust.edu.hk/yuanxie). I am pursuing my master's degree in Integrated Circuit Engineering at [Peking University](https://www.pku.edu.cn/) under the supervision of [Prof. Tianyu Jia](https://ic.pku.edu.cn/en/Faculty/Facultys/IntegratedCircuitDesign/Jia_Tianyu/index.htm) and [Prof. Dunshan Yu](https://ic.pku.edu.cn/en/Faculty/Facultys/IntegratedCircuitDesign/YuDunshan/index.htm). Previously, I received my bachelor's degree in Integrated Circuit Design and Integrated Systems from Hefei University of Technology.

My research mainly focuses on the intersection of computer architecture and AI systems. I am especially interested in how emerging integration technologies such as 3D stacking, chiplets, and optical interconnects can be co-designed with algorithm optimization to make large-model inference and training more efficient.

Recent News
======
<div class="news-list">
  <div class="news-item">
    <span class="news-date">12/2026</span>
    <span class="news-text">Joined the <a href="https://fact-lab.hkust.edu.hk/" target="_blank" rel="noopener">FACT-Lab</a> at HKUST as a visiting student.</span>
  </div>
  <div class="news-item">
    <span class="news-date">11/2026</span>
    <span class="news-text">One co-authored paper was accepted to <strong>DATE 2027</strong>.</span>
  </div>
  <div class="news-item">
    <span class="news-date">09/2026</span>
    <span class="news-text">One first-author paper accepted to <strong>ASP-DAC 2027</strong>.</span>
  </div>
  <div class="news-item">
    <span class="news-date">05/2026</span>
    <span class="news-text">Attended <strong>ISCAS 2026</strong>, supported by a conference sponsorship.</span>
  </div>
  <div class="news-item">
    <span class="news-date">05/2026</span>
    <span class="news-text">One first-author paper accepted to <strong>ISLPED 2026</strong>.</span>
  </div>
  <div class="news-item">
    <span class="news-date">11/2025</span>
    <span class="news-text">One co-authored paper accepted to <strong>DATE 2026</strong>.</span>
  </div>
  <div class="news-item">
    <span class="news-date">11/2025</span>
    <span class="news-text">One co-authored paper accepted to <strong>ISSCC 2026</strong> (Highlight).</span>
  </div>
  <div class="news-item">
    <span class="news-date">09/2024</span>
    <span class="news-text">Joined the <a href="https://www.tianyuj.com/index.html" target="_blank" rel="noopener">PACIFIC Lab</a> at Peking University as a master&rsquo;s student.</span>
  </div>
</div>

Research Interests
======
* **3D Integration Architecture for Emerging AI Applications**
* **Efficient AI System with Software and Hardware Co-Optimization**
* **Silicon-Proven AI Accelerator Chip Design**

Education
======
<div class="education-list">
  <div class="education-item">
    <div class="education-degree"><strong>M.S. in Integrated Circuit Engineering</strong></div>
    <div class="education-school">Peking University, Beijing, China<span class="education-date">Sep. 2024 &ndash; Jun. 2027 (expected)</span></div>
    <div class="education-detail">Advisors: Prof. Tianyu Jia, Prof. Dunshan Yu</div>
  </div>
  <div class="education-item">
    <div class="education-degree"><strong>B.S. in Integrated Circuit Design and Integrated Systems</strong></div>
    <div class="education-school">Hefei University of Technology, Hefei, China<span class="education-date">Sep. 2019 &ndash; Jun. 2023</span></div>
  </div>
</div>

Experience
======
<div class="experience-list">
  <div class="experience-item">
    <div class="experience-role"><strong>Student Researcher, Huawei &amp; Peking University</strong></div>
    <div class="experience-org">Industry&ndash;Academia Collaborative Project<span class="experience-date">Nov. 2025 &ndash; Feb. 2026</span></div>
    <div class="experience-detail">Helped build a cycle-level simulator for a custom tensor streaming processor as part of an exploratory research project.</div>
  </div>
</div>

Publications
======
<div class="publication-list">
{% for post in site.publications reversed %}
  <div class="publication-item">
    <div class="publication-title">{% if post.paperurl %}<a href="{{ post.paperurl }}" target="_blank" rel="noopener">{{ post.title }}</a>{% else %}{{ post.title }}{% endif %}</div>
    <div class="publication-authors">{{ post.authors }}{% if post.author_note %} <span class="publication-note">{{ post.author_note }}</span>{% endif %}</div>
    <div class="publication-venue">{{ post.venue }}{% if post.venue_short %} (<span class="publication-venue-short">{{ post.venue_short }}</span>){% endif %}, {% if post.year %}{{ post.year }}{% else %}{{ post.date | date: "%b. %Y" }}{% endif %}.{% if post.note %} <span class="publication-badge">{{ post.note }}</span>{% endif %}</div>
  </div>
{% endfor %}
</div>

# Selected Honors and Awards {#honors-and-awards}

{% comment %}
Hidden for now:
* Science and Technology Activity Award, Hefei University of Technology
{% endcomment %}* Merit Student, Peking University
* “Baicheng Baima” Scholarship, Peking University
* Community Service Award, Peking University
* Distinguished Trainee, "1000+" Talent Development Program for Outstanding Graduate Students, Peking University
* Honorable Mention, National Finals, The 6th National College Student Integrated Circuit Innovation and Entrepreneurship Competition, Ministry of Industry and Information Technology
* Honorable Mention, National Finals, National College Student FPGA Innovation Design Competition, Chinese Institute of Electronics

Gallery
======
{% for entry in site.data.gallery %}
<div class="gallery-entry">
  <div class="gallery-entry-title">{{ entry.title }}</div>
  <div class="gallery-grid">
  {% for photo in entry.images %}
    <figure class="gallery-item">
      <img src="{{ photo.image | prepend: '/images/gallery/' | relative_url }}" alt="{{ photo.alt }}" loading="lazy">
    </figure>
  {% endfor %}
  </div>
  {% if entry.description %}<div class="gallery-entry-desc">{{ entry.description | markdownify }}{% if entry.note %}<p class="gallery-entry-note">{{ entry.note }}</p>{% endif %}</div>{% endif %}
</div>
{% endfor %}
