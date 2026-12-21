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

Hi, I'm Zixuan Wang (王子瑄). I'm now a master of Computer Science student at Johns Hopkins University. Before that, I graduated from City University of Hong Kong with a bachelor’s degree in Computer Science, advised by Prof. Antoni Bert Chan.

My research interests focus on **Large Language Models**, primarily in two areas: trustworthiness (*safety*, and *interpretability*) and applications (including *Multi-modal LLM* and *agentic reinforcement learning*).

I use blogs to record my learning: [Eden's machine learning notebooks](https://www.zhihu.com/column/c_1756621321792831489)


# 📖 Educations
- *2025.08 - now*, Master of Science in Engineering in Computer Science, Johns Hopkins University
- *2021.09 - 2025.06*, Bachelor of Science in Computer Science, City University of Hong Kong


# 📝 Publications 
## Conference

<div class='paper-box' id='srft'>
<div class='paper-box-image'>
  <div>
    <div class="badge" style="position: static; display: inline-block; margin: 0 0 .6em;">ICLR 2027</div>
    <a href="images/srft.png" style="display: block;"><img src="images/srft.png" alt="SRFT training pipeline from prompt injection and candidate actions to self-reflection and supervised fine-tuning" width="100%"></a>
  </div>
</div>
<div class='paper-box-text' markdown="1">

[Self-Reflection Fine-Tuning: Enhancing Agent Security against Prompt Injection Attacks from Failure Experience](https://arxiv.org/abs/2610.04269)

**Zixuan Wang**, Hao Li, Fengyu Gao, G. Edward Suh, Yi Zeng, Yevgeniy Vorobeychik, Ning Zhang, Chaowei Xiao

International Conference on Learning Representations (ICLR), 2027

SRFT turns an agent’s own failures into **reasoning supervision** for **agentic SFT**. By contrasting unsafe tool calls with expert alternatives, agents learn to detect prompt injections in tool outputs and anticipate the consequences of following them.

[**Paper**](https://arxiv.org/pdf/2610.04269) \| [**Code and Data**](https://github.com/Eden-Wang1710/srft-repo)

</div>
</div>

<div class='paper-box' id='mental-verbs' style="scroll-margin-top: 4rem;">
<div class='paper-box-image'>
  <div>
    <div class="badge" style="position: static; display: inline-block; margin: 0 0 .6em;">IPrA 2025</div>
    <a href="images/ipra-2025.png" class="image-popup" style="display: block;"><img src="images/ipra-2025.png" alt="IPrA 2025 paper cover with overlapping speech bubbles reading think and know" width="1774" height="887" style="width: 100%; height: auto;" loading="lazy" decoding="async"></a>
  </div>
</div>
<div class='paper-box-text' markdown="1">

[Speaker’s Use of Mental Verbs to Convey Belief States: A Comparison between Humans and Large Language Model (LLM)](https://scholars.cityu.edu.hk/en/publications/speakers-use-of-mental-verbs-to-convey-belief-states-a-comparison) 

Ruoxi Qi, **Zixuan Wang**, Antoni B. Chan, and Janet H. Hsiao
<br/><br/>
19th International Pragmatics Conference, Brisbane, Jun 2025
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">KDD Workshop 2024 Oral</div><img src='images/kdd_cup1.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[2nd Place Solution in Overall for Amazon KDD Cup 2024](https://openreview.net/forum?id=OEjXPwR7aE#discussion)

Pengyue Jia\*, Jingtong Gao\*, Xiaopeng Li\*, **Zixuan Wang**\*, Yiyao Jin\*, Xiangyu Zhao (\*: Equal Contribution)
<br/><br/>
KDD Cup 2024 Workshop: A Multi-task Online Shopping Challenge for Large Language Models (Oral)
- LLM for multi-task online shopping
- LLM quantization, inference acceleration and prompt design

[**Competition**](https://www.aicrowd.com/challenges/amazon-kdd-cup-2024-multi-task-online-shopping-challenge-for-llms) \| [**Leaderboard**](https://www.aicrowd.com/challenges/amazon-kdd-cup-2024-multi-task-online-shopping-challenge-for-llms/leaderboards) \|  [**Paper**](https://openreview.net/pdf?id=OEjXPwR7aE) \| [**Code**](https://gitlab.aicrowd.com/gaojingtong/amazon-kdd-cup-2024-starter-kit) \| [**Certification**](https://github.com/Eden-Wang1710/Eden-Wang1710.github.io/blob/main/docs/KDD_Cup_Certificate.pdf)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CogSci 2024</div><img src='images/cogsci24.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Do large language models resolve semantic ambiguities in the same way as humans? The case of word segmentation in Chinese sentence reading](https://escholarship.org/uc/item/2sm8g139)

Weiyan Liao, **Zixuan Wang**, Kathy Shum, Antoni B. Chan, Janet H. Hsiao
<br/><br/>
Proceedings of the 46th Annual Conference of the Cognitive Science Society 2024 (CCF-B, Core-B, EI indexed)
- LLM hallucinations in Chinese word segmentation ambiguities
- Hidden Markov Model for eyeball movement analysis
</div>
</div>


# 💻 Internships
- *2024.09 - 2024.12*, Machine Learning Engineer Intern (in LLM), Baidu, Inc. - TPG - NLP Group (百度自然语言处理部), Shenzhen.
- *2024.05 - 2024.08*, Machine Learning Engineer Intern (in LLM), Alibaba Group - Alibaba Holding (阿里巴巴控股集团), Hangzhou.
- *2023.09 - 2024.05*, Research Assistant, [VISAL Lab](http://visal.cs.cityu.edu.hk/), Department of Computer Science, CityU, Hong Kong.

  
# 🎖 Honors and Awards
- *2024.07* Second place🥈 in 2 tracks, third place🥉 in 3 tracks and best students awards in 2 tracks in **Amazon KDD CUP 2024**, overall ranking 2/508 teams, Awarded 8750 USD, Granted by Amazon. [[Announcement]](https://discourse.aicrowd.com/t/announcing-the-winners-of-amazon-kdd-cup-2024/10758)  [[Leaderboard]](https://www.aicrowd.com/challenges/amazon-kdd-cup-2024-multi-task-online-shopping-challenge-for-llms/leaderboards) 
- *2021.09 - 2025.06* CityU Full Tuition Scholarship (Top 1% of National Higher Education Entrance Examination, Shannxi 2021, **560000 HKD**). 
