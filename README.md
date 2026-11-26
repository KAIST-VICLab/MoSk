<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo_dark.svg">
  <img src="assets/logo.svg" alt="MoSk" width="400">
</picture>

<h2>MoSk: A Unified Motion-Skeleton Foundation Model for<br>Human Motion Understanding and Generation</h2>

<div>
    <a href='https://therealchenyun.github.io/' target='_blank'>Yun Chen</a><sup>1</sup>&nbsp;&nbsp;&nbsp;&nbsp;
    <a href='https://www.viclab.kaist.ac.kr' target='_blank'>Munchurl Kim</a><sup>1&dagger;</sup>&nbsp;&nbsp;&nbsp;&nbsp;
    <a href='https://jeonghyeokdo.github.io/' target='_blank'>Jeonghyeok Do</a><sup>1&dagger;</sup>
</div>
<br>
<div>
    <sup>&dagger;</sup>Co-corresponding authors
</div>
<div>
    <sup>1</sup>Korea Advanced Institute of Science and Technology, South Korea
</div>

<div>
    <h4 align="center">
        <a href="https://kaist-viclab.github.io/MoSk_site/" target='_blank'>
        <img src="https://img.shields.io/badge/🏠-Project%20Page-blue">
        </a>
        <!-- ARXIV_BADGE_START --><a href="https://arxiv.org/abs/2611.34022" target="_blank"><img src="https://img.shields.io/badge/arXiv-2611.34022-b31b1b.svg" alt="arXiv"></a><!-- ARXIV_BADGE_END -->
        <img src="https://img.shields.io/badge/🤗-Models%20Coming%20Soon-lightgrey">
        <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/KAIST-VICLab/MoSk">
    </h4>
</div>
</div>

---

