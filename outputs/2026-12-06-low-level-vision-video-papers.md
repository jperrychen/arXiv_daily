---
title: 2026-12-06｜底层视觉与视频论文速览
author: AI论文助手
digest: 每周自动抓取 arXiv 计算机视觉方向论文，筛选底层视觉与视频处理相关工作，并汇总摘要、链接与关键词。
cover: ../images/cover.png
---

# 2026-12-06｜底层视觉与视频论文速览

生成时间：2026-12-06

本期从 arXiv cs.CV 最新论文中按关键词筛选，覆盖底层视觉、视频处理相关方向。共收录 30 篇，排序优先考虑关键词命中数量，其次参考提交时间。

## 快速列表

1. 底层视觉｜PLSS-UDA: Pseudo-Label Self-Selection for Unsupervised Domain Adaptive Image Deblurring｜2026-12-03
2. 底层视觉｜Not All Noise Is Harmful: Towards Perception-Aware and Controllable Joint RAW Image Denoising and Demosaicing｜2026-12-01
3. 底层视觉｜Let Diffusion Turn to Fidelity: A One-Step x-Prediction Diffusion Model for Faithful Real-World Image Super-Resolution｜2026-12-01
4. 底层视觉｜ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?｜2026-12-03
5. 底层视觉｜Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing｜2026-12-03
6. 底层视觉｜DexNDF: Object-Aware Geometric Dexterous Hand Priors｜2026-12-03
7. 底层视觉｜RealRecon: Learning 3D Reconstruction on Real-World Data｜2026-12-03
8. 底层视觉｜Preference-guided Pareto enhancement for complementary low-light object detection｜2026-12-03
9. 底层视觉｜More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions｜2026-12-03
10. 底层视觉｜Cosmos as a Few-Shot Robot Learner｜2026-12-03
11. 底层视觉｜Unified Physical-Digital Face Security across Lossy Channels｜2026-12-03
12. 视频处理｜Efficient Generative Video Compression with Causal Latent Modeling｜2026-12-03
13. 底层视觉｜REPR: Representation Reconstruction for End-to-End Tuning with Latent Diffusion Models｜2026-12-03
14. 底层视觉｜Gaussian Mixture Models on SE(2): A Method for Sparsifying Position-Orientation Data｜2026-12-03
15. 底层视觉｜SARe++: Appearance-Aware 3D Fragment Reassembly with Online Diffusion Reinforcement｜2026-12-03
16. 底层视觉｜Lip Readers Are Good Teachers but Blind Critics: Lip-Reading-Supervised Latent Diffusion for a Photoreal Digital Human｜2026-12-03
17. 底层视觉｜CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion｜2026-12-03
18. 底层视觉｜AgriTATSR: Agricultural Task-Aware Thermal Super-Resolution for Crop Water Stress Assessment｜2026-12-03
19. 底层视觉｜CAMSR: Content-Aware State Space Model for Lightweight Image Super-Resolution｜2026-12-03
20. 底层视觉｜GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance｜2026-12-03
21. 底层视觉｜Nostos: Towards Place Permanence in Interactive World Generation｜2026-12-03
22. 底层视觉｜AfterMath: Predicting 3D World Motion from Human and Robot Actions｜2026-12-02
23. 底层视觉｜SparkStreamer: A unified acceleration framework for streaming audio-visual generation｜2026-12-02
24. 底层视觉｜Infinite Fourier Features: A Harmonic Generalization of Fourier Feature Networks｜2026-12-02
25. 底层视觉｜MU-FIQA: Verification-Margin Supervision and Dual-Stream Fusion for Face Image Quality Assessment｜2026-12-02
26. 底层视觉｜MotionCast: Motion Forecasting for Dynamic Memory in Real-Time World Models｜2026-12-02
27. 底层视觉｜Harnessing Intact Semantic Representation for Discrete Visual Generation｜2026-12-02
28. 底层视觉｜Policy Forcing: Learning KV Cache Masking Policy for AR Video Generation｜2026-12-02
29. 底层视觉｜KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation｜2026-12-02
30. 视频处理｜Lightweight No-Reference Video Quality Assessment for Consumer Devices With Dual Heterogeneously Pre-Trained CNNs and Trainable-Range Control｜2026-12-02

