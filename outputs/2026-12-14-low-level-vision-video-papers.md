---
title: 2026-12-14｜底层视觉与视频论文速览
author: AI论文助手
digest: 每周自动抓取 arXiv 计算机视觉方向论文，筛选底层视觉与视频处理相关工作，并汇总摘要、链接与关键词。
cover: ../images/cover.png
---

# 2026-12-14｜底层视觉与视频论文速览

生成时间：2026-12-14

本期从 arXiv cs.CV 最新论文中按关键词筛选，覆盖底层视觉、视频处理相关方向。共收录 30 篇，排序优先考虑关键词命中数量，其次参考提交时间。

## 快速列表

1. 底层视觉｜VISTA: Variance-Stabilized Test-Time Adaptation for Real-World Raw Image Denoising｜2026-12-10
2. 底层视觉｜Learning Solver-State Score Corrections for Hyperspectral Image Restoration｜2026-12-09
3. 底层视觉｜Rethinking Mapping Conflicts in Joint Low-Light Image Enhancement and Deblurring｜2026-12-09
4. 底层视觉｜RADNet: Retinex-based adaptive spatial diffusion network for thermal-guided low-light UAV image enhancement｜2026-12-09
5. 底层视觉｜Learnability Enhancement for Low-Light Raw Image Denoising: A Data Perspective｜2026-12-09
6. 底层视觉、视频处理｜StreamST: Real-Time Streaming Space-Time Video Super-Resolution with Diffusion Models｜2026-12-09
7. 底层视觉｜Does Curvature Make a Hyperbolic GAN Generator Robust to Noise?｜2026-12-08
8. 底层视觉｜HalluciText: Mitigating Text Hallucinations in Diffusion-Based Image Restoration｜2026-12-08
9. 底层视觉｜Drift Rehearsal: Learning Error Compensation for Multi-Turn Image Editing｜2026-12-10
10. 底层视觉｜EU-Fusion: Conflict-Aware Evidential Fusion with Pixel-Wise Uncertainty for Clinical-Prompt-Guided Fundus Image Enhancement｜2026-12-10
11. 底层视觉｜GoLoIR: A Global-to-Local Image Restoration Agent with Closed-Loop Mixture-of-Skills Evolution｜2026-12-10
12. 底层视觉｜Edit What Matters: Context-Aware Sparse Inference for Visual Editing｜2026-12-10
13. 底层视觉｜DirectCrowd: Direct Clean-Target Prediction with Conditional Diffusion for Crowd Density Forecasting｜2026-12-10
14. 底层视觉｜Diverse Style Transfer for Multiple Artists｜2026-12-10
15. 底层视觉｜AnchorPoser: Real-Time Avatar Video from Noisy Wearables via Physics-Grounded Denoising and Room-Anchored Pose｜2026-12-10
16. 视频处理｜MoLaW: Motion-Aligned Laplace-Pole Memory with Wavelet Refinement for All-in-One Video Restoration｜2026-12-09
17. 底层视觉｜RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing｜2026-12-09
18. 底层视觉｜DIFFSCHED: Closed-Loop Semantic Computation Scheduling for Efficient Compositional Text-to-Image Generation｜2026-12-09
19. 底层视觉｜RectifiedSF: Mamba-Fused Rectified Flow for Point Cloud Scene Flow Estimation｜2026-12-09
20. 底层视觉｜Collaborative Degradation Removal and Anatomical Preservation for Fundus Image Restoration｜2026-12-09
21. 底层视觉｜Finding a Reference in the Reference-Free: Revealing Image Quality through Diffusion Inversion Gaussianity｜2026-12-09
22. 底层视觉｜Morph-VTON: Morphology-aware Virtual Try-on for Individualized Garment Adaptation｜2026-12-09
23. 底层视觉｜Text-to-Image Faithfulness Metrics Track Intent, Not Realization｜2026-12-09
24. 底层视觉｜DiGAConv: Diffusion-driven Guidance-modulated Adaptive Convolution for Pansharpening｜2026-12-09
25. 底层视觉｜Q-Compass: Quality-Anchored Self-Distilled Policy Optimization for Image Quality Assessment｜2026-12-09
26. 视频处理｜Towards Fine-Grained Scalable Video Compression｜2026-12-09
27. 底层视觉｜FourRestore: Exploring Lightweight Architectures for Composite Image Restoration｜2026-12-08
28. 底层视觉｜VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models｜2026-12-08
29. 底层视觉｜Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation｜2026-12-08
30. 底层视觉｜Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3｜2026-12-08

