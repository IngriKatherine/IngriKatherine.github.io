---
layout: page
title: Multi-label leaf disease classification
description: ConvNeXt and EVA-02 ensemble, micro-F1 0.929 on the hidden leaderboard
img: assets/img/projects/card-tree.jpg
importance: 2
category: machine learning
github: https://github.com/IngriKatherine/DL_Convolution
---

Each photo of a leaf can show several of six disease classes at once, so this is a **multi-label** problem trained with binary cross-entropy. The data has 15,823 photos at about 4000 × 2672 pixels, with strong class imbalance.

## Result

The final model is an ensemble of 10 networks, one per fold of a 5-fold cross-validation: five ConvNeXt-Tiny CNNs at 640 × 960 and five EVA-02 Base vision transformers at 448 × 672, blended 30/70.

| Measure                                     | Micro-F1   |
| ------------------------------------------- | ---------- |
| Out-of-fold, 13,030 training images         | 0.9362     |
| Local test split, 2,793 images              | 0.9327     |
| Hidden leaderboard                          | **0.9294** |
| First model (my own CNN trained from scratch) | 0.9080   |

## What made the difference

- **Fine-tuning a pretrained CNN** instead of training from scratch gave the largest single gain.
- **Every decision was made on out-of-fold predictions**, so the test split stayed an honest check.
- **The last model was chosen for how different its mistakes were** from the existing models, not for how strong it looked alone.

**Tools:** Python, PyTorch, timm, scikit-learn.

**Code:** [DL_Convolution on GitHub](https://github.com/IngriKatherine/DL_Convolution)
