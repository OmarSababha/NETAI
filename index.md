---
layout: home
title: Home
nav_order: 1
---

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-E09K8XMPK5"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-E09K8XMPK5');
</script>


<!-- Banner Image -->
<!-- <div style="text-align: center;">
  <img src="images/banner_westcoast.jpg" alt="Banner Image" style="width: 100%; height: auto;">
</div> -->

<meta name="google-site-verification" content="JTYMP4QvfeA_ey_V0Y4VKC-jxEP4XrDuqlYQw9baC5s" />

# Welcome to NetAI Research Group
<p style="font-size: medium; margin-top: -15px;">led by Dr. Omar Alhussein</p>

**Looking for postdoctoral fellow in quantum computing/ML!**
  
**Not accepting PhD applications at the moment.**

##  Research Interests
- Quantum and quantum-inspired learning and optimization for networks
- Agentic and multi-agent AI for network operation
- Semantic and goal-oriented communication
- Learning-based network optimization

## Current Projects

<div class="project-grid">
{%- for p in site.data.projects -%}
{%- unless p.status == "past" -%}
<a class="project-card" href="{{ p.url | relative_url }}">
{%- if p.image %}<span class="project-thumb" style="background-image:url('{{ p.image | relative_url }}')"></span>{% endif %}
<span class="project-card-body">
<span class="project-card-title">{{ p.title }}</span>
<span class="project-card-blurb">{{ p.blurb }}</span>
</span>
</a>
{%- endunless -%}
{%- endfor -%}
</div>

<p><a href="{{ '/projects.html' | relative_url }}">See all projects &rarr;</a></p>