## 论文摘要

### 1. PLSS-UDA: Pseudo-Label Self-Selection for Unsupervised Domain Adaptive Image Deblurring

- 方向：底层视觉
- 作者：Jie Zhang, Sishi Zhu, Xiao Luo, Xuming He, Weijia Wen
- 日期：2026-12-03
- 分类：cs.CV
- 关键词：deblurring、image quality assessment
- arXiv：2612.05207v1

摘要：

Deep learning has driven significant advances in image deblurring, yet mainstream supervised methods heavily rely on labeled paired data and suffer from severe domain shift, leading to poor generalization on unseen target domains. To address these challenges, we propose PLSS-UDA, a Mean Teacher-based framework for unsupervised domain-adaptive blind image deblurring. To the best of our knowledge, this is the first work to systematically apply Mean Teacher-based pseudo-labeling to cross-domain deblurring. Specificall...

### 2. Not All Noise Is Harmful: Towards Perception-Aware and Controllable Joint RAW Image Denoising and Demosaicing

- 方向：底层视觉
- 作者：Qianjun Huang, Qingguo Liu, Hui Zeng, Kai Zhang, Jian Yang
- 日期：2026-12-01
- 分类：cs.CV
- 关键词：image denoising、denoising
- arXiv：2612.01004v1

摘要：

RAW image denoising and demosaicing play a critical role in the early stages of the image signal processing (ISP) pipeline. Previous methods handle them sequentially, which can introduce error propagation. Unified restoration, such as joint denoising and demosaicing (JDD), has become a widely adopted paradigm and achieves impressive performance. Nonetheless, under constraints of model capacity and low-light conditions, these methods tend to apply overly aggressive denoising, causing notable smearing effects and the...

### 3. Let Diffusion Turn to Fidelity: A One-Step x-Prediction Diffusion Model for Faithful Real-World Image Super-Resolution

- 方向：底层视觉
- 作者：Luyang Xiao, Zijiu Yang, Yong Liu, Yanyin Guo, Junwei Li
- 日期：2026-12-01
- 分类：cs.CV
- 关键词：image super-resolution、denoising
- arXiv：2612.00983v1

摘要：

Diffusion models substantially improve perceptual quality in real-world image super-resolution through rich generative priors. However, existing methods still struggle to preserve fidelity to the low-resolution input, often leading to inconsistencies in reconstructed textures. Recently, JiT has demonstrated that x-prediction, which directly predicts clean features, enables more accurate denoising than velocity prediction, offering a new perspective for improving reconstruction fidelity. Motivated by this insight, w...

### 4. ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?

- 方向：底层视觉
- 作者：Yusuf Dalva, Arpit Bansal, Ashwini Pokle, Peyman Milanfar, Mauricio Delbracio
- 日期：2026-12-03
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.06314v1

摘要：

Training generative vision models natively across multiple resolutions and aspect ratios is costly with standard patch-based tokenizers. The visual token count grows linearly with image area, while the cost of computing self-attention scores in a diffusion transformer (DiT) grows quadratically with token count. We introduce ScaleTok, a continuous visual tokenizer that decouples latent sequence length from the patch grid. Its Continuous Aspect-Aware Positional Embeddings (CAPE) crop a shared coordinate grid to each...

### 5. Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing

- 方向：底层视觉
- 作者：Hao Phung, Matan Levy, Kfir Aberman, Hadar Averbuch-Elor
- 日期：2026-12-03
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.06310v1

摘要：

