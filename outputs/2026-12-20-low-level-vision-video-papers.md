---
title: 2026-12-20｜底层视觉与视频论文速览
author: AI论文助手
digest: 每周自动抓取 arXiv 计算机视觉方向论文，筛选底层视觉与视频处理相关工作，并汇总摘要、链接与关键词。
cover: ../images/cover.png
---

# 2026-12-20｜底层视觉与视频论文速览

生成时间：2026-12-20

本期从 arXiv cs.CV 最新论文中按关键词筛选，覆盖底层视觉、视频处理相关方向。共收录 30 篇，排序优先考虑关键词命中数量，其次参考提交时间。

## 快速列表

1. 底层视觉｜A Benchmark and Physics-Aware Framework for Joint UAV Low-Light Enhancement and Deblurring with Flight-State Priors｜2026-12-16
2. 底层视觉｜Variational Neural Networks: A Unified Framework to Turn Variational Models into Deep Neural Networks｜2026-12-17
3. 底层视觉｜Unpaired Image Denoising via Iterative Multi-Mask Distillation｜2026-12-17
4. 底层视觉｜Hyperspectral Image Restoration with Co-Regularization of Frequency-Specialized Diffusion and Adaptive Graph Group Sparsity｜2026-12-16
5. 底层视觉｜FF-AdaIR: Fidelity-First Training for Real-World All-in-One Image Restoration｜2026-12-15
6. 视频处理｜OFIM: An Optical Flow-Driven Frame Interpolation Model for Infrared-Visible Video Fusion｜2026-12-15
7. 底层视觉｜Rethinking Classical Priors in Deep Microscopy Super-Resolution: A Hypothesis-Driven Analysis｜2026-12-15
8. 底层视觉、顶会论文｜Beyond Plausible Motion: Interaction-Feedback Optimization for Scene-Aware Human Motion Generation｜2026-12-15
9. 顶会论文｜Argonaut: Evidence-Aware Multimodal Scenario Mining for Autonomous Driving｜2026-12-14
10. 底层视觉、视频处理｜SliderField: Fast Dense Sliders via Gaussian Random Fields｜2026-12-14
11. 底层视觉｜PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models｜2026-12-17
12. 底层视觉｜DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network｜2026-12-17
13. 底层视觉｜When Should Drones Detect Objects Onboard? The Impact of Link Degradation｜2026-12-17
14. 底层视觉｜OptLoop: Joint Step-and-Loop Allocation for Looped Diffusion Transformers｜2026-12-17
15. 底层视觉｜PLD-Tooth: Prior-Guided Latent Diffusion for 3D Tooth Reconstruction from Panoramic Radiograph and Crown｜2026-12-17
16. 底层视觉｜GenLoop: Adaptive Looped Diffusion Transformer for Video Generation｜2026-12-17
17. 视频处理｜Compress What You Can't Predict: Compressing Long Fixed-Camera Videos with a Learned Scene Prior｜2026-12-17
18. 底层视觉｜Zero-Shot Document Image Quality Assessment from a Vision-Language Model's Internal States｜2026-12-17
19. 底层视觉｜PixelPrism: Efficient High-Res Pixel Diffusion with High-Fidelity Preview｜2026-12-16
20. 底层视觉｜You Only Denoise Once: $L_1$ Fine-Tuning for One-Step Action Prediction in World Action Models｜2026-12-16
21. 视频处理｜OccSum: Occurrence-Based Keyframe Selection for Video Summarization｜2026-12-16
22. 底层视觉｜Phase2Patch: Self-Supervised Denoising via Cardiac Quasi-Periodicity in Retinal and Choroidal Laser Doppler Holography｜2026-12-16
23. 底层视觉｜AquaMamba: Physics-Guided Residual Learning for Underwater Image Enhancement｜2026-12-16
24. 底层视觉｜The Unified IQA Benchmark: a common scale, ceilings and evaluation by components for full-reference image quality datasets｜2026-12-16
25. 底层视觉｜Low-COSDD: Unsupervised Denoising for Low-Intensity Microscopy｜2026-12-16
26. 底层视觉｜Adaptive Knot Quantization with Usage-Weighted Error for Efficient Look-Up Table Compression in Image Super-Resolution｜2026-12-16
27. 底层视觉｜RAPID: Efficient RAW Noise Synthesis via Physics-Initialized Dynamics for Low-Light Denoising｜2026-12-16
28. 底层视觉｜DTS2: A Decoupled Two-Stage Semantic Alignment Framework for Nighttime Infrared and Visible Image Fusion｜2026-12-16
29. 底层视觉｜Demand-Aware Mixed Resolution Diffusion for Scene Text Image Restoration｜2026-12-16
30. 底层视觉｜Geometry-Conditioned Post-Training: Teaching Diffusion Priors to Use Exact Measurement Geometry in Inverse Problems｜2026-12-15