## 论文摘要

### 1. VISTA: Variance-Stabilized Test-Time Adaptation for Real-World Raw Image Denoising

- 方向：底层视觉
- 作者：Mila Xu, Xiaotong Luo, Yuan Gao, Xin Jin, Wenjun Zeng
- 日期：2026-12-10
- 分类：cs.CV, eess.IV, eess.SP
- 关键词：image denoising、denoising
- arXiv：2612.16073v1

摘要：

Real-world raw image denoising is challenging due to camera-dependent and spatially varying sensor noise. Since collecting paired noisy-clean raw images is costly, self-supervised approaches have emerged as promising solutions. Existing self-supervised raw denoising methods rely on fixed noise parameters or offline calibration, limiting their generalization to unseen imaging conditions. We propose a calibration-free test-time adaptation framework named VISTA for raw denoising, which adapts noise distributions durin...

### 2. Learning Solver-State Score Corrections for Hyperspectral Image Restoration

- 方向：底层视觉
- 作者：Yukun Cui, Jiangshe Zhang, Shuang Xu, Lilun Deng, Haowen Bai, Tao Feng, et al.
- 日期：2026-12-09
- 分类：cs.CV
- 关键词：image restoration、denoising
- arXiv：2612.14936v1

摘要：

Hyperspectral image restoration aims to suppress noise or enhance spatial resolution while preserving spectral information. Model-based methods formulate restoration as an optimization problem that combines data fidelity with priors such as low rank and local smoothness. Specifically, these priors encode common structures across scenes, leaving scene-specific prior modeling a challenge. However, solving these optimization problems iteratively produces intermediate estimates that reflect the observed scene, offering...

### 3. Rethinking Mapping Conflicts in Joint Low-Light Image Enhancement and Deblurring

- 方向：底层视觉
- 作者：Ruxue Li, Hansen Feng, Lizhi Wang
- 日期：2026-12-09
- 分类：cs.CV
- 关键词：deblurring、image enhancement
- arXiv：2612.14707v1

摘要：

Joint low-light image enhancement and deblurring remains challenging in dynamic scenes due to an inherent exposure trade-off: longer exposures improve the signal-to-noise ratio but introduce motion blur, whereas shorter exposures reduce blur but leave significant noise. These degradations place competing demands on joint restoration. Yet existing methods rarely consider potential conflicts in their learned restoration mappings. We rethink this task from the perspective of mapping conflicts: inter-task conflicts bet...

### 4. RADNet: Retinex-based adaptive spatial diffusion network for thermal-guided low-light UAV image enhancement

- 方向：底层视觉
- 作者：Yu Wang, Zhicheng Zhao, Jiangong Xu, Dong Geng, Changyu Shi, Chenglong Li, et al.
- 日期：2026-12-09
- 分类：cs.CV
- 关键词：image restoration、image enhancement
- arXiv：2612.14633v1

摘要：

Low-Light UAV imagery often suffers from severe underexposure and spatially nonuniform illumination, which obscure visible structures and degrade downstream perception. Thermal imagery can provide complementary structural cues under such conditions. However, modality-specific thermal responses and residual cross-modal misalignment may introduce boundaries that are unreliable for visible-image restoration. Although recent studies have explored adaptive thermal feature fusion and multimodal Retinex modeling, the spat...

### 5. Learnability Enhancement for Low-Light Raw Image Denoising: A Data Perspective