Modern video editing models are typically built upon pretrained video generation models, inheriting their substantial computational demands while introducing additional overhead to process the source video. This creates a paradoxical compute regime: editing requires additional computation to process the source video, even though source tokens encode content that is given and need not be synthesized from scratch. In this work, we uncover a consistent computational asymmetry between the source and target tokens, find...

### 6. DexNDF: Object-Aware Geometric Dexterous Hand Priors

- 方向：底层视觉
- 作者：Zuhao Liu, Tolga Birdal
- 日期：2026-12-03
- 分类：cs.RO, cs.CV, stat.ML
- 关键词：denoising
- arXiv：2612.06306v1

摘要：

Learning dexterous manipulation priors requires modeling object-dependent robot-hand configuration spaces from sparse demonstrations. We introduce DexNDF, a cross-embodiment, object-aware geometric neural distance field. We represent revolute joints on a product of circles via our TorusHand. Through embodiment-specific embeddings, object-aware grasp pooling, and negative sampling, we learn a shared conditional field, which is formulated as an energy-based model, that connects distance-field gradients to the Riemann...

### 7. RealRecon: Learning 3D Reconstruction on Real-World Data

- 方向：底层视觉
- 作者：Nicolas von Lützow, Katharina Schmid, Matthias Nießner
- 日期：2026-12-03
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.06201v1

摘要：

3D generative models reconstruct complete and detailed geometry from a handful of images, yet they learn almost exclusively from synthetic data, since real-world captures are incomplete and cannot trivially serve as targets for denoising-based training. We present RealRecon, which facilitates training a scene-level generative 3D reconstruction model on real-world data. A teacher trained on synthetic scenes with simulated scans completes real-world scans. A student is then trained on the completed scenes for 3D reco...

### 8. Preference-guided Pareto enhancement for complementary low-light object detection

- 方向：底层视觉
- 作者：Augustina C. Amakor, Sebastian Peitz
- 日期：2026-12-03
- 分类：cs.CV, cs.LG
- 关键词：image enhancement
- arXiv：2612.06155v1

摘要：

Low-light image enhancement usually produces single enhanced images, although different enhancement trade-offs may preserve complementary object information. We propose a detector-aware multiobjective framework that formulates a lightweight zero-reference light- and contrast-enhancement (LE-CE) network as a six-objective problem and uses preference-guided Pareto exploration to generate multiple representations of the same low-light image. Rather than combining the objectives through fixed scalarization and varying...

### 9. More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions

- 方向：底层视觉
- 作者：Prajwal Gatti, Simon Jenni, Fabian Caba Heilbron, Dima Damen
- 日期：2026-12-03
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.05906v1

摘要：

Two people rarely perform the same action the same way. One may use a different grasp, hand, tool, or speed, yet reach the same outcome. We call these different ways of performing an action 'manners'. In contrast, current video generators often default to a single common manner when generating daily actions. We introduce manner-conditioned generation, the task of envisaging an action in a desired manner within a given scene. As manners are often hard to describe but easy to demonstrate, we specify each with a few r...

### 10. Cosmos as a Few-Shot Robot Learner

- 方向：底层视觉
- 作者：Zhuoyang Chen, Jiahang Cao, Hanzhong Guo, Qihao Zheng, Chunfeng Song, Ping Luo, et al.
- 日期：2026-12-03
- 分类：cs.RO, cs.CV
- 关键词：denoising
- arXiv：2612.05803v1

摘要：

Pretrained world models offer a potential foundation for data-efficient robot learning, yet the best way to extract useful representations for control is unclear. We investigate Cosmos3-Nano-16B as a few-shot robot learner, freezing its weights and training only a lightweight behavior-cloning head. We evaluate ten tasks across MetaWorld, Franka Kitchen, and Adroit with 5, 10, or 25 demonstrations per task. Control performance depends strongly on readout location, denoising stage, and robot-state conditioning. Under...

### 11. Unified Physical-Digital Face Security across Lossy Channels