## 论文摘要

### 1. A Benchmark and Physics-Aware Framework for Joint UAV Low-Light Enhancement and Deblurring with Flight-State Priors

- 方向：底层视觉
- 作者：Ronghua Xu, Jin Xie, Jing Nie, Jiale Cao, Yanwei Pang
- 日期：2026-12-16
- 分类：cs.CV
- 关键词：denoising、deblurring、low-light enhancement
- arXiv：2612.26193v1

摘要：

Low-light UAV imaging couples insufficient illumination with motion blur, as longer exposures amplify motion blur and produce spatially varying blur governed by viewing geometry and flight states. Despite advances in joint low-light enhancement and deblurring, UAV-specific benchmarks remain scarce, and existing restoration methods largely overlook readily available flight states. We introduce UAV-DarkBlur, the first benchmark for joint low-light enhancement and deblurring of UAV images with frame-aligned flight log...

### 2. Variational Neural Networks: A Unified Framework to Turn Variational Models into Deep Neural Networks

- 方向：底层视觉
- 作者：Xue-Cheng Tai, Hao Liu, Jean-Michel Morel, Raymond H. Chan
- 日期：2026-12-17
- 分类：cs.CV
- 关键词：image denoising、denoising
- arXiv：2612.28323v1

摘要：

We propose VNNs (Variational Neural Networks), a principled framework for converting variational models into deep neural network architectures. Starting from a variational formulation with a data-fidelity term, regularizer, and feasibility constraint, we associate it with a gradient-flow-style optimal control problem augmented with learnable linear control variables and, optionally, data-adaptive parameters in any term of the model. We then derive an operator-splitting algorithm to solve the resulting controlled gr...

### 3. Unpaired Image Denoising via Iterative Multi-Mask Distillation

- 方向：底层视觉
- 作者：Chenglong Bao, Zuowei Shen, Hui Zhang, Yihang Zou
- 日期：2026-12-17
- 分类：cs.CV
- 关键词：image denoising、denoising
- arXiv：2612.27876v1

摘要：

Unpaired image denoising alleviates the practical challenge of acquiring accurately aligned clean-noisy image pairs, but the correspondence between clean and noisy images remains unidentifiable. Building on a probabilistic graphical model, we construct realistic pseudo-pairs in both the clean and noisy domains to enable efficient denoiser training. We further introduce a multi-mask strategy to mitigate the effects of imperfect synthetic samples on denoiser training and provide a theoretical analysis supporting its...

### 4. Hyperspectral Image Restoration with Co-Regularization of Frequency-Specialized Diffusion and Adaptive Graph Group Sparsity

- 方向：底层视觉
- 作者：Yifan Cai, Ting Hu, Zhe Li, Jinchao Feng, Xiaobin Zhao, Nanrun Zhou, et al.
- 日期：2026-12-16
- 分类：cs.CV
- 关键词：image restoration、denoising
- arXiv：2612.25868v1

摘要：

Combination of handcrafted prior and diffusion model have shown promising prospects for restoring hyperspectral images (HSIs) corrupted by mixed noises, such as Gaussian, stripe, and impulse noise. However, image loss and noise residue remain a challenge. For better noise removal and image preservation, a frequency-specialized diffusion and adaptive graph group sparsity co-regularized HSI restoration method (FSD-AG$^2$S) is proposed under subspace decomposition. Specifically, an efficient frequency-specialized diff...

### 5. FF-AdaIR: Fidelity-First Training for Real-World All-in-One Image Restoration