- 方向：底层视觉
- 作者：Hansen Feng, Lizhi Wang, Yuzhi Wang, Haoqiang Fan, Hua Huang
- 日期：2026-12-09
- 分类：eess.IV, cs.CV
- 关键词：image denoising、denoising
- arXiv：2612.14619v1

摘要：

Low-light raw image denoising is an essential task in computational photography, to which the learning-based method has become the mainstream solution. The standard paradigm of the learning-based method is to learn the mapping between the paired real data, i.e., the low-light noisy image and its clean counterpart. However, the limited data volume, complicated noise model, and underdeveloped data quality have constituted the learnability bottleneck of the data mapping between paired real data, which limits the perfo...

### 6. StreamST: Real-Time Streaming Space-Time Video Super-Resolution with Diffusion Models

- 方向：底层视觉、视频处理
- 作者：Peilin Sun, Guo-Hua Wang, Xiaohao Chen, Qing-Guo Chen, Zhao Xu, Weihua Luo
- 日期：2026-12-09
- 分类：cs.CV, cs.AI
- 关键词：image super-resolution、video super-resolution
- arXiv：2612.14373v1

摘要：

Space-time video super-resolution (STVSR) aims to increase both the spatial resolution and frame rate of videos. Existing diffusion-based methods achieve strong restoration quality, but their high inference cost limits real-time processing of continuous video streams. To address this limitation, we propose StreamST, to the best of our knowledge, the first diffusion-based framework for real-time streaming STVSR. StreamST aggregates temporal context through block-causal modeling, restores the input frames at high res...

### 7. Does Curvature Make a Hyperbolic GAN Generator Robust to Noise?

- 方向：底层视觉
- 作者：Lukáš Jochymek, Markéta Vašinková, Petr Gajdoš
- 日期：2026-12-08
- 分类：cs.CV
- 关键词：image denoising、denoising
- arXiv：2612.13061v1

摘要：

Reported robustness gains of hyperbolic networks are credited to curvature, but hyperbolic layers also change how parameters are tied, scaled and initialized. In conditional generative adversarial networks (GANs) for chest-radiograph bone suppression and low-dose computed tomography (CT), a Poincaré-ball U-Net generator withstood strong unseen Gaussian noise, whereas a matched Euclidean generator mostly collapsed (outputs worse than noisy inputs); noise-trained natural-image denoising showed no such advantage. We r...

### 8. HalluciText: Mitigating Text Hallucinations in Diffusion-Based Image Restoration

- 方向：底层视觉
- 作者：Zhiming Hu, Angela Ye, Ran Zhang, Tristan Ty Aumentado-Armstrong, Samrudhdhi B. Rangrej, Faraz Ali, et al.
- 日期：2026-12-08
- 分类：cs.CV, cs.AI
- 关键词：image restoration、denoising
- arXiv：2612.12446v1

摘要：

Diffusion-based image restoration models produce visually compelling results but systematically hallucinate text, generating characters that appear sharp and legible yet are factually incorrect. As text fidelity emerges as a key requirement for real-world image restoration, this failure mode poses a fundamental barrier to wide deployments of diffusion-based models: a model that replaces degraded-but-faithful text with sharp-but-wrong text misleads users and erodes trust. Recent text-aware models mitigate this by fe...

### 9. Drift Rehearsal: Learning Error Compensation for Multi-Turn Image Editing

- 方向：底层视觉
- 作者：Jiwei Zhu, Jinyang Li, Bing Su, Fengyuan Piao, Baoyan Zhuang, Pengda Qin, et al.
- 日期：2026-12-10
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.17123v1

摘要：

In multi-turn image editing, repeatedly modifying generated outputs can degrade image appearance and erase earlier edits. Paired training starts each edit from a reference image, giving the editor little exposure to the deviations it encounters in its own outputs. We introduce Drift Rehearsal to train the editor on both perturbed reference inputs and its own editing histories. Error-Recycling Compensatory Editing (ERCE) perturbs the reference input with recycled prediction residuals and retains the original edit ta...