- 方向：底层视觉
- 作者：Wenbo Xu, Ziqi Sheng, Wei Lu, Xiangyang Luo
- 日期：2026-12-03
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.05590v1

摘要：

Practical facial authentication requires a single unified detector that generalizes across digital manipulations and physical presentation attacks while surviving lossy transmission channels. However, naive unification exposes two structural bottlenecks: (1) cross-task evidence suppression in joint training, where missing physical spoofing textures on digital or diffusion forgeries cause the physical branch to output negative residuals that cancel positive forgery evidence; and (2) asymmetric probe sensitivity unde...

### 12. Efficient Generative Video Compression with Causal Latent Modeling

- 方向：视频处理
- 作者：Chuqin Zhou, Xiaoyue Ling, Yunuo Chen, Yongqi Zhai, Jing Wang, Guo Lu
- 日期：2026-12-03
- 分类：cs.CV
- 关键词：video compression
- arXiv：2612.05520v1

摘要：

Generative video codecs can synthesize realistic textures at ultra-low bitrates where conventional codecs exhibit severe perceptual degradation. However, the pursuit of increasingly powerful generative priors has resulted in systems that are computationally expensive, temporally unstable, and challenging to train and deploy. We present CGVC, a Causal Generative Video Compression framework designed for practical efficiency. We observe that tokenizer design plays a more important role in reconstruction quality than i...

### 13. REPR: Representation Reconstruction for End-to-End Tuning with Latent Diffusion Models

- 方向：底层视觉
- 作者：Haowen Cui, Ge Wu, Shuo Chen, Jiajun Zhu, Chuanye Wang, Bo Dai, et al.
- 日期：2026-12-03
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.05496v1

摘要：

Representation alignment has emerged as an effective approach for end-to-end training of latent diffusion models. However, semantic supervision from pretrained visual representations in existing end-to-end methods is confined to specific components of latent diffusion models. In this paper, we introduce REPresentation Reconstruction (REPR), a new framework for end-to-end training that extends pretrained semantic supervision throughout the entire latent diffusion pipeline. REPR augments input images with learnable t...

### 14. Gaussian Mixture Models on SE(2): A Method for Sparsifying Position-Orientation Data

- 方向：底层视觉
- 作者：Remco Duits, Finn Sherry, Leanne Vis, Luis Zavala-Mandragon
- 日期：2026-12-03
- 分类：cs.CV, math.AP, math.DG
- 关键词：denoising
- arXiv：2612.05485v1

摘要：

We introduce multi-scale roto-translational total variation (MS-RT-TV) flow, a translation, rotation, and scaling equivariant multi- scale crossing-preserving flow on images via total variation flows on continuous wavelet transform (CWT) coefficients. We prove SIM(2)- equivariance of the effective operators in the image domain, and we show how the flows move locally along specific geodesics that can be approx- imated with specific exponential curves in SIM(2). For this we prove an approximation theorem, and show th...

### 15. SARe++: Appearance-Aware 3D Fragment Reassembly with Online Diffusion Reinforcement

- 方向：底层视觉
- 作者：Hanze Jia, Chunshi Wang, Ziao Liu, Feiyuan Qu, Tan Tang, Dazhen Deng, et al.
- 日期：2026-12-03
- 分类：cs.CV, cs.GR
- 关键词：denoising
- arXiv：2612.05199v1

摘要：

Real-world fragment reassembly often requires both surface appearance and assembly-level structural feedback. However, existing generative methods remain largely geometry-centric, leaving texture cues under-exploited. They also suffer from a mismatch between training and evaluation, as local denoising or flow-matching objectives only indirectly reflect the quality of the final assembled object. We present SARe++, an appearance-aware and reward-optimized framework for 3D fragment reassembly. To address the lack of l...

### 16. Lip Readers Are Good Teachers but Blind Critics: Lip-Reading-Supervised Latent Diffusion for a Photoreal Digital Human