- 方向：底层视觉
- 作者：Qirui Chen, Jinyuan Chen, Jun Zhang
- 日期：2026-12-15
- 分类：eess.IV, cs.AI, cs.CV, cs.GR, cs.LG
- 关键词：image restoration、deblurring
- arXiv：2612.24556v1

摘要：

Real-world restoration rarely comes with a label. A deployed model must undo blur, low light, haze, rain, or snow without being told which of them it is facing. This paper describes our solution to the second LoViF all-in-one restoration challenge, which ranks submissions by $\mathit{Final} = \mathrm{PSNR}_Y + 10\cdot\mathrm{SSIM}_Y - 5\cdot\mathrm{LPIPS}$. That weighting has an arithmetic consequence we build the whole method around. One dB of PSNR buys as much score as 0.2 LPIPS, so generative texture synthesis t...

### 6. OFIM: An Optical Flow-Driven Frame Interpolation Model for Infrared-Visible Video Fusion

- 方向：视频处理
- 作者：Xinyang Deng, Zeyu Wang, Kedi Lyu
- 日期：2026-12-15
- 分类：cs.CV, cs.AI
- 关键词：video interpolation、frame interpolation
- arXiv：2612.24024v1

摘要：

Infrared-visible video fusion (IVVF) combines infrared thermal information and visible textures into fused videos. However, existing IVVF methods cannot generate fused frames when both source modalities are missing. Directly applying RGB video interpolation faces two challenges: (1) RGB interpolation methods may blur thermal boundaries and oversmooth temporal variations, especially under consecutive frame loss; and (2) fused frames lack unique physical ground truth because their appearance depends on the fusion alg...

### 7. Rethinking Classical Priors in Deep Microscopy Super-Resolution: A Hypothesis-Driven Analysis

- 方向：底层视觉
- 作者：Debasish Dutta, Deepjyoti Chetia, Sanjib Kr. Kalita
- 日期：2026-12-15
- 分类：cs.CV
- 关键词：image super-resolution、denoising
- arXiv：2612.23905v1

摘要：

Microscopy image super-resolution has increasingly utilized deep learning techniques to address the limitations of diffraction-limited optics and poor signal-to-noise ratios. Recent studies have examined hybrid frameworks that integrate classical approaches, such as deconvolution and denoising algorithms, into deep learning pipelines, driven by their interpretability and grounding in imaging physics. However, the practical effectiveness of these combinations remains unclear. This study critically assesses how class...

### 8. Beyond Plausible Motion: Interaction-Feedback Optimization for Scene-Aware Human Motion Generation

- 方向：底层视觉、顶会论文
- 作者：Haohan Zhang, Xingyu Dai, Chenghao Xu, Yukuan Min, Xu Yang, Cheng Deng
- 日期：2026-12-15
- 分类：cs.CV
- 关键词：denoising、CVPR
- arXiv：2612.23561v1

摘要：

Human-scene interaction (HSI) synthesis aims to generate natural human motion that accomplishes intended actions while respecting scene geometry. However, motions that resemble reference trajectories may still miss target surfaces, intersect surrounding objects, or accumulate errors during long-term generation. We propose SceneIFO, a scene-aware continuous motion generation framework that learns from the interaction outcomes of its own trajectories. SceneIFO combines a masked autoregressive motion prior with condit...

### 9. Argonaut: Evidence-Aware Multimodal Scenario Mining for Autonomous Driving

- 方向：顶会论文
- 作者：Zhijie Qiao, Xiangzhong Ye, Kunda Yang, Jiawei Wang, Henry X. Liu
- 日期：2026-12-14
- 分类：cs.CV, cs.ET
- 关键词：CVPR 2026、CVPR
- arXiv：2612.23374v1

摘要：

Scenario mining retrieves events of interest from large collections of multimodal autonomous vehicle (AV) driving logs. Existing methods struggle to identify and evaluate the evidence required by open-ended natural-language queries with sufficient accuracy and efficiency. To address this limitation, we present Argonaut, an evidence-aware framework for natural-language scenario mining. In Argonaut, a large language model planner identifies the evidence required by each query and selects the appropriate retrieval pat...

### 10. SliderField: Fast Dense Sliders via Gaussian Random Fields

