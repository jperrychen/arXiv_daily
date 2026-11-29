---
title: 2026-11-29｜底层视觉与视频论文速览
author: AI论文助手
digest: 每周自动抓取 arXiv 计算机视觉方向论文，筛选底层视觉与视频处理相关工作，并汇总摘要、链接与关键词。
cover: ../images/cover.png
---

# 2026-11-29｜底层视觉与视频论文速览

生成时间：2026-11-29

本期从 arXiv cs.CV 最新论文中按关键词筛选，覆盖底层视觉、视频处理相关方向。共收录 30 篇，排序优先考虑关键词命中数量，其次参考提交时间。

## 快速列表

1. 底层视觉｜GRUN: Generalized Retinex Unfolding Network for Image Restoration｜2026-11-23
2. 底层视觉｜Improving and Expanding Video Editing Capabilities Without Videos｜2026-11-25
3. 底层视觉｜Cairn: Object-Centric 3D Trajectory Priors for Steering Frozen VLAs｜2026-11-25
4. 底层视觉｜DocDUR-Net: Degradation-Aware Unified Document Image Restoration｜2026-11-25
5. 底层视觉｜Diffusion Steering via Adaptive Reward Estimation and Resampling｜2026-11-25
6. 底层视觉｜Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models｜2026-11-25
7. 底层视觉｜LiDAR Intensity Reconstruction with Limited Real Data: An Architecture Benchmark under Fixed-Epoch Training｜2026-11-25
8. 底层视觉｜Counting Beyond Frames: Codec Motion Tells Frozen Diffusion VLMs How Many｜2026-11-25
9. 底层视觉｜Motion Beyond Pixels: Learning Future Visual Representations for Object-Centric Dynamics｜2026-11-25
10. 底层视觉｜ChemoMAE: Self-Supervised Spectral Representation Learning Reveals Chemical Heterogeneity in Historical Wood｜2026-11-25
11. 底层视觉｜Physics-Guided Generative Modelling of Oxy-Combustion Flame Images: From Conditional LSGANs to Denoising Diffusion Models｜2026-11-25
12. 底层视觉｜Score-based Black-box Attack via Adversarial Condition Guided Diffusion Model｜2026-11-25
13. 底层视觉｜M$^{2}$AdaptVLA: Multimodal Memory-Augmented Vision-Language-Action Model with Predictive Test-Time Adaptation｜2026-11-25
14. 底层视觉｜Semantic State Reading for Joint Image-Semantic Diffusion Transformers｜2026-11-25
15. 底层视觉｜TORE: Token-Wise Taylor Order Selection via Decomposed Residual Error Estimation for Diffusion Acceleration｜2026-11-25
16. 底层视觉｜Weakly Conditioned Diffusion Model Augmentation for Prostate Segmentation｜2026-11-25
17. 视频处理｜Loop4D: Embodied World Modeling with 4D VAEs and Looped Diffusion Transformers｜2026-11-25
18. 视频处理｜Non-Linear Motion from Two Frames: Cubic Hermite Trajectories for Video Frame Interpolation｜2026-11-25
19. 底层视觉｜Spe3DUp: Faithful Trajectory Distillation for Fast Image-to-3D Generation｜2026-11-25
20. 底层视觉｜Exploring the Design Factors of Pixel-space Diffusion｜2026-11-25
21. 底层视觉｜SIA: Selective Image Analogy｜2026-11-25
22. 底层视觉｜LayoutRecall: Preserving Appearance in Multi-Round 3D Layout-Controlled Image Editing｜2026-11-25
23. 底层视觉｜PRISM: Perceptual Rate-Controllable Extreme Image Compression with Visual State-Space Models｜2026-11-25
24. 底层视觉｜DriftWAM: Faster World-Action Models via Action-Aware Video Drifting｜2026-11-25
25. 底层视觉｜What Is Redundant at High Resolution? Efficient Attention and Feed-Forward Design for All-in-One Image Restoration｜2026-11-25
26. 视频处理｜LLMVC: Large Language Model-Guided Generative Video Compression｜2026-11-25
27. 底层视觉｜ProPolar: Progressive Polar Decomposition for Implicit Neural Representations｜2026-11-25
28. 底层视觉｜Measuring and Predicting Image-Token Repair Boundaries in Vision-Language Models｜2026-11-24
29. 底层视觉｜DreamTour: Layout Steering for Training-Free World Exploration｜2026-11-24
30. 底层视觉｜JetDiffusion: Pushing the Speed Limits of Video Generation with NVFP4 Sparse Attention｜2026-11-24