- 方向：底层视觉
- 作者：Kaloyan Chernev
- 日期：2026-12-03
- 分类：cs.CV, cs.GR, cs.LG
- 关键词：denoising
- arXiv：2612.05183v1

摘要：

We make the mouth of a photoreal game-engine character (a MetaHuman) readable by fine-tuning a latent-diffusion lip-sync model, LatentSync 1.6, with the loss of an automatic lip reader. The lip reader scores a one-step estimate of the clean frames. Alongside it are a regulariser towards the stock model, a temporal term and a mouth reconstruction term. Two readers score the muted video: the optimisation reader (auto_avsr) and a judge from another model family (AV-HuBERT). Comparisons are paired per clip in reader li...

### 17. CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion

- 方向：底层视觉
- 作者：Houze Zhu, Yuan Zhang, Tao Huang
- 日期：2026-12-03
- 分类：cs.CV, cs.AI
- 关键词：denoising
- arXiv：2612.05037v1

摘要：

Iterative denoising over long spatiotemporal sequences makes video diffusion inference prohibitively slow. While coordinating resolution scheduling, sparse attention, and prediction reuse promises substantial speedups, existing methods rely on isolated heuristics, static recipes, or deployment-level stacks, failing to address decisions that are both sample-dependent and sequentially coupled. We introduce CoLE (Coordinated Learning and Evolution), a two-stage framework that pairs sample-adaptive policy learning with...

### 18. AgriTATSR: Agricultural Task-Aware Thermal Super-Resolution for Crop Water Stress Assessment

- 方向：底层视觉
- 作者：Phan Nguyen Phu, Minh Tran Quang, Sang Nguyen Quang, Dang Bui Dinh
- 日期：2026-12-03
- 分类：cs.CV
- 关键词：image super-resolution
- arXiv：2612.04969v1

摘要：

Reliable crop water stress assessment requires physiologically meaningful thermal imagery, yet low-cost UAV-mounted sensors often produce low-resolution thermal observations that limit accurate Crop Water Stress Index (CWSI) estimation. To address this issue, we propose AgriTATSR, an RGB-guided task-aware thermal image super-resolution framework for agricultural water stress monitoring. AgriTATSR consists of an Attentive Structural Guidance Stream (ASGS), which extracts hierarchical high-frequency structural priors...

### 19. CAMSR: Content-Aware State Space Model for Lightweight Image Super-Resolution

- 方向：底层视觉
- 作者：Xiaoyan Lei, Biao Luo, Wenlong Zhang, Weifeng Cao
- 日期：2026-12-03
- 分类：cs.CV
- 关键词：image super-resolution
- arXiv：2612.04965v1

摘要：

Mamba has demonstrated significant potential in image super-resolution due to its linear computational complexity and excellent long-range modeling capabilities. Existing studies typically employ multi-directional scanning to overcome Mamba's inherent causal constraints, enhancing spatial relationship modeling. However, multi-directional scanning significantly increases computational overhead, undermining Mamba's advantage in terms of computational complexity. In this work, we conduct a systematic analysis of multi...

### 20. GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance

- 方向：底层视觉
- 作者：Bin Han, Zhexin Zhang, Zhixin Wu, Yangyang Xu, Jun Yu
- 日期：2026-12-03
- 分类：cs.RO, cs.CV
- 关键词：denoising
- arXiv：2612.04926v1

摘要：

Action-conditioned world models offer a promising route to simulating robot interactions for policy evaluation and learning. However, RGB-centric prediction learns spatial structure implicitly, while explicit geometry generation introduces additional denoising, and scene-wide objectives do not explicitly prioritize manipulation-critical regions. To address these challenges, we propose GRIPWorld, an interaction-aware robot world model with single-pass geometric guidance. An action-conditioned depth-prediction branch...

### 21. Nostos: Towards Place Permanence in Interactive World Generation