## News
- **Nov 2026**: Our proposal *Distributed Quantum-Inspired Algorithms and Near-Term Quantum Annealing for Scalable 6G-and-Beyond Network Intelligence* was awarded a three-year Khalifa University Research and Innovation Grant (2026–2029), with Dr. Omar Alhussein as principal investigator.
- **Nov 2026**: Omar Erak received the *Elite Young Researcher Award* from Khalifa University. Congratulations, Omar!
- **Oct 2026**: Our paper *Calibrated CSI-Interval-Aware DDQN for Secure Relay Selection in Vehicular IoT Networks*, by Dr. Essra Ghourab, Dr. Omar Alhussein, and Dr. De Mi (Birmingham City University), received the **Best Paper Award** at the [2026 IEEE World Forum on Internet of Things (WF-IoT 2026)](https://wfiot2026.iot.ieee.org/), presented at the closing ceremony in Abu Dhabi on 29 October 2026.
- **Oct 2026**: Dr. Omar Alhussein and Dr. Mahdi Chehimi delivered a tutorial on *Quantum Machine Learning for IoT Networks: Foundations, Models, and Applications* at the [IEEE 12th World Forum on Internet of Things (WF-IoT 2026)](https://wfiot2026.iot.ieee.org/), held in Abu Dhabi, UAE, 26–29 October 2026.
- **Jul 2026**: Invited talk at the University of Calgary — *Networks That Ask for Help: Uncertainty, Guidance, and Trust on the Road to AI-Native 6G* — delivered at the Electrical and Software Engineering research seminar on 13 July 2026, hosted by Prof. Qiang (John) Ye. [Seminar brochure](files/news/calgary_ese_seminar_jul2026.pdf)
- **Jul 2026**: Invited talk at Western University — *Networks That Ask for Help: Uncertainty, Guidance, and Trust on the Road to AI-Native 6G* — delivered at Western Engineering and co-sponsored by Western's Optimized Computing and Communications (OC2) Lab. [Event details](https://events.vtools.ieee.org/m/566849)
- **Jun 2026**: Research leave at Western University, Canada, from 20 June to 20 July 2026, hosted by Prof. [Abdallah Shami](https://www.eng.uwo.ca/electrical/faculty/shami_a/). Thanks for the hospitality and the collaborations that came out of it.
- **Dec 2025**: We are holding a conference on [Quantum Science and Technology for Sustainable Development](https://ku.events/QSTSD/) at Khalifa University, hosting speakers from the region and around the world.
- **Dec 2025**: We are holding a [quantum winter school](https://ku.events/qws/) at Khalifa University, featuring technical talks from world-class researchers from the region and around the world.
- **May 2024**: [Paper accepted to IFIP Networking Workshops](files/publications/NWDAF_IFIP.pdf), showcasing an end-to-end 5G testbed with open-source enhanced NWDAF implementation.
- **May 2024**: Wrapped up teaching a newly developed graduate course on [quantum machine learning](quantum-machine-learning.html).
<!-- ### Dec 2024 -->
- **Jan 2024**: Organized a [quantum winter school](https://kuquantumschool.com/) at Khalifa University, hosting speakers from the region and around the world.
- **Dec 2024**: NETAI landed third place in the ITU/Huawei organized competition [on specializing large-language models for telecom domain](https://zindi.africa/competitions/specializing-large-language-models-for-telecom-networks). Check out the paper [Download pre-print](https://arxiv.org/abs/2411.02617)

### July 2024
- **conference**: Dr. Omar Alhussein and Omar Erak attended Proc. IEEE/CIC ICCC in Hangzhou, China.

- **Seminar**: Presenting seminar at SFU on native AI techniques for the network. 

- **call for papers**: Announcing Globecom 2024 workshop, [the ubiquitous network intelligence for next generation wireless networks (UNI)](files/call_for_papers/m14867-zhangpaper.pdf). Join us and consider submitting!

- **patent granted**: [Method and apparatus for managing network traffic via uncertainty](https://patentimages.storage.googleapis.com/33/c1/41/2ff8f88ccf4847/US20230216811A1.pdf)


### June 2024
- **accepted paper**: Our latest paper on [LLM-based curriculum design for mobile networks](https://arxiv.org/abs/2405.18039v2) has been accepted to Proc. IEEE/CIC ICCC. [Code available](https://github.com/OmarErak/LLM-CL){: .btn }

- **submitted paper**: We have submitted a vision magazine manuscript on [active machine learning for 6G networks](https://arxiv.org/abs/2406.03630). [Code available](https://github.com/OmarSababha/active_ML){: .btn }

- **research leave**: I will be on a research leave to Simon Fraser University, Canada, for Summer 2024. Thanks to Dr. [Cheng Li](https://www.sfu.ca/engineering/faculty-and-staff/faculty/cheng_li.html) and Dr. [Jie Liang](https://www.sfu.ca/~jiel/) for hosting. Looking forward to fruitful collaborations.

- **new intern**: Welcome to [Hatim Lucman](https://www.linkedin.com/in/hatim-lucman-899527286/), who will join for a summer internship with the [KU-6GRC](https://www.ku.ac.ae/6grc). His work will revolve around mobile core research and development

- **new undergraduate associate**: Welcome to Amr Hussien (undergraduate student @KU). Amr has strong experience in LLM development and he will join the team on research on LLM for telecom.




<!-- 

I am an Assistant Professor at Khalifa University, Abu Dhabi, United Arab Emirates. From 2020 to 2023, I worked as a senior research engineer with Huawei Ottawa Research and Development Centre.

I received my Ph.D. degree with the [BBCR lab](https://uwaterloo.ca/broadband-communications-research-lab/) at the University of Waterloo under the supervision of Prof. [Weihua Zhuang](https://bbcr.uwaterloo.ca/~wzhuang/). My [thesis](research_phd.html) focuses on the orchestration and provisioning of network function virtualization enabled multicast services.

My MASc was obtained from Simon Fraser University under the supervision of Prof. [Jie Liang](https://www.sfu.ca/~jiel/) and Prof. [Sami Muhaidat](https://sites.google.com/view/muhaidat/home?authuser=0). My [thesis](research_masc.html) is on the performance analysis of generalized and composite wireless fading channels through the use of mixture distributions.

Please feel free to contact me for anything. 
 -->


<!-- ## Connect

- Email: [oalhusse@gmail.com](mailto:oalhusse@gmail.com)
- [Google Scholar](https://scholar.google.ca/citations?user=_4mKHpcAAAAJ&hl=en)
- [ResearchGate](https://www.researchgate.net/profile/Omar_Alhussein) -->