## 论文摘要

### 1. GRUN: Generalized Retinex Unfolding Network for Image Restoration

- 方向：底层视觉
- 作者：Rihan Zhang, Fengyang Xiao, Yuhan Chen, Chunming He, Sina Farsiu
- 日期：2026-11-23
- 分类：cs.CV, cs.AI
- 关键词：image restoration、denoising、deblurring、low-light enhancement、low-level vision
- arXiv：2611.31690v1

摘要：

Image restoration remains a fundamental challenge in low-level vision, requiring methods that handle diverse degradations while preserving scene structures and details. We revisit classical Retinex theory and propose a Generalized Retinex formulation that extends the illumination-reflectance decomposition into a Retinex-inspired content-environment factorization prior for image restoration. The key idea is to restore images using two learned factors: a content-dominant response (generalized reflectance) capturing s...

### 2. Improving and Expanding Video Editing Capabilities Without Videos

- 方向：底层视觉
- 作者：Ji Xie, Yanhao Jia, Xiangpeng Yang, Martin Q. Ma, Sihan Xu, Erik Cambria, et al.
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：denoising
- arXiv：2611.34941v1

摘要：

Image editing models can follow a wide range of instructions, but video editing models still lag behind, limited in part by the difficulty of collecting paired source and edited videos. Is it possible to transfer advanced image editing capabilities to video editors without new paired videos? We introduce Image-to-Video Transfer (I2VT), which improves pretrained video editors and expands them to new editing tasks using an image editor. It enables efficient post-training with no architectural changes and no new video...

### 3. Cairn: Object-Centric 3D Trajectory Priors for Steering Frozen VLAs

- 方向：底层视觉
- 作者：Agelos Kratimenos, Kostas Daniilidis, Evangelos Chatzipantazis
- 日期：2026-11-25
- 分类：cs.RO, cs.CV
- 关键词：denoising
- arXiv：2611.34914v1

摘要：

Vision-language-action models (VLAs) are capable low-level controllers, but they tie where objects go to the layouts they were trained on: when objects are moved or obstacles block the way, they carry them to the wrong place or into collisions. Fine-tuning on new layouts needs robot data for each one and erodes skills the model already has. We introduce Cairn, which keeps the VLA frozen and steers it at test time along learned 3D trajectories of the object in its gripper. A small prior reads point clouds of the sce...

### 4. DocDUR-Net: Degradation-Aware Unified Document Image Restoration

- 方向：底层视觉
- 作者：Haowei Xu, Peirong Zhang, Xuhan Zheng, Lianwen Jin
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：image restoration
- arXiv：2611.34860v1

摘要：

Captured document images often suffer from diverse degradations caused by uncontrolled imaging conditions, which reduce readability and obscure fine text structures. Single-degradation restoration methods are usually trained and deployed for individual degradation types, and therefore require model selection before restoration. Unified restoration models alleviate the need to maintain multiple restoration networks by sharing one network across tasks, but representative unified document image restoration methods sti...

### 5. Diffusion Steering via Adaptive Reward Estimation and Resampling

- 方向：底层视觉
- 作者：Abinitha Gourabathina, Sana Tonekaboni, Marzyeh Ghassemi, Akbar Rafiey
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：denoising
- arXiv：2611.34839v1

摘要：

