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
I am a currently a second-year (2025.09-) Ph.D. candidate at the Huazhong University of Science and Technology (HUST), advised by <a href='https://andysis.github.io/'>Zhiwei Wang</a> and <a href='http://faculty.hust.edu.cn/liqiang15/zh_CN/index.htm'>Qiang Li</a>. Before that, I recieved my Bachelor Engineering degree at the HUST in 2022.

My research foucs mainly on algorithms for Health Examination in Endoscopy images/videos. Recently, I have been particularly interested in **interactive and proactive medical assistants**, with the goal of developing AI assistants that can actively collaborate with clinicians. If you are interested in my research, welcome to communicate with me!!!



<style>
/* 定义滚动窗口的样式 */
.news-scroll {
    max-height: 280px;         /* 控制窗口的最大高度，你可以根据需要调整 */
    overflow-y: auto;          /* 当内容超出高度时自动显示垂直滚动条 */
    padding: 10px 15px;        /* 内部四周留白，让文字不贴边 */
    margin-bottom: 20px;       /* 与下方内容的间距 */
    border: 1px solid #eaecef; /* 添加一个浅灰色的边框，符合现有风格 */
    border-radius: 6px;        /* 边框加上微微的圆角，更现代美观 */
    background-color: transparent; 
}

/* 进一步美化滚动条，使其更符合极简风格 (适用于 Chrome, Edge, Safari) */
.news-scroll::-webkit-scrollbar {
    width: 6px;                /* 滚动条变细 */
}
.news-scroll::-webkit-scrollbar-track {
    background: transparent;   /* 轨道背景透明 */
}
.news-scroll::-webkit-scrollbar-thumb {
    background-color: #d1d5da; /* 滚动条的滑块颜色 */
    border-radius: 4px;        /* 滑块圆角 */
}
.news-scroll::-webkit-scrollbar-thumb:hover {
    background-color: #959da5; /* 鼠标悬停在滑块上时颜色加深 */
}
</style>

# 🔥 News
<div class="news-scroll" markdown="1">

- *2026.12*: &nbsp;🎉🎉 One paper ``Distill-ICL`` (multimodal in-context learning) was accepted by ICLR 2027.
- *2026.12*: &nbsp;🎉🎉 One paper was accepted by AAAI 2027. Congratulations to <a href='https://scatteredrain.github.io/'>Zhenyu Yi</a>!
- *2026.06*: &nbsp;🎉🎉 One paper ``DPO-Clin`` was accepted by ECCV 2026. My first work related to VLM Post-Training.
- *2026.06*: &nbsp;🎉🎉 One paper ``M2C`` was accepted by MICCAI 2026. Congratulations to Shaoqing Zhai!
- *2026.03*: &nbsp;🎉🎉 One paper was accepted by ICME 2026. Congratulations to Hao Wang!
- *2026.02*: &nbsp;🎉🎉 One paper ``SAMIX`` was accepted by CVPR 2026. Congratulations to all co-authors!
- *2025.11*: &nbsp;🎉🎉 One paper ``PaGKD`` was accepted by AAAI 2026. Congratulations to the co-author Qimei Wang!
- *2025.05*: &nbsp;🎉🎉 Two papers ``ADD`` and ``DADA`` were ``early accepted`` by MICCAI 2025 (Top 9%). Congratulations to Qimei Wang and Gan Luo!
- *2024.12*: &nbsp;🎉🎉 One paper ``PSDNet`` was accepted by ICASSP 2025!
- *2024.12*: &nbsp;🎉🎉 One paper ``MonoBox`` was accepted by AAAI 2025!
- *2024.10*: &nbsp;🎉🎉 One paper was accepted by JBHI. Congratulations to Fang Peng!
- *2024.09*: &nbsp;🎉🎉 I won the ``National Scholarship for Master Students`` (HUST).
- *2024.09*: &nbsp;🎉🎉 Our paper ``SALI`` was invited as an ``Oral presentation`` (<3%) in MICCAI 2024. 
- *2024.06*: &nbsp;🎉🎉 One paper ``SALI`` was accepted by MICCAI 2024. Congratulations to the co-author <a href='https://scatteredrain.github.io/'>Zhenyu Yi</a>!

</div>


