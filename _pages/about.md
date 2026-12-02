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

I'm a third-year Ph.D. student at the [University of California, Santa Cruz](https://www.ucsc.edu/), where I am fortunate to be advised by [Prof. Cihang Xie](https://cihangxie.github.io). I received my B.S. degree in Computer Science from [Zhejiang University](https://www.zju.edu.cn/english/) in 2023. Previously, I conducted research at the National University of Singapore, Shanghai AI Lab, and PhiGent Robotics.

My research centers on **visual representation learning** and **vision foundation models**. I study the principles of large-scale visual pretraining across vision-language and self-supervised learning, aiming to learn general representations that capture the semantics, structure, and dynamics of the visual world. My long-term goal is to establish such representations as a foundation for multimodal intelligence and world models.

I am currently a Student Researcher at Google, working in the **Gemini tuning quality team**.

<div style="border-left: 4px solid #2f80ed; padding: 0.6em 1em; margin: 1em 0; background: #f7fbff;">
<strong>Open to collaboration.</strong>
I am always excited to work with motivated students and researchers interested in scalable visual and multimodal pretraining, visual representation learning, and foundation models. If you are interested in building impactful systems and research around vision, language, and world models, please feel free to reach out.
</div>

<!-- I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->


# 🔥 News

- *2026.12*: &nbsp;🚀 We open-source [**OpenEmbed**](https://ucsc-vlaa.github.io/OpenEmbed/), a family of 0.8B to 9B multimodal embedding models competitive with leading industry embedders, together with their post-training data, training code, and weights!
- *2026.10*: &nbsp;🏔️ We release [**ALPS**](https://ucsc-vlaa.github.io/ALPS/), a pretrained visual state encoder for world models that unifies physical-state information, native language alignment, and pixel reconstruction in a single set of patch tokens!
- *2026.06*: &nbsp;✨ I started a new Student Researcher project at Google, working in the Gemini tuning quality team.
- *2026.04*: &nbsp;🎉 [**CAST**](https://ucsc-vlaa.github.io/CAST/) is accepted to ICML 2026!
- *2026.03*: &nbsp;🎬 We release [**CAST**](https://ucsc-vlaa.github.io/CAST/), which formulates Consistent Video Retrieval and introduces a lightweight state-transition adapter for sequentially consistent video retrieval and state-aware video generation guidance!
- *2026.02*: 🎉 OpenVision 2 is accepted to CVPR 2026!
- *2025.09*: &nbsp;🚀 We release [**OpenVision 2**](https://ucsc-vlaa.github.io/OpenVision2/), a family of generative pretrained vision encoders that scales beyond 1B parameters, achieves strong OCR performance, and demonstrates the efficiency and viability of caption-only pretraining!
- *2025.05*: &nbsp;🖼️ We release [**OpenVision**](https://ucsc-vlaa.github.io/OpenVision), a fully-open and cost-effective family of vision encoders that match or outperform proprietary models like OpenAI's CLIP and Google’s SigLIP in multimodal tasks!
- *2024.11*: &nbsp;🚀 We release [CLIPS](https://ucsc-vlaa.github.io/CLIPS/), which achieves SOTA results in zero-shot image-text retrieval on MSCOCO and Flickr30K and enhances the visual capability of LLaVA.

# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv</div><img src='images/openembed_teaser.png' alt="OpenEmbed teaser" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[OpenEmbed: A Family of Frontier Multimodal Embedding Models with Open Data, Code, and Weights](https://arxiv.org/abs/2612.02432)

**Yanqing Liu**, Letian Zhang, Huaxiu Yao, Zeyu Zheng, Yuyin Zhou, Cihang Xie

[**Project**](https://ucsc-vlaa.github.io/OpenEmbed/) &nbsp; [**Paper**](https://arxiv.org/pdf/2612.02432) &nbsp; [**Github**](https://github.com/UCSC-VLAA/OpenEmbed) &nbsp; [**Models**](https://huggingface.co/collections/UCSC-VLAA/openembed) &nbsp; [**Data**](https://huggingface.co/datasets/UCSC-VLAA/OpenEmbed-Data)
- TL;DR: OpenEmbed is a family of 0.8B to 9B **multimodal embedding models** released with their post-training data, training code, cached teacher embeddings, and weights.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv</div><img src='images/alps_teaser.jpg' alt="ALPS teaser" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[ALPS: Visual State Encoders for World Models](https://arxiv.org/abs/2610.30120)

**Yanqing Liu**, Letian Zhang, Chengzhi Liu, Zijun Wang, Jieru Mei, Hongliang Fei, Yuyin Zhou, Cihang Xie

[**Project**](https://ucsc-vlaa.github.io/ALPS/) &nbsp; [**Paper**](https://arxiv.org/pdf/2610.30120) &nbsp; [**Github**](https://github.com/UCSC-VLAA/ALPS) <strong><span class='show_paper_citations' data='2obvvPoAAAAJ:ufrVoPGSRksC'></span></strong>
- TL;DR: ALPS is a pretrained **visual state encoder** for world models that unifies physical-state information, native language alignment, and pixel reconstruction in a single set of patch tokens.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='images/cast_teaser.png' alt="CAST teaser" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[CAST: Modeling Visual State Transitions for Consistent Video Retrieval](https://arxiv.org/abs/2603.08648)

**Yanqing Liu**, Yingcheng Liu, Fanghong Dong, Budianto Budianto, Cihang Xie, Yan Jiao

[**Project**](https://ucsc-vlaa.github.io/CAST/) &nbsp; [**Paper**](https://arxiv.org/pdf/2603.08648) &nbsp; [**Github**](https://github.com/Yanqing0327/CAST-CVR) <strong><span class='show_paper_citations' data='2obvvPoAAAAJ:W7OEmFMy1HYC'></span></strong>
- TL;DR: CAST formulates **Consistent Video Retrieval (CVR)** and introduces a lightweight, plug-and-play state-transition adapter over frozen video-language embeddings, improving sequentially consistent retrieval and helping rerank black-box video generation candidates for more coherent continuations.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src='images/openvision2_teaser.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[OpenVision 2: A Family of Generative Pretrained Visual Encoders for Multimodal Learning](https://arxiv.org/abs/2509.01644)

**Yanqing Liu**, Xianhang Li, Letian Zhang, Zirui Wang, Zeyu Zheng, Yuyin Zhou, Cihang Xie  

[**Github**](https://github.com/UCSC-VLAA/OpenVision) &nbsp; [**Models**](https://huggingface.co/collections/UCSC-VLAA/openvision-2-68ab5934fe21f3fc463077da) <strong><span class='show_paper_citations' data='2obvvPoAAAAJ:UeHWp8X0CEIC'></span></strong>
- TL;DR: OpenVision 2 introduces a **generative-only training paradigm** (no contrastive loss) for vision encoders, scaling beyond 1B parameters with synthetic captions, improving efficiency by 1.5× and memory by 1.8×, while achieving strong performance on OCR and multimodal benchmarks.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2025</div><img src='images/openvision_teaser_v1.3.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[OpenVision: A Fully-Open, Cost-Effective Family of Advanced Vision Encoders for Multimodal Learning](https://arxiv.org/abs/2505.04601)

Xianhang Li<sup>*</sup>, **Yanqing Liu**<sup>*</sup>, Haoqin Tu, Hongru Zhu, Cihang Xie  
<sup>*</sup>Equal contribution

[**Github**](https://github.com/UCSC-VLAA/OpenVision) <strong><span class='show_paper_citations' data='2obvvPoAAAAJ:qjMakFHDy7sC'></span></strong>
- TL;DR: OpenVision is a fully-open and cost-effective vision encoder family that matches or surpasses proprietary models like OpenAI's CLIP and Google's SigLIP in multimodal tasks, offering over 25 models from 5.9M to 632M parameters for flexible deployment.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv</div><img src='images/clips.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[CLIPS: An Enhanced CLIP Framework for Learning with Synthetic Captions](https://arxiv.org/pdf/2411.16828)

**Yanqing Liu**, Xianhang Li, Zeyu Wang, Bingchen Zhao, Cihang Xie

[**Github**](https://github.com/UCSC-VLAA/CLIPS) <strong><span class='show_paper_citations' data='2obvvPoAAAAJ:2osOgNQ5qMEC'></span></strong>
- This work introduces two simple yet effective designs to better leverage richly described synthetic captions, achieving state-of-the-art (SOTA) results in zero-shot image-text retrieval on MSCOCO and Flickr30K and enhancing the visual capability of LLaVA.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv</div><img src='images/mllms.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MLLMs-augmented Visual-language Representation Learning](https://arxiv.org/pdf/2311.18765)

**Yanqing Liu**, Kai Wang, Wenqi Shao, Ping Luo, Yu Qiao, Mike Zheng Shou, Kaipeng Zhang, Yang You

[**Github**](https://github.com/Yanqing0327/MLLMs-Augmented) <strong><span class='show_paper_citations' data='2obvvPoAAAAJ:9yKSN-GCB0IC'></span></strong>
- This work demonstrates the potential of Multimodal Large Language Models (MLLMs) to significantly enhance vision-language pre-training.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv</div><img src='images/pipeline_new.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DREAM+: Efficient Dataset Distillation by Bidirectional Representative Matching](https://arxiv.org/pdf/2310.15052)

**Yanqing Liu**, Jianyang Gu, Kai Wang, Zheng Zhu, Kaipeng Zhang, Wei Jiang, Yang You

[**Github**](https://github.com/Yanqing0327/DREAM) <strong><span class='show_paper_citations' data='2obvvPoAAAAJ:d1gkVwhDpl0C'></span></strong>
- This work presents the extended version of DREAM, achieving a remarkable **15x acceleration** in dataset distillation.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2023</div><img src='images/DREAM_ICCV_2023.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DREAM: Efficient Dataset Distillation by Representative Matching](https://openaccess.thecvf.com/content/ICCV2023/papers/Liu_DREAM_Efficient_Dataset_Distillation_by_Representative_Matching_ICCV_2023_paper.pdf)

**Yanqing Liu**, Jianyang Gu, Kai Wang, Zheng Zhu, Wei Jiang, Yang You

[**Github**](https://github.com/Yanqing0327/DREAM) <strong><span class='show_paper_citations' data='2obvvPoAAAAJ:u-x6o8ySG0sC'></span></strong>
- This work accelerates dataset distillation by over **8x**, significantly improving efficiency.
</div>
</div>
<!-- # 🎖 Honors and Awards
- *2021.10* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.09* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->

# 📖 Education
- *2024.09 - present*,     Ph.D. student, University of California, Santa Cruz. 
- *2019.09 - 2023.06*, Undergraduate, College of Computer Science and Technology, Zhejiang University, Hangzhou.

<!-- # 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->

# 💻 Internships
- *2026.06 - present*, Student Researcher, [Google](https://research.google/), Sunnyvale, USA.  
  Gemini tuning quality team.
- *2025.06 - 2026.05*, Student Researcher, [Google](https://research.google/), Sunnyvale, USA.  
  Video understanding and generation.
- *2023.08 - 2024.06*, [National University of Singapore](https://nus.edu.sg/), Singapore.
- *2023.05 - 2024.06*, [Shanghai AI Lab](https://www.shlab.org.cn/), China.
- *2023.01 - 2023.04*, [PhiGent Robotics](https://www.phigent.ai/en/), China.

# 📂 Activities
- Reviewer of CVPR 2024--2026, ICCV 2025, ECCV 2026, NeurIPS 2024, AAAI 2025--2026, AISTATS 2025--2026, ICLR 2026, ICML 2026, BMVC 2026
