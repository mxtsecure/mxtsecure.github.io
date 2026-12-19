---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Exploring secure and trustworthy AI, from deepfake detection to robust large language models.

Based in Qingdao, China. I am a Ph.D. student at the School of Cyber Science and Technology, Shandong University.

**Research Interests:**
- **Trustworthy Machine Learning**: Researching safety, robustness, and privacy across generative models and LLM agents.
- **Deepfake Forensics**: Building attacks and defenses for facial forgery detection in practical pipelines.
- **Secure LLM Systems**: Designing evaluation frameworks that expose risk interactions and support safer deployments.


<span class='anchor' id='education'></span>

# 📖 Education
- *2023.09 - Present*, Ph.D. Student, School of Cyber Science and Technology, Shandong University, Qingdao, China.  
  - Advisors: [**Shanqing Guo**](https://scholar.google.com/citations?user=zsoQa0cAAAAJ&hl=en) and [**Xiaoyun Wang**](https://www.ias.tsinghua.edu.cn/en/info/1059/1173.htm)
  - Co-advisor: [**Zheng Li**](https://zhenglisec.github.io/)
- *2020.09 - 2023.06*, Master's Degree, Shandong University (Thesis on robustness research for deepfake detection).  
  - Advisor: [**Shanqing Guo**](https://scholar.google.com/citations?user=zsoQa0cAAAAJ&hl=en)


<span class='anchor' id='news'></span>

# 🔥 News

<div class="news-list" aria-label="Latest news">
  <div class="news-item">
    <time class="news-date" datetime="2026-12">2026.12</time>
    <div class="news-content"><span class="news-tag news-tag--publication">Publication</span><strong>Not All Tokens Are Created Equal</strong> and <strong>Understanding and Exploiting Initialization Anchoring Weakness</strong> were accepted to USENIX Security 2027 (Cycle 1).</div>
  </div>
  <div class="news-item">
    <time class="news-date" datetime="2026-12">2026.12</time>
    <div class="news-content"><span class="news-tag news-tag--publication">Publication</span><strong>Defenses at Odds</strong> was accepted to ICLR 2027 (Cycle 1).</div>
  </div>
  <div class="news-item news-item--featured">
    <time class="news-date" datetime="2026-08">2026.08</time>
    <div class="news-content"><span class="news-tag news-tag--service">Service</span>I will serve on the Program Committee for <a href="https://www.usenix.org/conference/usenixsecurity27"><strong>USENIX Security '27</strong></a>.</div>
  </div>
  <div class="news-item">
    <time class="news-date" datetime="2026-04">2026.04</time>
    <div class="news-content"><span class="news-tag news-tag--publication">Publication</span>Our paper <strong>Beyond the Safety Tax</strong> was accepted to the Findings of ACL 2026.</div>
  </div>
  <div class="news-item">
    <time class="news-date" datetime="2025-11">2025.11</time>
    <div class="news-content"><span class="news-tag news-tag--media">Media</span><a href="https://wap.mittrchina.com/news/detail/15426"><strong>MIT Technology Review China</strong></a> featured our text-to-image safety defense study.</div>
  </div>
  <div class="news-item">
    <time class="news-date" datetime="2025-09">2025.09</time>
    <div class="news-content"><span class="news-tag news-tag--publication">Publication</span><strong>ErrorTrace</strong> was accepted to NeurIPS 2025 as a spotlight paper.</div>
  </div>
  <div class="news-item">
    <time class="news-date" datetime="2025-09">2025.09</time>
    <div class="news-content"><span class="news-tag news-tag--collaboration">Collaboration</span>Launched a joint project with Topsec on LLM security testing and risk assessment.</div>
  </div>
  <div class="news-item">
    <time class="news-date" datetime="2025-08">2025.08</time>
    <div class="news-content"><span class="news-tag news-tag--publication">Publication</span><strong>DCMI</strong> was accepted to ACM CCS 2025.</div>
  </div>
  <div class="news-item">
    <time class="news-date" datetime="2025-03">2025.03</time>
    <div class="news-content"><span class="news-tag news-tag--publication">Publication</span><strong>Fuzz-testing Meets LLM-based Agents</strong> was accepted to IEEE S&amp;P 2025.</div>
  </div>
  <div class="news-item">
    <time class="news-date" datetime="2024-11">2024.11</time>
    <div class="news-content"><span class="news-tag news-tag--award">Award</span>Received the Outstanding Master's Thesis award for research on robust deepfake detection.</div>
  </div>
</div>


<span class='anchor' id='honors-and-awards'></span>

# 🎖 Honors and Awards
- *2024.11* Outstanding master's thesis - Recognized for thesis on robustness research for deepfake detection.


<span class='anchor' id='academic-services'></span>

# 👔 Academic Services
- *2027*, Program Committee Member for [**USENIX Security '27**](https://www.usenix.org/conference/usenixsecurity27)
- *2027*, Reviewer for **ICLR 2027**
- *2027*, Reviewer for **WWW 2027**
- *2027*, Reviewer for **CVPR 2027**
- *2025*, Reviewer for **IEEE Transactions on Information Forensics and Security (TIFS)**


<span class='anchor' id='publications'></span>

# 📝 Publications

## 2027

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">USENIX Security 2027</div><img src="{{ '/images/triagefuzz.png' | relative_url }}" alt="TriageFuzz method overview" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[Not All Tokens Are Created Equal: Query-Efficient Jailbreak Fuzzing for LLMs](https://arxiv.org/abs/2603.23269)

**Wenyu Chen**\*, **Xiangtao Meng**\*, Chuanchao Zang, Li Wang, Xinyu Gao, Jianing Wang, Yingkai Dong, Peng Zhan, Zheng Li, Shanqing Guo

**USENIX Security 2027 (Cycle 1)**

[**Paper**](https://arxiv.org/abs/2603.23269)
- Evaluating LLM safety through query-efficient jailbreak testing.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">USENIX Security 2027</div><img src="https://arxiv.org/html/2609.29697v1/weakness.png" alt="Initialization anchoring weakness in feedback-based agent planning" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[Understanding and Exploiting Initialization Anchoring Weakness in Feedback-Based Agent Planning](https://arxiv.org/abs/2609.29697)

Chuanchao Zang, Jianing Wang, Wenyu Chen, **Xiangtao Meng**, Li Wang, Xinyu Gao, Peng Zhan, Zheng Li, Shanqing Guo

**USENIX Security 2027 (Cycle 1)** · InitAnchor · Agent Planning Security

[**Paper**](https://arxiv.org/abs/2609.29697)
- Analyzing early-round anchoring weaknesses in feedback-based agent planning.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src="https://arxiv.org/html/2605.14514v1/method.png" alt="ConflictEval evaluation framework" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[Defenses at Odds: Measuring and Explaining Defense Conflicts in Large Language Models](https://arxiv.org/abs/2605.14514)

**Xiangtao Meng**, Wenyu Chen, Chuanchao Zang, Xinyu Gao, Jianing Wang, Li Wang, Zheng Li, Shanqing Guo

**ICLR 2027 (Cycle 1)** · LLM Defense Conflicts

[**Paper**](https://arxiv.org/abs/2605.14514)
- Measuring, explaining, and mitigating conflicts between sequentially deployed LLM defenses.
</div>
</div>

## 2026

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL 2026 Findings</div><img src="{{ '/images/safepatch.png' | relative_url }}" alt="SafePatch method overview" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[Beyond the Safety Tax: Mitigating Unsafe Text-to-Image Generation via External Safety Rectification](https://arxiv.org/abs/2508.21099)

**Xiangtao Meng**, Yingkai Dong, Ning Yu, Li Wang, Zheng Li✉, Shanqing Guo✉

**ACL 2026 Findings** · T2I Safety Defense

[**Paper**](https://arxiv.org/abs/2508.21099)
- Safety patch for mitigating unsafe content in text-to-image generation models.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src="{{ '/images/pda.png' | relative_url }}" alt="Post-hoc distribution alignment method overview" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[Beyond Known Fakes: Generalized Detection of AI-Generated Images via Post-hoc Distribution Alignment](https://arxiv.org/abs/2502.10803)

Li Wang, Wenyu Chen, Xiangtao Meng, Zheng Li, Shanqing Guo

**arXiv**

[**Paper**](https://arxiv.org/abs/2502.10803)
- Generalized Detection of AI-Generated Images via Post-hoc Distribution Alignment
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src="https://arxiv.org/html/2607.23444v1/isolation1.png" alt="SPORE memory extraction threat model" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[Isolated but Exposed: Persistence-Based Memory Extraction Attack on LLM Agents](https://arxiv.org/abs/2607.23444)

Xinyu Gao, Wenyu Chen, **Xiangtao Meng**, Li Wang, Chuanchao Zang, Jianing Wang, Zheng Li, Shanqing Guo

**arXiv** · LLM Agent Privacy

[**Paper**](https://arxiv.org/abs/2607.23444)
- Persistence-based memory extraction targeting tool-side data flows in LLM agents.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src="https://arxiv.org/html/2609.00523v1/indirect.png" alt="PipePoison indirect memory poisoning attack overview" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[Transferable End-to-End Optimization for Indirect Long-Term Memory Poisoning in LLM Agents](https://arxiv.org/abs/2609.00523)

Chuanchao Zang, Jianing Wang, Wenyu Chen, **Xiangtao Meng**, Li Wang, Xinyu Gao, Zheng Li, Shanqing Guo

**arXiv** · PipePoison · LLM Agent Memory

[**Paper**](https://arxiv.org/abs/2609.00523)
- End-to-end optimization of indirect memory poisoning across agent memory stages.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src="https://arxiv.org/html/2608.30177v1/stage-evaluation.png" alt="MemGauge stage-wise utility-risk evaluation" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[Understanding Stage-Wise Utility-Risk Trade-offs in LLM Agent Memory](https://arxiv.org/abs/2608.30177)

Chuanchao Zang, Zijian Cao, **Xiangtao Meng**, Jianing Wang, Wenyu Chen, Xinyu Gao, Li Wang, Zheng Li, Shanqing Guo

**arXiv** · MemGauge · LLM Agent Memory

[**Paper**](https://arxiv.org/abs/2608.30177)
- Evaluating how writing, management, and retrieval choices shape memory utility and risk.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src="https://arxiv.org/html/2608.30288v1/challenge.png" alt="ToolSiphon knowledge extraction attack overview" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[Extracting Knowledge from Tools in LLM Agents](https://arxiv.org/abs/2608.30288)

Chuanchao Zang, Jianing Wang, Wenyu Chen, **Xiangtao Meng**, Li Wang, Xinyu Gao, Yingkai Dong, Zheng Li, Shanqing Guo

**arXiv** · ToolSiphon · LLM Agent Security

[**Paper**](https://arxiv.org/abs/2608.30288)
- A query-only attack that extracts knowledge exposed through tools used by LLM agents.
</div>
</div>

<div class='paper-box'><div markdown="1">

[ChronoPatch: Black-Box Energy-Latency Attacks on Vision-Language Models](https://arxiv.org/abs/2611.26117)

Jiawei Xing, Li Wang, **Xiangtao Meng**, Chuanchao Zang, Rui Wen, Zheng Li

**arXiv 2026** · Vision-Language Model Availability

[**Paper**](https://arxiv.org/abs/2611.26117)
- Studying latency and energy-consumption risks in vision-language models.
</div>
</div>

<div class='paper-box'><div markdown="1">

[SceneJail: Exploiting Video Scenario Context to Jailbreak Multimodal LLMs](https://arxiv.org/abs/2609.38899)

Wenyu Chen, Li Wang, Chuanchao Zang, **Xiangtao Meng**, Xinyu Gao, Jianing Wang, Zheng Li, Shanqing Guo

**arXiv 2026** · Video Multimodal LLM Safety

[**Paper**](https://arxiv.org/abs/2609.38899)
- Studying how video context affects the safety of multimodal LLMs.
</div>
</div>

## 2025

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2025</div><img src="{{ '/images/crossriskeval.png' | relative_url }}" alt="CrossRiskEval framework overview" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[From Defender to Devil? Unintended Risk Interactions Induced by LLM Defenses](https://arxiv.org/abs/2510.07968)

**Xiangtao Meng**, Tianshuo Cong, Li Wang, Wenyu Chen, Zheng Li✉, Shanqing Guo✉, Xiaoyun Wang✉

**arXiv** · LLM Safety Risk Analysis

[**Paper**](https://arxiv.org/abs/2510.07968)
- Investigating unintended risk interactions introduced by LLM defenses.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2025</div><img src="{{ '/images/errortrace.png' | relative_url }}" alt="ErrorTrace framework overview" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[ErrorTrace: A Black-Box Traceability Mechanism Based on Model Family Error Space](https://neurips.cc/virtual/2025/loc/san-diego/poster/120038)

Chuanchao Zang, **Xiangtao Meng**, Wenyu Chen, Tianshuo Cong, Zha Yaxing, Dong Qi, Zheng Li, Shanqing Guo

**NeurIPS (Spotlight)** · Model Provenance

[**Link**](https://neurips.cc/Conferences/2025)
- Black-box traceability based on model family error space.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CCS 2025</div><img src="{{ '/images/dcmi.png' | relative_url }}" alt="DCMI attack overview" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[DCMI: A Differential Calibration Membership Inference Attack Against Retrieval-Augmented Generation](https://arxiv.org/abs/2509.06026)

Xinyu Gao, **Xiangtao Meng✉**, Yingkai Dong, Zheng Li✉, Shanqing Guo✉

**CCS** · RAG Security

[**Paper**](https://arxiv.org/abs/2509.06026)
- Differential calibration membership inference against RAG.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE S&amp;P 2025</div><img src="{{ '/images/fuzz.png' | relative_url }}" alt="Agent-based text-to-image jailbreak fuzzing framework" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[Fuzz-testing meets LLM-based agents: An automated and efficient framework for jailbreaking text-to-image generation models](https://arxiv.org/abs/2408.00523)

Yingkai Dong, **Xiangtao Meng**, Ning Yu, Li Wang, Zheng Li✉, Shanqing Guo✉

**IEEE S&P** · Adversarial Testing

[**Paper**](https://arxiv.org/abs/2408.00523)
- Automated framework for jailbreaking text-to-image generation models.
</div>
</div>

## 2024

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE S&amp;P 2024</div><img src="{{ '/images/ava.png' | relative_url }}" alt="AVA adversarial attack overview" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[AVA: Inconspicuous Attribute Variation-based Adversarial Attack bypassing DeepFake Detection](https://arxiv.org/abs/2312.08675)

**Xiangtao Meng**, Li Wang, Shanqing Guo✉, Lei Ju, Qingchuan Zhao

**IEEE S&P** · Deepfake Attack

[**Paper**](https://arxiv.org/abs/2312.08675) [**Code**](https://github.com/AnonymousUserA/AVA)
- Inconspicuous attribute variation-based adversarial attack bypassing deepfake detection.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACM TOPS</div><img src="{{ '/images/deepfaker.png' | relative_url }}" alt="DeepFaker evaluation platform overview" width="100%" loading="lazy" decoding="async"></div></div>
<div class='paper-box-text' markdown="1">

[DEEPFAKER: A Unified Evaluation Platform for Facial Deepfake and Detection Models](https://dl.acm.org/doi/10.1145/3634914)

Li Wang, **Xiangtao Meng**, Dan Li, Xuhong Zhang, Shouling Ji, Shanqing Guo✉

**ACM TOPS** · Benchmark CCF B

[**Paper**](https://dl.acm.org/doi/10.1145/3634914)
- A unified evaluation platform for facial deepfake and detection models.
</div>
</div>