### 10. EU-Fusion: Conflict-Aware Evidential Fusion with Pixel-Wise Uncertainty for Clinical-Prompt-Guided Fundus Image Enhancement

- 方向：底层视觉
- 作者：Qingshan Hou, Yangyang Liu, Fan Wu, Min Xue, Xuhui Huang, Meng Wang, et al.
- 日期：2026-12-10
- 分类：cs.CV
- 关键词：image enhancement
- arXiv：2612.16763v1

摘要：

Existing fundus image enhancement methods generally produce deterministic outputs and cannot indicate where an enhanced image may be unreliable, especially when image evidence conflicts with clinical-prompt information. We propose EU-Fusion, a clinical-prompt-guided framework that jointly enhances fundus images and estimates pixel-wise predictive uncertainty. A visual branch and a prompt-guided branch each predict Normal--Inverse-Gamma parameters over the mean and variance of pixel intensity, yielding an intensity...

### 11. GoLoIR: A Global-to-Local Image Restoration Agent with Closed-Loop Mixture-of-Skills Evolution

- 方向：底层视觉
- 作者：Qiyuan Guan, Xiang Chen, Jinshan Pan
- 日期：2026-12-10
- 分类：cs.CV
- 关键词：image restoration
- arXiv：2612.16716v1

摘要：

Real-world image restoration often involves multiple degradations with distinct spatial distributions, while restoration operations continuously alter the residual degradation state. Although image restoration agents can orchestrate specialized tools, coordinating restoration across spatial scales and composing reusable skills under evolving restoration states remain challenging. To this end, we propose a Global-to-Local Image Restoration (GoLoIR) agent, which integrates cross-scale restoration with mixture-of-skil...

### 12. Edit What Matters: Context-Aware Sparse Inference for Visual Editing

- 方向：底层视觉
- 作者：Daneul Kim, Masato Ishii, Akio Hayakawa, Takashi Shibuya, Jaesik Park, Yuki Mitsufuji
- 日期：2026-12-10
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.16694v1

摘要：

Pretrained image editors process every image token at every denoising step. As a result, a local edit costs as much as a full redraw. We present SLICE (Sparse Localized Inference for Context-Aware Editing), which runs the editor only on the tokens selected for an edit and their context, without retraining the editor or changing the number of steps. A single edit evaluation selects these tokens by comparing the predicted velocity with the velocity that would exactly reconstruct the source image, then discounting dif...

### 13. DirectCrowd: Direct Clean-Target Prediction with Conditional Diffusion for Crowd Density Forecasting

- 方向：底层视觉
- 作者：Miaogen Ling, Yuchen Ni, Yubao Sun
- 日期：2026-12-10
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.16686v1

摘要：

Anticipating crowd dynamics from historical density maps is challenging due to imperfect observations and uncertain future evolution. Existing deterministic forecasting methods often suffer from over-smoothed density maps with attenuated local density peaks. To overcome this limitation, we propose DirectCrowd, a conditional diffusion framework that reformulates crowd density forecasting as a generative prediction problem, producing future density maps with sharper spatial details and faithful crowd counts. Specific...

### 14. Diverse Style Transfer for Multiple Artists

- 方向：底层视觉
- 作者：Bin Liu, Wenhui Liu, Yubo Ma, Zhi-Fen He, Bo Li
- 日期：2026-12-10
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.16342v1

摘要：

Recent advances in single-reference image stylization have demonstrated remarkable style transfer quality. However, although some studies have attempted to model an artist's style from a collection of works, most existing methods still face two major limitations: the inability to handle multiple artistic domains (i.e., styles from different artists) and a lack of diversity in capturing the variations within an individual artist's style. To address these issues, we introduce a novel unified framework that not only m...

### 15. AnchorPoser: Real-Time Avatar Video from Noisy Wearables via Physics-Grounded Denoising and Room-Anchored Pose