Text-to-image diffusion models can generate images that satisfy complex prompts, yet often produce images that omit requested objects, attributes, or relationships. We ask if models can more reliably generate text-aligned images by redistributing probability toward their more successful outcomes. We propose TrailMix, a training-free method that uses the base model's distribution of possible outcomes to adaptively guide generation toward better text alignment. During denoising, TrailMix generates inexpensive lookahe...

### 6. Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models

- 方向：底层视觉
- 作者：Dezhi Luo, Fengyuan Yu, Haotian Zhang, Zehong Zhao, Ran Ji, Siyuan An, et al.
- 日期：2026-11-25
- 分类：cs.CV, cs.AI, cs.LG, cs.MM
- 关键词：denoising
- arXiv：2611.34813v1

摘要：

Video generation models are increasingly evaluated as visual reasoners: given a first frame and a natural-language prompt, can the model produce the video in which the specified task is carried out? The paradigm is considered advantageous because the reasoning is native to the visual medium, unfolding directly in the frames rather than through language or code. Whether this native route is in fact the more reliable path to visual reasoning has not been tested against a symbolic alternative under the same conditions...

### 7. LiDAR Intensity Reconstruction with Limited Real Data: An Architecture Benchmark under Fixed-Epoch Training

- 方向：底层视觉
- 作者：Christopher M. Coovrey, Aniruddha Bora
- 日期：2026-11-25
- 分类：cs.CV, cs.LG
- 关键词：denoising
- arXiv：2611.34724v1

摘要：

Physics-derived simulation can supplement scarce real-world LiDAR intensity measurements, but its effectiveness depends on the learning architecture and the amount of real training data available. We benchmark nine neural architectures for LiDAR intensity reconstruction from depth, semantic labels, incidence angle, and material reflectance, using real SemanticKITTI and synthetic VoxelScape range-image data. All models follow a fixed 20-epoch protocol; this controls the number of training passes, not the computation...

### 8. Counting Beyond Frames: Codec Motion Tells Frozen Diffusion VLMs How Many

- 方向：底层视觉
- 作者：Zhuoqin Li, Jiayu Ding, Ge Li
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：denoising
- arXiv：2611.34657v1

摘要：

Counting how many times something happens is among the simplest questions about a video and among the hardest for video-language models, autoregressive and diffusion alike. The difficulty lies between the frames: a model samples only a few of them, while each repetition unfolds as movement in between. Video codecs already record this movement densely as block displacements, and codec-based video models use it to shape their visual input. We are the first to show that this motion provides direct evidence for the cou...

### 9. Motion Beyond Pixels: Learning Future Visual Representations for Object-Centric Dynamics

- 方向：底层视觉
- 作者：Chengzhi Zhao, Juelin Li, Zhennan Wang, Sheng Wang, Zhuoman Liu, Yuhao Lu, et al.
- 日期：2026-11-25
- 分类：cs.CV, cs.AI, cs.RO
- 关键词：denoising
- arXiv：2611.34644v1

摘要：

Many embodied world models predict future states in latent spaces optimized for RGB reconstruction, which do not explicitly prioritize object-level semantics and geometry relevant to motion generation. We present MotionRep, a visual representation world model that jointly generates future DINO representations and 3D object flow, coupling semantic and geometric information with object-centric dynamics. To make high-dimensional DINO features amenable to generative modeling, we introduce DINO-VAE, which combines tempo...

### 10. ChemoMAE: Self-Supervised Spectral Representation Learning Reveals Chemical Heterogeneity in Historical Wood

- 方向：底层视觉
- 作者：Ryuji Yamaguchi, Miyuki Matsuo
- 日期：2026-11-25
- 分类：cs.LG, cs.CV
- 关键词：denoising
- arXiv：2611.34581v1

摘要：

In historical timber buildings, multiple environmental factors act over centuries on wood whose chemical composition varies across anatomical regions, producing complex patterns of degradation. Understanding how timber members degrade is important for the effective conservation and restoration of historical buildings, yet the mechanisms underlying these patterns remain unclear. To investigate these mechanisms, we used self-supervised learning to establish a common basis for comparing specimens from timber members t...