- 方向：底层视觉、视频处理
- 作者：Yu Duan, Silong Yong, Soo Ye Kim, Yilin Wang, Zhixin Shu, Tianyu Wang, et al.
- 日期：2026-12-14
- 分类：cs.CV, cs.LG
- 关键词：denoising、frame interpolation
- arXiv：2612.22682v1

摘要：

Dense sliders give a user fine-grained continuous control of the strength of an edit, such as the age of a face or the speed of a motion in a video. Existing slider methods, however, render every strength as a separate generation, which makes a slider many times more expensive than a single edit. We observe that this computation is highly redundant: the frames of a slider differ only in the strength, and the velocity predicted by the network varies smoothly along the strength as well as along the denoising steps. S...

### 11. PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models

- 方向：底层视觉
- 作者：Zhongjing Du, Xuehan Hou, Lei Zhu, Xiao Chen, Yuxuan Chen, Zhihao Li, et al.
- 日期：2026-12-17
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.29356v1

摘要：

Feature caching accelerates Diffusion Transformers (DiTs) by reusing or forecasting internal features across denoising steps, but the placement of the few steps that are still fully computed, the cache schedule, is usually set by fixed intervals or by generic feature distances. Both criteria are blind to what is changing in the image and can skip the brief window in which global structure first forms; the resulting errors are never repaired by later steps. We identify this window spectrally: phase-swap and perturba...

### 12. DualWM: Feature-Space Planning and Video Generation from a Single Diffusion Network

- 方向：底层视觉
- 作者：Jai Bardhan, Elizaveta Isianova, Josef Sivic, Vladimir Petrik
- 日期：2026-12-17
- 分类：cs.RO, cs.CV, cs.LG
- 关键词：denoising
- arXiv：2612.29191v1

摘要：

Feature-space world models predict image features that a planner can compare with a goal image, but they do not generate video. Video diffusion world models generate video, but need tens of denoising steps per prediction, too many for a planner that compares thousands of candidates. We show that one network can be both a feature-space world model, for planning, and a video world model, for generation. First, we introduce DualWM, a video diffusion world model that also predicts the features of a vision foundation mo...

### 13. When Should Drones Detect Objects Onboard? The Impact of Link Degradation

- 方向：底层视觉
- 作者：Goran Muric, Matthew Michelson, Adrien Bibal, Steven Minton
- 日期：2026-12-17
- 分类：cs.CV
- 关键词：image compression
- arXiv：2612.29190v1

摘要：

Unmanned aerial vehicles (UAVs) can detect objects onboard or send their images to a ground station that runs a larger model. Limited bandwidth can require heavy image compression, while interference or jamming in contested environments can interrupt delivery. We wanted to find the point at which a drone should rely on its onboard model instead of sending images to the ground. Using aerial imagery and simulated radio links, we estimated how large a transmitted image must be for ground detection to match onboard acc...

### 14. OptLoop: Joint Step-and-Loop Allocation for Looped Diffusion Transformers

- 方向：底层视觉
- 作者：Jin Li, Yueye Yang, Tao Chen, Saikun Sun, Chenhui Wu
- 日期：2026-12-17
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.28420v1

摘要：

Looped diffusion transformers repeat shared blocks at each denoising step, so acceleration can either skip steps via velocity reuse or reduce loop counts. Profiling Looped-DiT shows that fixed overhead outside the loop and straight middle trajectories make skipping incur far less error per millisecond than truncating loops at moderate budgets. Mixed loop counts help when tight budgets leave few active steps. We introduce OptLoop, a training-free offline scheduler guided by a discrete ODE error bound. Specifically,...

### 15. PLD-Tooth: Prior-Guided Latent Diffusion for 3D Tooth Reconstruction from Panoramic Radiograph and Crown

- 方向：底层视觉
- 作者：Yaqian Liang, Baidong Zhao, Shaofeng Wang, Hongxia Deng, Yanwen Guo
- 日期：2026-12-17
- 分类：cs.CV, cs.AI
- 关键词：denoising
- arXiv：2612.28237v1

摘要：