- 方向：底层视觉
- 作者：Tarik Reza Toha, Gengwei Zhang, Zhenyu Wang, Tianlong Chen, Shahriar Nirjon
- 日期：2026-12-10
- 分类：cs.CV, cs.GR, cs.HC
- 关键词：denoising
- arXiv：2612.15958v1

摘要：

Video is the most direct record of human activity, but cameras are often unwelcome in private spaces. We ask whether wearable sensors can produce video of a person in their own room with no camera at run time. Existing wearable methods either drift or cannot place the person in the room. We present AnchorPoser, which reads six body-worn tags, each recording inertial (IMU) motion and distances to fixed ultra-wideband (UWB) anchors. A physics-grounded denoiser keeps the sensor physics and corrects each tag's readings...

### 16. MoLaW: Motion-Aligned Laplace-Pole Memory with Wavelet Refinement for All-in-One Video Restoration

- 方向：视频处理
- 作者：Zhuodong Jiang, Zinuo You, Alin Achim, Nantheera Anantrasirichai
- 日期：2026-12-09
- 分类：cs.CV
- 关键词：video restoration
- arXiv：2612.15315v1

摘要：

All-in-one video restoration must exploit complementary information across frames under unknown, compound, and time-varying degradations while limiting the propagation of corrupted or misaligned features. We propose MoLaW, a latent dynamical framework that couples motion-aligned latent states with a wavelet-domain reconstruction readout. These states accumulate input-derived information across frames and serve as temporal memory. A forced transport-reaction formulation motivates their input-driven local dynamics al...

### 17. RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing

- 方向：底层视觉
- 作者：Taiquan Chen, Chunshi Wang, Yawei Luo
- 日期：2026-12-09
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.15158v1

摘要：

Autoregressive video diffusion enables continuous generation with a fixed-size key-value (KV) cache, yet long rollouts still suffer from identity drift and quality degradation. Recent sink-based approaches retain opening frames as persistent anchors and remap their temporal positions within a sliding window. However, retaining these frames does not ensure that they are used. At the far end of the window they are attended far less than the frames near the current chunk, and moving them closer affects each temporal R...

### 18. DIFFSCHED: Closed-Loop Semantic Computation Scheduling for Efficient Compositional Text-to-Image Generation

- 方向：底层视觉
- 作者：Hongze Liu, Zhiyuan Zhang, Yan Wu, Mengru Wang, Jiong Lou, Chentao Wu, et al.
- 日期：2026-12-09
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.14925v1

摘要：

Text-to-image diffusion models still struggle with prompts that combine multiple objects, attributes, counts, and relations. Regional control can improve compositional accuracy, but fixed schedules may waste computation on resolved requirements while providing insufficient intervention for difficult ones. We propose , a closed-loop scheduling framework that adapts regional computation and semantic review during generation. Before sampling, role-specialized agents decompose the prompt into objects, relations, spatia...

### 19. RectifiedSF: Mamba-Fused Rectified Flow for Point Cloud Scene Flow Estimation

- 方向：底层视觉
- 作者：Yiming Chen, Xuezhi Xiang, Heqi Xiang, Xiaoheng Li, Wenwu Wang
- 日期：2026-12-09
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.14907v1

摘要：

3D scene flow estimation recovers per-point motion between consecutive point clouds, where ambiguous cross-frame correspondences remain a central obstacle. Existing diffusion-based methods estimate scene flow via conditional denoising, where training reference paths are typically curved and update directions vary with generation time. We propose RectifiedSF, to the best of our knowledge the first Rectified Flow framework for LiDAR scene flow, which formulates estimation as continuous probability transport from nois...

### 20. Collaborative Degradation Removal and Anatomical Preservation for Fundus Image Restoration

- 方向：底层视觉
- 作者：Fan Wu, Qingshan Hou, Min Xue, Peiyun Xue, Xuhui Huang, Huazhu Fu
- 日期：2026-12-09
- 分类：cs.CV
- 关键词：image restoration
- arXiv：2612.14768v1

摘要：