### 11. Physics-Guided Generative Modelling of Oxy-Combustion Flame Images: From Conditional LSGANs to Denoising Diffusion Models

- 方向：底层视觉
- 作者：Imane Er-rabhi, Gorkem Oztarlik, Jean Caudal, Renaud Gaudron
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：denoising
- arXiv：2611.34568v1

摘要：

Validating industrial oxy-combustion burner designs traditionally requires costly experimental campaigns in which each operating condition is physically reproduced on an instrumented rig and imaged via OH* chemiluminescence, rendering iterative design exploration prohibitively slow. This work develops deep generative surrogate models that map a 15-dimensional vector of continuous operating parameters (thermal power, swirl numbers, momentum ratios, mixture fractions, etc.) directly to a $512\times64$ heat-release fl...

### 12. Score-based Black-box Attack via Adversarial Condition Guided Diffusion Model

- 方向：底层视觉
- 作者：Yuhang Chen, Chih-Hong Cheng, Kurt Debattista, Siddartha Khastgir, Xingyu Zhao
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：denoising
- arXiv：2611.34564v1

摘要：

Generative models enable unrestricted adversarial attacks that aim to fool classifiers while preserving the natural appearance and semantics of the original image. However, existing diffusion-based black-box attacks largely rely on transferability from surrogates, making their effectiveness sensitive to differences between surrogate and victim. Improving transferability can also distort semantic content and degrade image quality. Moreover, retaining the original prompt to preserve fidelity leaves the diffusion mode...

### 13. M$^{2}$AdaptVLA: Multimodal Memory-Augmented Vision-Language-Action Model with Predictive Test-Time Adaptation

- 方向：底层视觉
- 作者：Liufan Tan, Tong Wang, Yuehao Yin, Jian Chen, Yihang Yin, Ying Qu, et al.
- 日期：2026-11-25
- 分类：cs.RO, cs.CV
- 关键词：denoising
- arXiv：2611.34560v1

摘要：

Effective robotic manipulation calls for multimodal memory and rapid adaptation to shifts in contact dynamics. However, many existing policies, which retain either visual or wrench history, may miss key cues from the other modality. Moreover, even with wrench memory, fixed policies can struggle when contact conditions shift at deployment. To this end, we introduce M$^{2}$AdaptVLA, a vision-language-action model that integrates visual and wrench memories with predictive test-time adaptation. For visual memory, the m...

### 14. Semantic State Reading for Joint Image-Semantic Diffusion Transformers

- 方向：底层视觉
- 作者：Guanxi Lai, Zixuan Li, Zhiwei Li, Qi Li
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：denoising
- arXiv：2611.34279v1

摘要：

Pretrained visual representations improve diffusion-transformer training, yet exploiting both global context and local spatial structure requires deciding which semantic states to model and how to access them. We introduce Semantic State Reading (SSR), which jointly denoises image latents, a global CLS token encoding image-level context, and a compact patch state preserving spatial correspondence. SSR couples this global-local modeling with distinct reading paths: local states are fused with corresponding image tok...

### 15. TORE: Token-Wise Taylor Order Selection via Decomposed Residual Error Estimation for Diffusion Acceleration

- 方向：底层视觉
- 作者：Lei Tang, Baoquan Zhang, Yakun Zhang, Yunming Ye
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：denoising
- arXiv：2611.34261v1

摘要：