# 📝 Publications 
### (Note: <span style="color:#0D6EFD">&#42;</span>: Co-first author, <span style="color:#FFA500">&#8224;</span>: Corresponding author)

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027 </div><img src='images/Distill-ICL.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Distilling Reasoning Chain and Chain-Local Experiences for Few-Shot Multimodal In-Context Learning](https://openreview.net/forum?id=n3DF5lNthB&referrer=%5BAuthor%20Console%5D(%2Fgroup%3Fid%3DICLR.cc%2F2027%2FConference%2FAuthors%23your-submissions))

**Qiang Hu**<span style="color:#0D6EFD">&#42;</span>, Yuxuan Luo<span style="color:#0D6EFD">&#42;</span>, Zhenyu Yi<span style="color:#0D6EFD">&#42;</span>, Ying Chen, Yingjie Guo, Yuanhong Xie, Huimin Chen<span style="color:#FFA500">&#8224;</span>, Qiang Li, Zhiwei Wang<span style="color:#FFA500">&#8224;</span>

[**Code**]()
[**Paper**](https://openreview.net/forum?id=n3DF5lNthB&referrer=%5BAuthor%20Console%5D(%2Fgroup%3Fid%3DICLR.cc%2F2027%2FConference%2FAuthors%23your-submissions))
- Distill-ICL is a training-free in-context learning framework that enables general-purpose large vision-language models to reason more reliably across specialized domains such as medicine and finance. From just a few task-specific in-context demonstrations, it distills a shared reasoning strategy and provides step-specific visual guidance to help models identify decisive visual cues and avoid perceptual errors.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026 </div><img src='images/SAMIX.gif' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SAMIX: Reinforcing SAM2 with Semantic Adapter and Reference Selecting Policy for Mix-Supervised Segmentation](https://openaccess.thecvf.com/content/CVPR2026/html/Hu_SAMIX_Reinforcing_SAM2_with_Semantic_Adapter_and_Reference_Selecting_Policy_CVPR_2026_paper.html)

**Qiang Hu**, Jiajie Wei, Zhenyu Yi, Zhifen Yan, Yingjie Guo, Hongkuan Shi, Ge-Peng Ji, Qiang Li, Zhiwei Wang<span style="color:#FFA500">&#8224;</span>

[**Code**](https://github.com/Huster-Hq/SAMIX)
[**Paper**](https://openaccess.thecvf.com/content/CVPR2026/html/Hu_SAMIX_Reinforcing_SAM2_with_Semantic_Adapter_and_Reference_Selecting_Policy_CVPR_2026_paper.html)
- SAMIX is a RL-empowered in-context segmenter comprising two core components: SA-SAM2 and SPNet. SA-SAM2 leverages a lightweight semantic adapter to transform the vanilla SAM2 into an in-context segmenter, enabling cross-image semantic tracking capabilities. Meanwhile, SPNet is trained via GRPO with customized verifiable rewards to retrieve valuable visual contexts from a data pool for the query image, effectively empowering SA-SAM2.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2026 </div><img src='images/DPO-Clin.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Linguistically-Aligned and Visually-Grounded Preference Optimization for Clinically-Augmented Medical Report Generation](https://arxiv.org/abs/2608.08494)

**Qiang Hu**<span style="color:#0D6EFD">&#42;</span>, Yuxuan Luo<span style="color:#0D6EFD">&#42;</span>, Yingjie Guo, Hao Wang, Qimei Wang, Qiang Li, Zhiwei Wang<span style="color:#FFA500">&#8224;</span>

[**Code**](https://github.com/Huster-Hq/DPO-Clin)
[**Paper**](https://arxiv.org/abs/2608.08494)
- DPO-Clin is a VLM post-training framework that adapts DPO to clinically reliable MRG. By constructing entity-level, linguistically aligned preference pairs and introducing retrieval-augmented multimodal DPO for visual grounding, DPO-Clin improves the clinical quality of reports across radiology and endoscopy scenarios.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2026 </div><img src='images/PaGKD-500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Pairing-free Group-level Knowledge Distillation for Robust Gastrointestinal Lesion Classification in White-Light Endoscopy](https://arxiv.org/abs/2601.09209)

**Qiang Hu**<span style="color:#0D6EFD">&#42;</span>, Qimei Wang<span style="color:#0D6EFD">&#42;</span>, Yingjie Guo, Qiang Li, Zhiwei Wang<span style="color:#FFA500">&#8224;</span>

[**Code**](https://github.com/Huster-Hq/PaGKD)
[**Paper**](https://arxiv.org/abs/2601.09209)
- PaGKD proposes the Group-level Distillation strategy, achieving reliable knowledge transfer between unpaired cross-modal data, i.e., from Narrow-Band Imaging (NBI, the dominant modality) to White-Light Imaging (WLI), and improving the gastrointestinal lesions diagnostic performance in WLI domain.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2025 </div><img src='images/MonoBox-500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MonoBox: Tightness-free Box-supervised Polyp Segmentation using Monotonicity Constraint](https://arxiv.org/abs/2404.01188)

**Qiang Hu**, Zhenyu Yi, Ying Zhou, Fan Huang, Mei Liu, Qiang Li, Zhiwei Wang<span style="color:#FFA500">&#8224;</span>

[**Code**](https://github.com/Huster-Hq/MonoBox)
[**Paper**](https://arxiv.org/abs/2404.01188)
- MonoBox proposes a novel monotonicity constraint to liberate the training of existing MIL-based box-supervised segmentation methods from the user-unfriendly box-tightness assumption. It is plug-and-play and can improve the tolerance of any MIL-based box-supervised segmentation methods (e.g., BoxInst, BoxLevelSet, IBoxCLA, etc.) to tightness-free box annotations in any scenarios (e.g., common, medical, etc.).
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MICCAI 2025 <span style="color:red">(Early Accept)</span></div><img src='images/ADD-500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Holistic White-light Polyp Classification via Alignment-free Dense Distillation of Auxiliary Optical Chromoendoscopy](https://arxiv.org/abs/2505.19319)

**Qiang Hu**<span style="color:#0D6EFD">&#42;</span>, Qimei Wang<span style="color:#0D6EFD">&#42;</span>, Jia Chen, Xuantao Ji, Mei Liu, Qiang Li<span style="color:#FFA500">&#8224;</span>, Zhiwei Wang<span style="color:#FFA500">&#8224;</span>

[**Code**](https://github.com/Huster-Hq/ADD)
[**Paper**](https://arxiv.org/abs/2505.19319)
- We propose a novel holistic WLI polyp classification framework, which mainly prpose a novel module, Alignment-free Dense Distillation (ADD), to leverage NBI knowledge to assist holistic WLI polyp classifier without requiring geometric priors (e.g., polyp locations).
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICASSP 2025 </div><img src='images/PSDNet.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">


[First-frame Supervised Video Polyp Segmentation via Propagative and Semantic Dual-teacher Network](https://arxiv.org/abs/2412.16503)

**Qiang Hu**, Mei Liu, Qiang Li, Zhiwei Wang<span style="color:#FFA500">&#8224;</span>

[**Code**](https://github.com/Huster-Hq/PSDNet)
[**Paper**](https://arxiv.org/abs/2412.16503)
- PSDNet greatly reduces the labeling costs of training video segmentation models, which require only one frame of annotation on each video, regardless of the length. It benefits from the existing powerful fundamental video segmentation models (e.g., XMem and SAM 2).
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MICCAI 2024 <span style="color:red">(Oral)</span></div><img src='images/SALI-500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SALI: Short-Term Alignment and Long-Term Interaction Network for Colonoscopy Video Polyp Segmentation](https://link.springer.com/chapter/10.1007/978-3-031-72089-5_50)

**Qiang Hu**<span style="color:#0D6EFD">&#42;</span>, Zhenyu Yi<span style="color:#0D6EFD">&#42;</span>, Ying Zhou, Fang Peng, Mei Liu, Qiang Li<span style="color:#FFA500">&#8224;</span>, Zhiwei Wang<span style="color:#FFA500">&#8224;</span>

[**Code**](https://github.com/Scatteredrain/SALI)
[**Paper**](https://arxiv.org/abs/2406.13532)
- SALI, a hybrid of Short-term Alignment Module (SAM) and Long-term Interaction Module (LIM), achieves the SOTA performance on the SUN-SEG dataset (currently the largest video polyp segmentation dataset).
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MICCAI 2026 </div><img src='images/M2C.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Mask to Concept: Auto-Promptable SAM3 via Efficient Test-Time Concept Embedding Search for Few-Shot Annotation](https://arxiv.org/abs/2606.26711)

Quan Zhou<span style="color:#0D6EFD">&#42;</span>, Shaoqing Zhai<span style="color:#0D6EFD">&#42;</span>, **Qiang Hu**<span style="color:#FFA500">&#8224;</span>, Jia Chen, Qiang Li, Zhiwei Wang<span style="color:#FFA500">&#8224;</span>

[**Code**](https://github.com/Huster-Hq/M2C)
[**Paper**](https://arxiv.org/abs/2606.26711)
- We propose Mask to Concept (M2C), an efficient framework that searches precise `textual concepts' from just a few labeled images, instantly transforming SAM3 into a dataset-specific segmenter. Integrated with a hybrid uncertainty metric, M2C forms a human-in-the-loop system that automates scalable data annotation with minimal expert effort.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MICCAI 2025 <span style="color:red">(Early Accept)</span></div><img src='images/DADA.gif' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Targeted False Positive Synthesis via Detector-guided Adversarial Diffusion Attacker for Robust Polyp Detection](https://arxiv.org/abs/2506.18134)

Quan Zhou<span style="color:#0D6EFD">&#42;</span>, Gan Luo<span style="color:#0D6EFD">&#42;</span>, **Qiang Hu**<span style="color:#FFA500">&#8224;</span>, Qingyong Zhang, Yinjiao Tian, Qiang Li, Zhiwei Wang<span style="color:#FFA500">&#8224;</span>

[**Code**](https://github.com/Huster-Hq/DADA)
[**Paper**](https://arxiv.org/abs/2506.18134)
- To reduce false positive predictions of polyp detectors in clinical applications, we propose a novel image synthesis method, namely DADA, that integrates diffusion models with adversarial attacks, focusing on generating high-value negative samples capable of effectively misleading polyp detectors.
</div>
</div>

- ``AAAI 2027`` [CARVE: Cross-Slice Anisotropic Reallocation of Visual Evidence for Efficient 3D Medical Volume Understanding](https://arxiv.org/pdf/2608.04515), Zhenyu Yi, **Qiang Hu**, Zhenhao Li, Jiaxuan Zhao, Yusong Sun, Lichi Zhang<span style="color:#FFA500">&#8224;</span>

- ``ICME 2026 (Oral)`` [Moving Light Adaptive Colonoscopy Reconstruction via Illumination-Attenuation-Aware 3D Gaussian Splatting](https://arxiv.org/abs/2510.18739), Hao Wang<span style="color:#0D6EFD">&#42;</span>, Ying Zhou<span style="color:#0D6EFD">&#42;</span>, Haoyu Zhao, Rui Wang, **Qiang Hu**, Xin Zhang, Qiang Li, Zhiwei Wang<span style="color:#FFA500">&#8224;</span>

- ``JBHI 2024`` [Fine-Grained Temporal Site Monitoring in EGD Streams Via Visual Time-Aware Embedding and Vision-Text Asymmetric Coworking](https://ieeexplore.ieee.org/abstract/document/10738274), Fang Peng<span style="color:#0D6EFD">&#42;</span>, Hongkuan Shi<span style="color:#0D6EFD">&#42;</span>, Shiquan He<span style="color:#0D6EFD">&#42;</span>, **Qiang Hu**, Ting Li, Fan Huang, Xinxia Feng, Mei Liu, Jiazhi Liao, Qiang Li<span style="color:#FFA500">&#8224;</span>, Zhiwei Wang<span style="color:#FFA500">&#8224;</span>


# 🎖 Honors and Awards
- *2024.9* National Scholarship, Master.

# 📖 Educations
- *2025.09 - (now)*, Ph.D. candidate, Huazhong University of Science and Technology (HUST), Wuhan.
- *2022.09 - 2025.06*, Master, Huazhong University of Science and Technology (HUST), Wuhan.
- *2018.09 - 2022.06*, Undergraduate, Huazhong University of Science and Technology (HUST), Wuhan.

# 💬 Invited Talks

# 💻 Internships