Fundus images are essential for clinical screening of major ocular diseases and assessment of retinal vascular health. Restoring low-quality fundus images requires removing complex degradations while preserving fine anatomical structures. The spatial overlap between degradation and tissue makes these objectives difficult to balance. We propose CoDAR-Net, a collaborative degradation- and anatomy-aware restoration network for fundus images. To provide coarse spatial priors for degraded regions and key structures, the...

### 21. Finding a Reference in the Reference-Free: Revealing Image Quality through Diffusion Inversion Gaussianity

- 方向：底层视觉
- 作者：Kejin Li, Fangyuan Qi, Yue Shi, Jiezhang Cao
- 日期：2026-12-09
- 分类：cs.CV
- 关键词：image quality assessment
- arXiv：2612.14590v2

摘要：

Diffusion models learn to generate natural images by transforming Gaussian noise into samples from a complex image distribution. While previous studies mainly exploit this forward generation process, we ask whether the inverse trajectory can reveal information about the observed image itself. We discover that diffusion inversion provides a measurable signal of observation-prior compatibility: high-quality images that better agree with the learned image distribution tend to recover terminal latents with Gaussian-lik...

### 22. Morph-VTON: Morphology-aware Virtual Try-on for Individualized Garment Adaptation

- 方向：底层视觉
- 作者：Tongze Wang, Jing Zhang
- 日期：2026-12-09
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.14561v1

摘要：

The same garment can drape differently on wearers of similar height and weight because their body proportions and local contours vary. We propose Morph-VTON, a diffusion-based framework for individualized garment adaptation that uses 3D body geometry estimated from a single image to capture wearer-specific variations in silhouette and folds while preserving the reference garment's cut and visual details. Its Multi-scale Morphology-aware Adapter encodes depth and surface normals rendered from the estimated body mesh...

### 23. Text-to-Image Faithfulness Metrics Track Intent, Not Realization

- 方向：底层视觉
- 作者：Chayan Malkari, Pranav Sai Reddi, Akhil Kuchibhotla, Grace Zheng, Ane Zuñiga
- 日期：2026-12-09
- 分类：cs.CV
- 关键词：denoising
- arXiv：2612.14328v1

摘要：

Text-to-image diffusion models often fail to render what a prompt asks for, and a growing set of faithfulness metrics is used to detect these failures. We show that three widely used metric families (Causal Relevance, cross-attention, VQAScore) agree with human judgment at high rates for the wrong reason: they behave like a predictor that ignores the image and relies on the prompt. This pattern was invisible in prior validation because the baselines used (chance, positional heuristics, attention scrambling) pass wh...

### 24. DiGAConv: Diffusion-driven Guidance-modulated Adaptive Convolution for Pansharpening

- 方向：底层视觉
- 作者：Chenghao Yue, Ran Ran, Yu Zhong, Zihan Cao, Hong-Xia Dou, Liang-Jian Deng
- 日期：2026-12-09
- 分类：cs.CV
- 关键词：image super-resolution
- arXiv：2612.14232v1

摘要：

Standard convolutional kernels in pansharpening often face challenges due to spatial invariance, resulting in limited adaptability and efficiency in feature extraction. To tackle these issues, we introduce an innovative approach called Diffusion-driven Guidance-modulated Adaptive Convolution (DiGAConv), which utilizes structural guidance to modulate convolutional kernels. In our method, guidance is extracted from ground truth (GT) images during the training phase, while during inference, a diffusion model generates...

### 25. Q-Compass: Quality-Anchored Self-Distilled Policy Optimization for Image Quality Assessment

- 方向：底层视觉
- 作者：Qiang Li, Xinjie Zhang, Zhuo Chen, Axi Niu, Wei Dong, Peng Wu, et al.
- 日期：2026-12-09
- 分类：cs.CV
- 关键词：image quality assessment
- arXiv：2612.14195v1

摘要：