Reconstructing accurate 3D tooth geometry from panoramic radiographs is clinically important yet highly challenging, as panoramic imaging provides ambiguous 2D projections with severe overlap and limited depth information. Existing methods typically learn a direct mapping from panoramic radiographs to 3D tooth shapes, making it difficult to recover anatomically plausible tooth geometries from such ambiguous observations. To address this challenge, we propose \textbf{PLD-Tooth}, a prior-guided latent diffusion frame...

### 16. GenLoop: Adaptive Looped Diffusion Transformer for Video Generation

- 方向：底层视觉
- 作者：Shuyao Shang, Qiushi Yang, Zihao Wang, Xiaoyuan Zhang, Lin Song, Haoyang Huang, et al.
- 日期：2026-12-17
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.28061v1

摘要：

Denoising difficulty in video generation varies substantially across steps, yet existing methods typically rely on uniform per-step computation or rigid stage-wise switching, limiting the flexibility of computation allocation. To address this limitation, we propose GenLoop, a Looped Video DiT framework that dynamically allocates computational depth according to the evolving generation state. We first construct a multi-exit Looped Video DiT and train it with Progressive Multi-Exit Distillation (PMD) to enable reliab...

### 17. Compress What You Can't Predict: Compressing Long Fixed-Camera Videos with a Learned Scene Prior

- 方向：视频处理
- 作者：Finn Eitreim, Konnor Kooi, Sean Allesina-McGrory, Scott Wehrwein
- 日期：2026-12-17
- 分类：cs.CV, cs.MM
- 关键词：video compression
- arXiv：2612.27955v1

摘要：

We study a restricted case of video compression, focusing on long, fixed-camera streams such as those captured by webcams and security cameras. When captured over long periods of time, these streams have unique redundancies and predictable structure not shared by general videos, which have been the focus of most recent compression research. In this work, we propose a generative scene prior, available to both the encoder and decoder, that predicts appearance based on diurnal and seasonal trends, leaving the compress...

### 18. Zero-Shot Document Image Quality Assessment from a Vision-Language Model's Internal States

- 方向：底层视觉
- 作者：Gwang Gook Lee, Jay Mohta, Kenan Emir Ak, Yan Xu, Dimitrios Dimitriadis
- 日期：2026-12-17
- 分类：cs.CV, cs.AI
- 关键词：image quality assessment
- arXiv：2612.27669v1

摘要：

Document Image Quality Assessment (DIQA) estimates how readable a captured document page is. Existing methods score the image itself, with handcrafted features from the pixels, a quality regressor trained on labels, or a vision-language model (VLM) prompted to rate the image. Instead of scoring the image, we ask the model to read the page and judge the reliability of that transcription from the model's own internal signals as it generates it. We hypothesize that a VLM asked simply to transcribe a page already encod...

### 19. PixelPrism: Efficient High-Res Pixel Diffusion with High-Fidelity Preview

- 方向：底层视觉
- 作者：Lehan Yang, Haitian Zheng, Zhifei Zhang, Daniel Lin, Yiwei Hu, Xin Lin, et al.
- 日期：2026-12-16
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.27478v1

摘要：

Pixel diffusion models are strong text-to-image generators with high pixel-level fidelity. However, most of them have not sufficiently addressed efficient high-resolution generation, and this inefficiency is more severe in practice, as a user may try several prompts and seeds but intend to keep only the most desirable image. Existing solutions either use larger image patches, which lose fine detail, or upsample a low-resolution sample in a separate stage, which changes the desired content or adds little detail. We...

### 20. You Only Denoise Once: $L_1$ Fine-Tuning for One-Step Action Prediction in World Action Models

- 方向：底层视觉
- 作者：Haodong Li, Shaoteng Liu, Wei Huang, Tianyu Wang, Chongjian Ge, Shuai Yang, et al.
- 日期：2026-12-16
- 分类：cs.RO, cs.CV
- 关键词：denoising
- arXiv：2612.27170v1

摘要：

Recent advances in world action models (WAMs) have reduced the time spent on future imagination at inference. Yet many of these methods still retain iterative action denoising, which is becoming a major bottleneck of WAMs' inference efficiency. Simply reducing action denoising to one step can substantially degrade task success. We introduce L1FT ($L_1$-based one-step fine-tuning), a simple fine-tuning recipe that turns pretrained WAMs from iterative action denoising to one-pass prediction. L1FT directly supervises...