- 方向：底层视觉
- 作者：Guoxi Huang
- 日期：2026-12-03
- 分类：cs.CV, cs.AI, cs.GR, cs.RO
- 关键词：denoising
- arXiv：2612.04759v1

摘要：

When a user explores an interactive video world and returns to an earlier viewpoint, the surrounding scene should still be there even as characters and vehicles move on. Current streaming world models lack this place permanence: even with a full lifelong key-value (KV) cache, past tokens remain in their original camera views, so the scene drifts upon return. We present Nostos, a view-aligned projective memory for streaming video diffusion transformers (DiTs) that adds only 0.115% trainable parameters without modify...

### 22. AfterMath: Predicting 3D World Motion from Human and Robot Actions

- 方向：底层视觉
- 作者：Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj
- 日期：2026-12-02
- 分类：cs.CV, cs.AI, cs.RO
- 关键词：denoising
- arXiv：2612.04328v1

摘要：

Anticipating how the world will respond to our actions is a central aspect of physical intelligence. We study this problem through action-conditioned 3D point trajectory prediction: given an initial image, its 3D pointmap, and a sequence of intended human or robot motions, we predict how points in the scene will move. We present AfterMath, which repurposes a pretrained video diffusion backbone to forecast these trajectories in a single forward pass, without iterative denoising. On a single RTX PRO 6000 Blackwell, A...

### 23. SparkStreamer: A unified acceleration framework for streaming audio-visual generation

- 方向：底层视觉
- 作者：Yuxi Liu, Zhengyang Huang, Haiming Sun, Shikun Ruan, Tengxu Sun, Tianle Liu, et al.
- 日期：2026-12-02
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.04263v1

摘要：

MiniMax-H3, a 33B diffusion model, generates video with stereo sound at a quality smaller models cannot match, but it renders whole clips offline, and its weights do not fit on a consumer card. SparkStreamer is a unified acceleration framework for streaming audio-visual generation: it turns the frozen H3 into a model that generates video and stereo sound chunk by chunk (0.7 s of 24 fps video per 5-latent chunk, 4 denoising steps), from text, a first frame and a camera trajectory, for 20 s video generation. Sparse a...

### 24. Infinite Fourier Features: A Harmonic Generalization of Fourier Feature Networks

- 方向：底层视觉
- 作者：Juan Molina, Francisco Sahli Costabal
- 日期：2026-12-02
- 分类：cs.LG, cs.CV
- 关键词：denoising
- arXiv：2612.04189v1

摘要：

Fourier Feature (FF) networks alleviate the frequency bias of coordinate-based neural representations by applying a single set of sine and cosine functions to a frozen random projection. We introduce Infinite Fourier Features ($\infty$FF), a generalization in which these sine and cosine functions are replaced by periodic activations defined through structured infinite Fourier series. In the neural tangent kernel regime, we show that the resulting training dynamics couple the residual spectrum at rationally related...

### 25. MU-FIQA: Verification-Margin Supervision and Dual-Stream Fusion for Face Image Quality Assessment

- 方向：底层视觉
- 作者：Mahesh Rajarapu, Praveen Kumar Chandaliya, Vishnu Chalavadi, Kiran Raja
- 日期：2026-12-02
- 分类：cs.CV
- 关键词：image quality assessment
- arXiv：2612.04166v1

摘要：

Face image quality assessment (FIQA) should predict the utility of a biometric sample rather than only its visual fidelity. We present MU-FIQA, a no-reference FIQA model trained without manual quality labels. Its supervision is a calibrated verification margin: frozen AdaFace IR-101 and ArcFace R50 teachers compare a degraded observation with a leave-one-out prototype of its identity and with its five most similar impostor prototypes. Twelve controlled operators at ten severities form 1.2 million deterministic virt...

### 26. MotionCast: Motion Forecasting for Dynamic Memory in Real-Time World Models