> **Note** — Code and pre-trained weights will be released in this repository soon.
> The [project page](https://kaist-viclab.github.io/MoSk_site/) carries the full set of results
> in the meantime.

**MoSk** is, to the best of our knowledge, the *first* **motion-skeleton foundation model**: a single
self-supervised encoder trained on motion datasets and skeleton datasets together, and used for both action
understanding and motion generation.

* 🧩 **One corpus, two data sources.** 1.47M clips (2,175 hours) from four motion and three skeleton datasets in
  three native skeleton formats, standardized to 3D joint positions in a common coordinate frame. Training uses
  neither action labels nor captions.
* 🔤 **Joint-name embeddings.** A frozen CLIP text encoder embeds each joint's anatomical *name* and *side*, a
  shared anatomical reference across skeleton formats for the encoder inputs and the decoder queries.
* 🎭 **Masked motion modeling.** 90% of the tokens are masked; a cross-attention decoder reconstructs joint
  velocities from the encoder's features of the visible tokens.
* 🏃 **Understanding.** 94.0% on NTU-60 X-View and 69.4% on PKU-MMD II under linear evaluation, 77.0% on NTU-60
  X-Sub with 1% of the labels, and transfer to unseen Kinect v1 and OpenNI skeleton formats.
* 🎬 **Generation.** As a frozen representation-alignment teacher, MoSk lowers FID in 15 of 16 settings across four
  datasets and two backbones, with no additional inference cost.

---

## Motivation

<div align="center">
    <img src="assets/motivation.png" alt="Motivation of MoSk: motion datasets and skeleton datasets are complementary" width="62%">
</div>

Motion datasets are large and diverse but often lack recognition protocols. Skeleton datasets provide such protocols
but have limited scale and action coverage. MoSk integrates both sources into a unified corpus and is trained as a
motion foundation model for both understanding and generation.

---

## Overview of MoSk

![framework](assets/framework.png)

**(a)** MoSk learns from a combined corpus of motion and skeleton sequences with different joint sets through masked
modeling. Joint-name embeddings provide a shared anatomical reference across these formats; decoder queries combine
a shared learnable vector with joint-name embeddings to specify which joints to reconstruct from the encoded context.
**(b)** The frozen encoder (except during full fine-tuning) supports action recognition via a classification head and
guides motion generators via training-time feature alignment:

```
L = L_flow + λ · L_REPA        (λ = 0.5)
```

MoSk provides feature-level guidance only during training, so it adds no inference cost.

---

## Method

* **Input** — every clip is converted to 3D joint positions (`+y` up, floor at `y = 0`, initial facing along `+z`)
  and sampled to `T = 64` frames; each dataset keeps its own joint set.
* **Tokens** — temporal patches of `P_T = 4` frames per joint, embedded by a shared linear projection.
* **Joint names** — a frozen CLIP ViT-B/32 text encoder encodes each joint's anatomical name (e.g. *wrist*) and side
  (*left*, *right*, *middle*) separately; trainable projections add both to the tokens.
* **Encoder** — ViT with 1D temporal RoPE and SwiGLU feed-forward layers. The default **MoSk-L** has 24 layers,
  width 1024 and 16 attention heads (304M parameters). Other variants: MoSk-S (8 layers, width 256, 6.6M), MoSk-M
  (12, 768, 86M) and MoSk-XL (32, 1280, 631M).
* **Decoder** — 4 cross-attention Transformer blocks (width 384, 8 heads); the queries are a shared learnable vector
  plus the joint-name embeddings.
* **Masking** — random joint dropout (`p = 0.5`, up to 40% of the joints), then uniform random masking or the
  semantic tube masking of SLiM with equal probability; 90% of the tokens are masked overall.
* **Objective** — masked motion modeling on joint velocities (frame-to-frame displacement), following MAMP, with the
  motion-energy focal weighting of AMR; the loss is computed on masked positions only.
* **Schedule** — 75 epochs (93,750 steps), AdamW, learning rate `4e-4`, weight decay 0.05, batch size 256.

---

## Training corpus

Motion and skeleton datasets keep their native skeleton formats, and annotations are not used for training.
Kinect v1 and OpenNI formats are excluded from training and kept for unseen-format evaluation.

| Dataset | Annotation | Clips | Hours |
| :--- | :---: | ---: | ---: |
| *Motion (SMPL, 22 joints / KIT, 21 joints)* |  |  |  |
| HumanML3D | text | 12,326 | 24.2 |
| KIT-ML | text | 3,386 | 10.4 |
| MotionMillion | text | 595,422 | 819.6 |
| RoMo | text | 766,864 | 1,166.2 |
| *Skeleton (Kinect v2, 25 joints)* |  |  |  |
| NTU RGB+D 60 / 120 | 120 actions | 18,757 | 12.8 |
| PKU-MMD II | 41 actions | 728 | 5.7 |
| ETRI-Activity3D | 55 actions | 67,622 | 136.4 |
| **Total (3 formats)** |  | 1,465,105 | 2,175.4 |

![ntu_corpus](assets/ntu_corpus.png)

NTU-60 is a subset of NTU-120, so MoSk uses only NTU-120. It keeps the clips in the intersection of the NTU-120
X-Sub and X-Set training splits and excludes NTU-60 X-View test clips: 18,757 training clips that overlap none of
the four official NTU test sets, so every protocol is evaluated on its full official test set.

---

## Results

Unless a variant is named, MoSk is the default MoSk-L encoder (24 layers, width 1024, 304M parameters).

### Linear and semi-supervised evaluation

Top-1 accuracy (%), joint stream. Linear evaluation keeps MoSk frozen and trains only the classifier on all training
samples. Semi-supervised evaluation uses full fine-tuning: MoSk is fine-tuned together with the classifier on 1% or
10% of the NTU-60 training samples.

| Method | Venue | NTU-60 X-Sub | NTU-60 X-View | NTU-120 X-Sub | NTU-120 X-Set | PKU-MMD II X-Sub | X-Sub 1% | X-Sub 10% | X-View 1% | X-View 10% |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| *Sensor-specific representation: one model per dataset* |  |  |  |  |  |  |  |  |  |  |
| MAMP | ICCV'23 | 84.9 | 89.1 | 78.6 | 79.1 | 53.8 | 66.0 | 88.0 | 68.7 | 91.5 |
| SCD-Net | AAAI'24 | 86.6 | 91.7 | 76.9 | 80.1 | 54.0 | 69.1 | 82.2 | 66.8 | 85.8 |
| S-JEPA | ECCV'24 | 85.3 | 89.8 | 79.6 | 79.9 | 53.5 | 67.5 | 88.4 | 69.1 | 91.4 |
| MacDiff | ECCV'24 | 86.4 | 91.0 | 79.4 | 80.2 | – | 65.6 | 88.2 | <ins>77.3</ins> | 92.5 |
| USDRL | AAAI'25 | 85.2 | 91.7 | 76.6 | 78.1 | 54.4 | 57.3 | 80.2 | 60.7 | 84.0 |
| GFP | ICCV'25 | 85.9 | 92.0 | 79.1 | 80.3 | 56.2 | 71.8 | 88.7 | 72.9 | 92.1 |
| STARS | WACV'26 | 87.1 | 90.9 | 79.9 | 80.8 | 52.7 | 69.1 | 88.0 | 72.9 | 91.8 |
| AMR | CVPR'26 | 87.4 | 92.3 | 81.1 | 81.9 | 60.3 | <ins>72.2</ins> | 89.0 | 74.4 | <ins>92.7</ins> |
| DiMoP | TBIOM'26 | 86.8 | 91.9 | 80.7 | 81.8 | – | 70.1 | 88.4 | 71.2 | 92.3 |
| Path-JEPA | ECCV'26 | 87.6 | 92.9 | **81.5** | 81.8 | 56.7 | <ins>72.2</ins> | <ins>89.1</ins> | 71.8 | 92.1 |
| SLiM | NeurIPS'26 | <ins>87.9</ins> | <ins>93.2</ins> | <ins>81.2</ins> | **83.6** | 59.7 | 72.1 | 88.8 | 75.8 | 91.9 |
| *Sensor-unified representation: skeleton data* |  |  |  |  |  |  |  |  |  |  |
| SOfA | arXiv'26 | 87.0 | 92.6 | 79.5 | 82.0 | <ins>67.1</ins> | 71.6 | – | 74.2 | – |
| *Motion-skeleton unified representation* |  |  |  |  |  |  |  |  |  |  |
| MoSk (skeleton data only) | – | 87.2 | 93.4 | 78.8 | 81.8 | 67.8 | 77.8 | 90.7 | 79.4 | – |
| MoSk (motion data only) | – | 80.0 | 86.4 | 69.4 | 72.3 | 56.0 | 59.5 | 87.0 | 61.1 | – |
| **MoSk (Ours)** | – | **88.5** | **94.0** | 81.1 | <ins>83.3</ins> | **69.4** | **77.0** | **91.4** | **78.1** | **95.4** |

**Bold** = best, <ins>underline</ins> = second best, excluding the skeleton-only and motion-only variants.
SOfA uses a filtered X-View test subset.

MoSk outperforms the dataset-specific specialists on both NTU-60 protocols and on PKU-MMD II, and the combined
corpus gives higher accuracy than either source alone on all five linear protocols. With 1% of the labels on NTU-60
X-Sub it is 4.8%-point above AMR and Path-JEPA.

### Unseen skeleton formats

Linear evaluation (top-1 accuracy, %) on Kinect v1 (20 joints) and OpenNI (15 joints) skeletons, which are never
seen during MoSk pre-training. Joints are matched by name, with the same encoder and protocol as above.

| Method | MSR-Action3D | UT-Kinect | Florence-3D | SBU-Interaction |
| :--- | :---: | :---: | :---: | :---: |
| *Fully supervised, target skeleton seen (reference, not ranked)* |  |  |  |  |
| Best reported | 84.5 | 96.5 | 94.4 | 98.5 |
| *Sensor-specific representation* |  |  |  |  |
| SkeletonMAE | – | – | 66.8 | 73.1 |
| MAMP | – | – | 73.7 | 80.2 |
| *Sensor-unified representation (skeleton data)* |  |  |  |  |
| SOfA | **82.2**<sup>†</sup> | <ins>97.0</ins><sup>†</sup> | <ins>91.7</ins> | **97.0** |
| *Motion-skeleton unified representation* |  |  |  |  |
| **MoSk (Ours)** | <ins>81.0</ins> | **98.0** | **96.5** | <ins>94.8</ins> |

<sup>†</sup> Dataset included in SOfA's pre-training data. SkeletonMAE and MAMP results are from SOfA.

MoSk exceeds the fully supervised references on UT-Kinect and Florence-3D, and improves on SOfA by 4.8%-point on
Florence-3D.

### Full fine-tuning

Top-1 accuracy (%), joint stream. MoSk is fine-tuned together with a linear classifier on all training clips for 100
epochs, following MAMP. The fully supervised methods in the first block report multi-stream ensemble results.

| Method | Venue | NTU-60 X-Sub | NTU-60 X-View | NTU-120 X-Sub | NTU-120 X-Set | NW-UCLA X-View |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| *Fully supervised, target skeleton seen (reference, not ranked)* |  |  |  |  |  |  |
| SkateFormer | ECCV'24 | 93.5 | 97.8 | 89.8 | 91.4 | 98.3 |
| ProtoGCN | CVPR'25 | 93.8 | 97.8 | 90.9 | 92.2 | – |
| Hyper-GCN | ICCV'25 | 93.7 | 97.8 | 90.9 | 92.0 | 97.6 |
| Gamba | CVPR'26 | 93.4 | 97.3 | 90.1 | 91.9 | 97.3 |
| *Sensor-specific representation* |  |  |  |  |  |  |
| SkeletonMAE | ICMEW'23 | 86.6 | 92.9 | 76.8 | 79.1 | – |
| MotionBERT | ICCV'23 | 93.0 | 97.2 | – | – | – |
| MAMP | ICCV'23 | <ins>93.1</ins> | <ins>97.5</ins> | <ins>90.0</ins> | 91.3 | – |
| MacDiff | ECCV'24 | 92.7 | 97.3 | – | – | – |
| STARS | WACV'26 | 93.0 | <ins>97.5</ins> | 89.9 | <ins>91.4</ins> | – |
| *Motion-skeleton unified representation* |  |  |  |  |  |  |
| MoSk (no pre-training) | – | 84.5 | 94.5 | 78.1 | 81.6 | 84.9 |
| **MoSk (Ours)** | – | **94.1** | **98.7** | **90.3** | **92.4** | **97.2** |

MoSk surpasses the fully supervised multi-stream references on both NTU-60 protocols and NTU-120 X-Set. Without
self-supervised pre-training, the same architecture is 4.2–12.3%-point lower.

### Motion generation with MoSk alignment

Each backbone is trained with and without REPA-style alignment to frozen MoSk under the same schedule. MotionJiT
(JiT) adapts JiT with four-frame patch tokens; MotionPiT (PiT) adapts PixelDiT using per-frame tokens. The first six
value columns are unconditional generation (FID<sup>∅</sup>: unconditional FID; Skate: foot-skating rate as a
fraction; Jerk in m/s<sup>3</sup>), the last six text-to-motion generation. **Bold** = better of each pair.

| Alignment | JiT FID<sup>∅</sup> ↓ | JiT Skate ↓ | JiT Jerk ↓ | PiT FID<sup>∅</sup> ↓ | PiT Skate ↓ | PiT Jerk ↓ | JiT FID ↓ | JiT R@1 ↑ | JiT MM-Dist ↓ | PiT FID ↓ | PiT R@1 ↑ | PiT MM-Dist ↓ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| *HumanML3D* |  |  |  |  |  |  |  |  |  |  |  |  |
| None | 0.692 | 0.168 | 139 | 0.326 | 0.114 | 119 | 0.052 | **0.575** | 2.65 | 0.050 | 0.571 | 2.68 |
| **+ MoSk (Ours)** | **0.461** | **0.133** | **97** | **0.310** | **0.110** | **96** | **0.046** | **0.575** | **2.64** | **0.049** | **0.573** | **2.66** |
| *KIT-ML* |  |  |  |  |  |  |  |  |  |  |  |  |
| None | 1.667 | 0.276 | 75 | 1.512 | **0.261** | 80 | **0.215** | 0.446 | 2.74 | 0.147 | 0.461 | **2.56** |
| **+ MoSk (Ours)** | **1.322** | **0.272** | **70** | **1.297** | 0.265 | **68** | 0.218 | **0.454** | **2.70** | **0.139** | **0.464** | 2.63 |
| *MotionMillion* |  |  |  |  |  |  |  |  |  |  |  |  |
| None | 71.71 | 0.114 | 314 | 64.31 | **0.085** | 318 | 32.19 | 0.800 | 23.87 | 30.79 | 0.809 | 23.69 |
| **+ MoSk (Ours)** | **61.96** | **0.095** | **248** | **62.95** | **0.085** | **261** | **28.36** | **0.813** | **23.53** | **26.97** | **0.814** | **23.54** |
| *RoMo* |  |  |  |  |  |  |  |  |  |  |  |  |
| None | 15.35 | 0.139 | 472 | 7.79 | 0.083 | 496 | 17.35 | 0.431 | 33.03 | 17.33 | 0.433 | 33.04 |
| **+ MoSk (Ours)** | **9.68** | **0.092** | **371** | **6.44** | **0.073** | **423** | **15.27** | **0.435** | **32.98** | **15.31** | **0.436** | **33.00** |

Alignment lowers unconditional FID and jerk in all eight dataset–backbone pairs, by up to 9.75 FID on MotionMillion,
and text-to-motion FID by up to 3.83.

![t2m](assets/t2m.jpg)

Text-to-motion generation on MotionMillion and RoMo with identical captions, sequence lengths and initial noise.
Insets zoom in on foot contacts, with sliding marked in red; labels report foot-skating rate and mean joint jerk
(m/s<sup>3</sup>).

![uncond](assets/uncond.jpg)

Unconditional generation on HumanML3D and MotionMillion with the same sequence length and initial noise.

### Ablations

**Data sampling ratio.** *p*<sub>K</sub> is the probability of sampling skeleton data; Skel. and Motion are the
exposure multipliers of the two data sources. Understanding uses linear evaluation (NTU: X-Sub); generation uses
MotionJiT on HumanML3D (FID<sup>∅</sup>) and MotionMillion (FID and R@1), mean ± std. over three seeds.

| p<sub>K</sub> | Skel. | Motion | NTU-60 | NTU-120 | PKU-MMD II | ETRI-Act | NW-UCLA | FID<sup>∅</sup> ↓ | FID ↓ | R@1 ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| *No REPA alignment with MoSk* |  |  |  |  |  |  |  | 0.692 | 32.19 | 0.800 |
| 100% | 138× | 0.0× | 87.2 | 78.8 | 67.8 | 88.0 | **95.9** | 0.498<sub>±0.037</sub> | 28.19<sub>±1.20</sub> | 0.811<sub>±0.000</sub> |
| **80%** | 110× | 2.1× | **88.5** | **81.1** | 69.4 | **89.7** | 94.2 | 0.461<sub>±0.049</sub> | 28.36<sub>±0.28</sub> | **0.813**<sub>±0.000</sub> |
| 50% | 69× | 5.3× | 88.3 | 81.0 | **69.5** | 89.0 | 93.8 | 0.518<sub>±0.038</sub> | 28.92<sub>±0.20</sub> | 0.810<sub>±0.002</sub> |
| 20% | 28× | 8.4× | 86.9 | 79.1 | 64.5 | 87.7 | 95.3 | 0.466<sub>±0.043</sub> | 28.48<sub>±0.66</sub> | 0.809<sub>±0.002</sub> |
| 0% | 0× | 10.6× | 80.0 | 69.4 | 56.0 | 82.3 | 90.9 | **0.454**<sub>±0.043</sub> | **27.30**<sub>±0.63</sub> | **0.813**<sub>±0.003</sub> |

Adding motion data at *p*<sub>K</sub> = 80% improves recognition over skeleton-only training on NTU-60, NTU-120,
PKU-MMD II and ETRI-Activity3D; motion-only training gives the lowest mean FID. *p*<sub>K</sub> = 80% is the default.

**Training components.** Linear evaluation accuracy (%) with MoSk-S, averaged by skeleton format: seen Kinect v2
(*J* = 25), unseen Kinect v1 (*J* = 20) and OpenNI (*J* = 15). Avg. is the mean over eight benchmarks.

| Enc. anatomy | Enc. side | Dec. anatomy | Dec. side | Seen (J = 25) | Unseen (J = 20) | Unseen (J = 15) | Avg. |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| ✓ | ✓ | ✓ | ✓ | 71.5 | 87.7 | 92.1 | **82.7** |
| ✓ | ✗ | ✓ | ✓ | 71.3 | 86.5 | 91.1 | 82.0 |
| ✗ | ✓ | ✓ | ✓ | 71.5 | 87.1 | 91.0 | 82.2 |
| ✗ | ✗ | ✓ | ✓ | 70.7 | 86.4 | 89.2 | 81.2 |
| ✓ | ✓ | ✓ | ✗ | 71.0 | 86.6 | 91.4 | 82.0 |
| ✓ | ✓ | ✗ | ✓ | 70.7 | 86.8 | 91.8 | 82.0 |
| ✓ | ✓ | ✗ | ✗ | 70.5 | 87.5 | 90.0 | 81.8 |
| ✗ | ✗ | ✗ | ✗ | 71.2 | 87.8 | 91.1 | 82.4 |
| No random joint drop |  |  |  | 71.3 | 86.5 | 91.0 | 81.9 |
| Random masking only |  |  |  | 71.6 | 86.5 | 91.4 | 82.1 |
| Semantic-tube masking only |  |  |  | 69.8 | 86.5 | 91.5 | 81.5 |
| Raw sequence X as target |  |  |  | 63.1 | 83.4 | 87.7 | 76.8 |

Predicting frame-to-frame displacement instead of raw coordinates has the largest effect (+5.9%-point on average).

More results (transfer to video-estimated 2D skeletons, encoder scale, clip length, additional generation metrics
and more samples) are on the [project page](https://kaist-viclab.github.io/MoSk_site/).

---

## Code release

Code and pre-trained weights are **not yet public**. This repository will be populated with:

- [ ] Pre-training code and configs for the unified motion-skeleton corpus
- [ ] Preprocessing scripts for the motion and skeleton datasets
- [ ] Linear / semi-supervised / fine-tuning evaluation
- [ ] Motion generation with MoSk alignment (MotionJiT and MotionPiT)
- [ ] MoSk pre-trained encoder weights

⭐ Star or watch this repository to be notified when it lands.

---

## News

- **Nov 2026:** Project page released

---

## Reference

```BibTeX
@article{chen2026mosk,
  title={MoSk: A Unified Motion-Skeleton Foundation Model for Human Motion Understanding and Generation},
  author={Chen, Yun and Kim, Munchurl and Do, Jeonghyeok},
  journal={arXiv preprint arXiv:2611.34022},
  year={2026}
}
```

Our prior work on skeleton representation learning, [SOfA](https://github.com/KAIST-VICLab/SOfA) ([project page](https://kaist-viclab.github.io/SOfA_site/)):

```BibTeX
@article{do2026sofa,
  title={One for All: Generalist Foundation Model for Cross-Sensor Skeleton Representation Learning},
  author={Do, Jeonghyeok and Chen, Yun and Kim, Munchurl},
  journal={arXiv preprint arXiv:2609.07078},
  year={2026}
}
```

## Acknowledgements

This work builds on ideas from [MAE](https://github.com/facebookresearch/mae), [MAMP](https://github.com/maoyunyao/MAMP),
[REPA](https://github.com/sihyun-yu/REPA), [CLIP](https://github.com/openai/CLIP) and [JiT](https://github.com/LTH14/JiT).
We thank the authors of the public motion and skeleton datasets that make a unified corpus possible.

---