### 21. OccSum: Occurrence-Based Keyframe Selection for Video Summarization

- 方向：视频处理
- 作者：Zhengyang Lu, Shirin Salehi, Paul Zheng, Anke Schmeink
- 日期：2026-12-16
- 分类：cs.CV
- 关键词：video compression
- arXiv：2612.27054v1

摘要：

Video summarization seeks compact keyframes that retain content and temporal organization across a video. We introduce OccSum, a training-free framework that constructs reusable video memory to organize video scenes and extract keyframes for downstream question answering. Two-stage HDBSCAN groups frozen visual descriptors without prescribing the cluster count. Temporal decomposition then forms occurrences: continuous appearances of each visual group on the sampled timeline. Occurrence representatives are supplement...

### 22. Phase2Patch: Self-Supervised Denoising via Cardiac Quasi-Periodicity in Retinal and Choroidal Laser Doppler Holography

- 方向：底层视觉
- 作者：Yangxufeng Ou, Marius Dubosc, Xiaomi Zhou, Edwin Carlinet, Nicolas Boutry, Thierry Géraud, et al.
- 日期：2026-12-16
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.27019v1

摘要：

Laser Doppler Holography (LDH) is an emerging interferometric imaging technique of the choroid and the retina, that captures the dynamic behavior of blood flow with high temporal resolution, enabling quantitative assessment of retinal hemodynamics. It relies on a high acquisition frame rate (37 kHz) with a low exposure time, making each individual rendered frames strongly subjected to noise. This disturbs vascular signals and their analysis, especially for small vessels, which may be hardly visible with a signal al...

### 23. AquaMamba: Physics-Guided Residual Learning for Underwater Image Enhancement

- 方向：底层视觉
- 作者：Shivarth Rai, Tejeswar Pokuri
- 日期：2026-12-16
- 分类：cs.CV
- 关键词：image enhancement
- arXiv：2612.26991v1

摘要：

Underwater imagery suffers from severe degradation, including color distortion, low contrast, and blurred details. While recent State Space Models (SSMs) offer linear complexity and global receptive fields for image enhancement, they struggle in aquatic environments due to a lack of physical grounding and the spatial continuity problem, where continuous 1D scanning blurs sharp boundaries. In this paper, we propose AquaMamba, a novel architecture that reframes underwater restoration as physics-guided residual learni...

### 24. The Unified IQA Benchmark: a common scale, ceilings and evaluation by components for full-reference image quality datasets

- 方向：底层视觉
- 作者：Nuria Alabau-Bosque, Jorge Vila-Tomás, Pablo Hernández-Cámara, Paula Daudén-Oliver, Raúl Santos-Rodríguez, Alexander Hepburn, et al.
- 日期：2026-12-16
- 分类：cs.CV
- 关键词：image quality assessment
- arXiv：2612.26873v2

摘要：