Diffusion models excel at image and video generation, but iterative denoising incurs substantial inference latency. Recent token-adaptive acceleration methods select Taylor prediction orders for the full-model residual using shallow-layer proxy scores. However, candidate orders are evaluated on these proxy features but used to predict the full-model residual, creating a proxy--target mismatch: the proxy-preferred order may not minimize residual prediction error. To address this mismatch, we propose \textbf{TORE} (\...

### 16. Weakly Conditioned Diffusion Model Augmentation for Prostate Segmentation

- 方向：底层视觉
- 作者：Chibike Ugbam, Muhammad Bilal, Jia Wu, Shafaq Murad, Rizwan Qureshi, Hazrat Ali
- 日期：2026-11-25
- 分类：eess.IV, cs.AI, cs.CV
- 关键词：denoising
- arXiv：2611.34230v1

摘要：

Deep learning models for prostate MRI segmentation often struggle to generalize when trained on limited heterogeneous data, leading to boundary errors and over-segmentation. We present an augmentation framework using mask-conditioned synthetic and diverse T2-weighted MRI volumes to improve boundary precision and reduce over-segmentation. We employ a 2.5D weakly mask-conditioned denoising diffusion probabilistic model (DDPM) via channel concatenation. The diffusion model conditions on stacks of adjacent binary masks...

### 17. Loop4D: Embodied World Modeling with 4D VAEs and Looped Diffusion Transformers

- 方向：视频处理
- 作者：Gen Li, Fan Luo, Mengjun Lin, Shu Han, Bohan Li, Hao Zhao
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：video compression
- arXiv：2611.34199v1

摘要：

Predicting the outcomes of robotic manipulation requires modeling both visual appearance and evolving 3D geometry. This poses two challenges: video compression can obscure fine-grained robot motion, while jointly predicting RGB and geometry demands sufficient generative capacity. We introduce Loop4D, a framework that addresses these challenges through motion-preserving 4D representations and recurrent generative refinement. Our 4D VAE encodes RGB and pointmap sequences into compact spatiotemporal latents while pres...

### 18. Non-Linear Motion from Two Frames: Cubic Hermite Trajectories for Video Frame Interpolation

- 方向：视频处理
- 作者：Md Rifat Ur Rahman, Md Abtahi Majeed Chowdhury, Md Sakib Hossain Shovon, Jaesik Choi, Mohammad Ali Moni
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：frame interpolation
- arXiv：2611.34143v1

摘要：

Two-frame video frame interpolation commonly resamples endpoint optical flow by the query time, which selects a constant-velocity straight-line path even though the same endpoint displacement is compatible with many intermediate trajectories. We present HermiteVFI, which replaces independent query-time motion prediction with one explicit continuous trajectory per pixel. The measured endpoint displacement fixes the two trajectory positions, while two latent endpoint derivatives learned from the frame pair control th...

### 19. Spe3DUp: Faithful Trajectory Distillation for Fast Image-to-3D Generation

- 方向：底层视觉
- 作者：Liangchao Xu, Jiaye Fu, Youtian Lin, Feihu Zhang, Yao Yao
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：denoising
- arXiv：2611.34141v1

摘要：

Recent 3D generative models can produce high-quality meshes with complex structures and fine geometric details, with broad applications in games, film, and digital design. However, high-quality generation typically relies on long multi-step sampling processes that repeatedly evaluate large networks, leading to long inference times. At the same time, reference-driven tasks such as game-asset reconstruction and product digitization demand close correspondence to the input image: generated geometry must faithfully rec...

### 20. Exploring the Design Factors of Pixel-space Diffusion

- 方向：底层视觉
- 作者：Mang Ning, Le Zhang, Albert Ali Salah, Itir Onal Ertugrul, Jintao Zhang
- 日期：2026-11-25
- 分类：cs.CV, cs.LG
- 关键词：denoising
- arXiv：2611.34093v1

摘要：

In this paper, we introduce EiT by exploring the key design factors of pixel-space diffusion from three perspectives: model architecture, representation, and frequency domain. Inspired by Denoising Autoencoders (DAE) which perform denoising through a bottleneck, we construct a U-shaped pixel diffusion transformer that performs explicit compression along the channel dimension. In terms of representation, we find that both pixel and latent diffusion transformers exhibit a three-stage representation dynamics across la...

### 21. SIA: Selective Image Analogy

- 方向：底层视觉
- 作者：Amirhossein Alimohammadi, Kian Izadpanah, Bardiya Kariminia, Yiorgos Chrysanthou, Ali Mahdavi-Amiri
- 日期：2026-11-25
- 分类：cs.CV, cs.GR
- 关键词：denoising
- arXiv：2611.33894v1

摘要：

Image analogy transfers a demonstrated transformation from a before/after pair (A, A') to a new query image B. Existing methods assume all changes in (A, A') should be fully transferred, limiting flexibility when users want only a subset of the demonstrated edits. We introduce Selective Image Analogy (SIA), a new setting where a single demonstration pair encodes multiple edits, and the user selects at inference time which edits to apply to B. To support this, we curate a multi-edit analogy dataset with full-edit an...

### 22. LayoutRecall: Preserving Appearance in Multi-Round 3D Layout-Controlled Image Editing

- 方向：底层视觉
- 作者：Yankuan Chi, Xin Lin, Baihan Yang, Yuheng Liu, Jason Li, Truong Nguyen
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：denoising
- arXiv：2611.33885v1

摘要：

3D layout-controlled image editing gives users explicit control over object placement and camera viewpoint. In a sequence of edits, however, the latest image can lose the appearance of an object when it is occluded or leaves view. The target layout specifies where the object should reappear, while its appearance must be recovered from earlier observations. We introduce LayoutRecall, a multi-round editor that stores and reuses appearance in the local coordinate systems of 3D boxes. Box-Surface Latent Memory retains...

### 23. PRISM: Perceptual Rate-Controllable Extreme Image Compression with Visual State-Space Models

- 方向：底层视觉
- 作者：Md Adnan Faisal Hossain, Fengqing Zhu
- 日期：2026-11-25
- 分类：eess.IV, cs.CV
- 关键词：image compression
- arXiv：2611.33839v1

摘要：

Generative codecs built on pretrained diffusion priors achieve high perceptual quality at ultra-low bitrates (below 0.05 bpp). However, most methods still require a separate model for each bitrate, and offer no control over the amount of detail synthesized. Their rate efficiency also depends on the entropy model, where Mamba-based state-space models (SSMs) have recently improved autoregressive context modeling. However, conventional SSM scans are not aligned with the decoding order, and each decoding pass restarts...

### 24. DriftWAM: Faster World-Action Models via Action-Aware Video Drifting

- 方向：底层视觉
- 作者：Minyang Li, Siyu Xu, Yunke Wang, Ying-Cong Chen, Chang Xu, Daochang Liu
- 日期：2026-11-25
- 分类：cs.CV, cs.RO
- 关键词：denoising
- arXiv：2611.33797v1

摘要：

World-action models (WAMs) unify future video prediction and action generation for robotic control, but their reliance on iterative denoising incurs substantial inference costs. Distilling these models into few-step generators offers a promising route to efficient deployment, yet maintaining task performance under aggressive step reduction remains challenging. Existing methods rely on point-wise trajectory consistency distillation, which pursues high visual fidelity while leaving downstream action information unexp...

### 25. What Is Redundant at High Resolution? Efficient Attention and Feed-Forward Design for All-in-One Image Restoration

- 方向：底层视觉
- 作者：Dongheon Lee, DongJae Lee, Sewhan Chun, Chanseul Cho, Youngwook Kim, Youngmin Ro, et al.
- 日期：2026-11-25
- 分类：cs.CV, cs.AI
- 关键词：image restoration
- arXiv：2611.33636v1

摘要：

Multi-scale architectures are widely adopted in all-in-one image restoration (AIO-IR) to capture larger-scale context at low-resolution stages and refine details at high-resolution (HR) stages. However, processing spatially large feature maps at HR stages incurs substantial computational costs and memory traffic, making efficient HR processing challenging. To address this challenge, we propose High-resolution Global-Local Restoration (HiGLR), an efficient multi-scale AIO-IR network grounded in an analysis of spatia...

### 26. LLMVC: Large Language Model-Guided Generative Video Compression

- 方向：视频处理
- 作者：Lebin Zhou, Zhenghao Chen, Nam Ling, Wei Wang, Wei Jiang
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：video compression
- arXiv：2611.33580v1

摘要：

Recent generative video methods achieve strong perceptual compression by encoding videos into compact latent representations and reconstructing them with powerful generative decoders. However, visual encoders must compress both high-level semantics and dense visual details into a unified latent space, which complicates entropy coding and decoding and may cause semantic drift under aggressive compression. In this work, we propose Large Language Model-Guided Video Compression (LLMVC), which leverages the summarizatio...

### 27. ProPolar: Progressive Polar Decomposition for Implicit Neural Representations

- 方向：底层视觉
- 作者：Pureum Kim, Younggeon Ryu, Dongyoon Lee, Hae Beom Lee, Kyong Hwan Jin
- 日期：2026-11-25
- 分类：cs.CV
- 关键词：image super-resolution
- arXiv：2611.33567v1

摘要：

Implicit neural representations (INRs) capture global low-frequency structure during the early stage of training and then refine localized high-frequency details, afterwards. However, standard optimizers are agnostic to the coarse-to-fine learning behavior of INRs. Such optimizers accumulate a gradient matrix in momentum buffer and retain components misaligned with the dominant low-frequency directions in the early stage. We propose a progressively growing rank scheduler and a rank-aware learning-rate scheduler for...

### 28. Measuring and Predicting Image-Token Repair Boundaries in Vision-Language Models

- 方向：底层视觉
- 作者：Vishal Bhutani, Prasang Gupta, Sumanth Chundru, Kevin Paul
- 日期：2026-11-24
- 分类：cs.CV, cs.CL
- 关键词：image restoration
- arXiv：2611.33388v1

摘要：

Degraded images make vision-language models answer wrongly. Using synthetic paired blur, noise, and low light, we trace which clean image states can still repair those answers from the vision encoder through the language model. In four encoder models, 12 to 23 ranked tokens recover half of the full-patch effect, whereas random orders require four to fifteen times as many; encoder-free Gemma needs 22.2 versus 53.1. Full-block repair expires at a model-specific language-model crossing. The matched reverse-direction i...

### 29. DreamTour: Layout Steering for Training-Free World Exploration

- 方向：底层视觉
- 作者：Srikumar Sastry, Meher Gitika Karumuri, Chenqi Li, Sarosij Bose, Mellon Zhang, Allen Tu, et al.
- 日期：2026-11-24
- 分类：cs.CV
- 关键词：denoising
- arXiv：2611.33378v1

摘要：

Video diffusion and world models generate plausible videos but do not reliably match the requested camera direction and travel distance. We present DreamTour, a training-free framework that generates camera tours from a single image with more accurate control over camera motion. DreamTour first uses a frozen image inpainting prior to extend the photograph beyond its original field of view while preserving the input pixels. Depth-based rendering of this extended scene along the requested camera path produces approxi...

### 30. JetDiffusion: Pushing the Speed Limits of Video Generation with NVFP4 Sparse Attention

- 方向：底层视觉
- 作者：Yulun Wu, Zihan Min, Minshen Zhang, Kaiqin Kong, Ji Xie, Will Lin, et al.
- 日期：2026-11-24
- 分类：cs.CV, cs.LG
- 关键词：denoising
- arXiv：2611.33268v1

摘要：

Attention over long sequences is a major computational bottleneck in video generation, which can be alleviated through sparsity and low-bit quantization. We propose JetDiffusion, a video generation system built on trainable Video Sparse Quantized Attention (VSQA), with custom inference kernels that combine native NVFP4 computation and kernel fusion. At 90% sparsity, VSQA accelerates attention by 8-29x compared with FlashAttention on different hardwares. To further accelerate video generation, we combine VSQA with N...

## 关键词配置

本期筛选来自仓库 `config.yaml`。如果希望增加方向，可以在 `keywords` 下新增分组和 `filters`。

Markdown 文件：`2026-11-29-low-level-vision-video-papers.md`