- 方向：底层视觉
- 作者：Zhiyuan Zhang, Wangguandong Zheng, Yansong Qu, Quanjian Song, Zesong Yang, Anbang Wang, et al.
- 日期：2026-12-02
- 分类：cs.CV, cs.AI
- 关键词：denoising
- arXiv：2612.03795v1

摘要：

Long-horizon world generation requires models to both preserve past observations and reason about how the world evolves over time. Existing memory mechanisms are effective for recalling static scenes, but are less suited to dynamic entities whose future states must be inferred before historical information can be reused. We propose \textbf{MotionCast}, a unified \emph{plan--retrieve--generate} framework that explicitly couples future-state prediction with memory retrieval. MotionCast jointly models RGB videos and i...

### 27. Harnessing Intact Semantic Representation for Discrete Visual Generation

- 方向：底层视觉
- 作者：Yueming Pan, Xiaolong Sun, Tianci Bi, Yongjian Zhang, Jingwen Fu, Ruoyu Feng, et al.
- 日期：2026-12-02
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.03282v1

摘要：

Discrete diffusion for visual generation offers a promising path toward unified multimodal modeling through its compatibility with language models and efficient parallel sampling. However, its image generation quality still lags behind continuous diffusion models. Recent advances in continuous diffusion have leveraged semantic priors from pretrained visual encoders to improve generation quality, yet their potential remains underexploited in discrete diffusion. In this paper, we propose Intact Semantic Representatio...

### 28. Policy Forcing: Learning KV Cache Masking Policy for AR Video Generation

- 方向：底层视觉
- 作者：Jaa-Yeon Lee, Jong Chul Ye
- 日期：2026-12-02
- 分类：cs.CV, cs.AI, cs.LG
- 关键词：denoising
- arXiv：2612.03240v1

摘要：

Existing forcing strategies mitigate drift in autoregressive video diffusion models by retaining selected historical key-value (KV) cache entries. However, such rule-based retention can restrict dynamic scene evolution, introduce visual artifacts, and propagate errors under prompt changes. These limitations arise from failing to distinguish useful from conflicting history and account for its varying utility across denoising steps and prompt changes. To address these limitations, here we present a framework, Policy...

### 29. KFCAvatar: Training-Free Keyframe Control for Talking Avatar Generation

- 方向：底层视觉
- 作者：Yu Zhang, Yuwang Wang, Zhiping Qiu, Jianhua Tao, Honglei Guo, Tao Yu
- 日期：2026-12-02
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.03219v1

摘要：

Audio-driven co-speech avatar generation has achieved impressive visual quality, yet existing methods lack frame-level spatiotemporal control over body motion. In particular, text instructions cannot precisely specify fine-grained poses or align them with exact timestamps. To address this limitation, we introduce KFCAvatar, a training-free framework that enables timestamped keyframe control for existing audio-driven avatar models. Given a reference image and sparse keyframes, KFCAvatar first constructs a dense pseu...

### 30. Lightweight No-Reference Video Quality Assessment for Consumer Devices With Dual Heterogeneously Pre-Trained CNNs and Trainable-Range Control

- 方向：视频处理
- 作者：Sungman Hong, Yujeong Sim, Jinsoo Jeong, Sojung Lee
- 日期：2026-12-02
- 分类：eess.IV, cs.CV
- 关键词：video quality assessment
- arXiv：2612.03138v1

摘要：

Estimating perceived video quality on the device lets smartphones and streaming devices manage the quality of experience (QoE) without uploading user video. Such no-reference video quality assessment (NR-VQA) must be accurate on in-the-wild content and still fit a consumer-device budget. Convolutional neural networks (CNNs) suit this budget, as they are generally lighter than vision transformers and benefit from active research on mobile architectures, but lightweight CNN-based NR-VQA models keep an ImageNet-pre-tr...

## 关键词配置

本期筛选来自仓库 `config.yaml`。如果希望增加方向，可以在 `keywords` 下新增分组和 `filters`。

Markdown 文件：`2026-12-06-low-level-vision-video-papers.md`