Full-reference image quality assessment (IQA) metrics are typically trained and compared with one correlation per dataset, which hides differences in scale, viewing geometry, measurement noise and overlap between training and test data. We present the Unified IQA Benchmark (UIB), which treats 14 subjective datasets as measurements of one quantity, guided by perceptual sensitivity. Without new experiments, eight datasets with a true zero at the undistorted reference (17,446 distorted images, 79 distortion types and...

### 25. Low-COSDD: Unsupervised Denoising for Low-Intensity Microscopy

- 方向：底层视觉
- 作者：Benjamin Salmon, Claire Gizowski, Oliver Hahn, Jan Funke
- 日期：2026-12-16
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.26863v1

摘要：

Unsupervised deep learning-based denoisers can accurately remove microscopy noise with only unpaired, noisy training images. To that end, an explicit noise model is trained within an image reconstruction task, which incentivises a separation of noise and signal. Existing noise models assume pixel intensities to be continuous, unbounded random variables, which is reasonable for high-photon settings. However, we find that for low-intensity settings, which would arguably benefit most from denoising, this assumption le...

### 26. Adaptive Knot Quantization with Usage-Weighted Error for Efficient Look-Up Table Compression in Image Super-Resolution

- 方向：底层视觉
- 作者：Yuheng Xu, Jie Liu, Tong Lu
- 日期：2026-12-16
- 分类：cs.CV
- 关键词：image super-resolution
- arXiv：2612.26217v1

摘要：

Look-Up Table (LUT) based methods have emerged as a promising paradigm for efficient image super-resolution by replacing expensive convolution operations with fast memory lookups. However, the storage requirements of LUT-based models remain a critical bottleneck for deployment on resource-constrained edge devices. The state-of-the-art LUT-based method, ShiftLUT, uses Error-bounded Adaptive Sampling (EAS) to compress individual LUTs by selecting a uniform sampling stride under a per-LUT error tolerance, but its unif...

### 27. RAPID: Efficient RAW Noise Synthesis via Physics-Initialized Dynamics for Low-Light Denoising

- 方向：底层视觉
- 作者：Kaifeng Pang, Soumendu Majee, Seok-Jun Lee, Hamid Rahim Sheikh
- 日期：2026-12-16
- 分类：eess.IV, cs.CV
- 关键词：denoising
- arXiv：2612.25853v1

摘要：

Realistic noise synthesis enables scalable training of low-light RAW denoisers by generating training pairs from clean images, reducing the need for costly paired image acquisition. However, conventional physics-based approaches may fail to capture complex sensor noise, while diffusion-based methods are computationally expensive when generating large synthetic datasets. We propose RAPID, an efficient generative framework for RAW noise synthesis with Physics-Initialized Dynamics. RAPID uses conditional flow matching...

### 28. DTS2: A Decoupled Two-Stage Semantic Alignment Framework for Nighttime Infrared and Visible Image Fusion

- 方向：底层视觉
- 作者：Ziyang Liu, Hui Li, Chunyang Cheng, Zhongwei Shen, Xiaoqing Luo, Gulimila Kezierbieke, et al.
- 日期：2026-12-16
- 分类：cs.CV
- 关键词：low-light enhancement
- arXiv：2612.25844v1

摘要：

Constrained by the scarcity of paired low-light and normal-light images in the infrared and visible image fusion domain, existing nighttime image fusion methods often rely on unsupervised strategies, frequently leading to color distortion and detail loss. To address this issue, We propose a Decoupled Two-Stage Semantic Alignment Framework. First, we design a Decoupled Two-Stage Semantic Alignment mechanism (DTS2). In Stage 1, a visible encoder is trained on low-light enhancement datasets to restore details and supp...

### 29. Demand-Aware Mixed Resolution Diffusion for Scene Text Image Restoration

- 方向：底层视觉
- 作者：Hanxing Chi, Zhenyao Wu, Xinyi Wu, Yu Wang, Song Wang, Congchao Zhu
- 日期：2026-12-16
- 分类：cs.CV
- 关键词：image restoration
- arXiv：2612.25817v1

摘要：

Scene Text Image Restoration (STIR) requires faithful background recovery and accurate reconstruction of fine-grained character structures. Text and background exhibit substantially different restoration demands, yet existing diffusion models allocate latent tokens uniformly across the image, limiting representation capacity for structurally complex character regions. To address this issue, we propose Demand-aware Mixed Resolution Diffusion (DMRD), which reallocates latent token density according to spatial restora...

### 30. Geometry-Conditioned Post-Training: Teaching Diffusion Priors to Use Exact Measurement Geometry in Inverse Problems

- 方向：底层视觉
- 作者：Xin Zhao, Nico Scherf, Robert Trampel, Kerrin J. Pine, Nikolaus Weiskopf
- 日期：2026-12-15
- 分类：cs.CV, cs.LG
- 关键词：denoising
- arXiv：2612.25473v1

摘要：

Pretrained diffusion models provide powerful image priors for inverse problems, but training-free methods often require expensive sampling for each new observation. Exact Posterior Score (EPS) offers an alternative: it reformulates linear inverse problems with Gaussian measurement noise as a denoising task with an exact training target, enabling a pretrained diffusion model to be post-trained and reused across operators. However, an exact learning objective alone does not guarantee efficient adaptation. A pretraine...

## 关键词配置

本期筛选来自仓库 `config.yaml`。如果希望增加方向，可以在 `keywords` 下新增分组和 `filters`。

Markdown 文件：`2026-12-20-low-level-vision-video-papers.md`