Reasoning-based image quality assessment (IQA) methods leverage Group Relative Policy Optimization (GRPO) to improve interpretability and generalization. However, GRPO optimizes local relative winners within sampled group trajectories and employs only a single final score to reward the entire reasoning process, which fails to sample globally optimal trajectories for challenging cases and provide faithful supervision for the reasoning process. To address these limitations, we propose Q-Compass, which leverages quali...

### 26. Towards Fine-Grained Scalable Video Compression

- 方向：视频处理
- 作者：Siyue Teng, Ge Gao, Fan Zhang, David Bull
- 日期：2026-12-09
- 分类：eess.IV, cs.CV, cs.MM
- 关键词：video compression
- arXiv：2612.14173v1

摘要：

Scalable video coding encodes a video once and lets each receiver decode, from a subset of the same bitstream, the quality that matches its bandwidth. However, existing neural scalable video coding methods usually rely on a small number of predefined layers or stages, resulting in sparse reconstruction points and a limited quality range. When the desired reconstruction quality falls outside this scalable range, additional layers must be trained or independently encoded bitstreams are still required, which weakens t...

### 27. FourRestore: Exploring Lightweight Architectures for Composite Image Restoration

- 方向：底层视觉
- 作者：Aneesh Vyas, Judith Nkechinyere Njoku, Gregory Saul, Diksha Shukla
- 日期：2026-12-08
- 分类：cs.CV
- 关键词：image restoration
- arXiv：2612.13873v1

摘要：

Composite image restoration must balance restoration quality and model complexity when recovering images affected by multiple degradations. We investigate lightweight architectural choices for scene-conditioned restoration through FourRestore, a resolution-aware encoder-decoder combining local channel processing, window attention, and shared frequency-domain processing. At its deepest stage, a gated frequency module separates low- and high-frequency features and uses scene-conditioned prototype routing to generate...

### 28. VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models

- 方向：底层视觉
- 作者：Zijing Hu, Fengda Zhang, Kesen Zhao, Jiachun Pan, Mingze Zhou, Weijia Wu, et al.
- 日期：2026-12-08
- 分类：cs.RO, cs.CV
- 关键词：low-level vision
- arXiv：2612.13611v1

摘要：

Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning and subtask-conditioned action generation. Existing approaches based on vision-language models (VLMs) can overlook key events in robot videos, limiting the accu...

### 29. Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation

- 方向：底层视觉
- 作者：Moyang Liu, Chen Gao, Yuhang Zheng, Yujie Zang, Qingda Hu, Yupeng Zheng, et al.
- 日期：2026-12-08
- 分类：cs.RO, cs.CV
- 关键词：denoising
- arXiv：2612.13532v1

摘要：

We introduce TouchAtlas, a large-scale vision-tactile-language-action dataset of 32,081 multimodal trajectories across 105 tasks and 26 contact behaviors, capturing diverse within-task strategies, shared contact behaviors under different task constraints, and outcomes spanning success, recovery, partial success, and failure. We further propose TouchCompass, a hierarchical visuo-tactile world action modeling paradigm that closes the tactile feedback loop at both the execution and prediction levels. Specifically, tou...

### 30. Sparsity for Streaming: Towards Real-Time Video Editing on Minimax-H3

- 方向：底层视觉
- 作者：Zhonghao Dai, Yunfeng Wu, Songhua Liu
- 日期：2026-12-08
- 分类：cs.CV, cs.AI
- 关键词：denoising
- arXiv：2612.13358v1

摘要：

Modern video generators built on multimodal diffusion transformers (MMDiTs), such as H3, rely on multimodal attention to flexibly handle text-to-video, image-to-video, and video-to-video generation within a single model. In video editing, however, such full bidirectional attention poses two challenges: target video frames depend on future video frames, preventing streaming, and attention cost grows quadratically with video length, slowing down editing. To address these challenges, we propose F$^2$Edit, a framework...

## 关键词配置

本期筛选来自仓库 `config.yaml`。如果希望增加方向，可以在 `keywords` 下新增分组和 `filters`。

Markdown 文件：`2026-12-14-low-level-vision-video-papers.md`
