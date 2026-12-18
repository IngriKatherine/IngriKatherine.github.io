---
layout: page
title: Leaf images with an MLP only
description: From 0.39 to 0.91 by engineering features for an ensemble of 15 MLPs
img: assets/img/projects/dl_augmentation.png
importance: 4
category: machine learning
github: https://github.com/IngriKatherine/DL_ImageClassification
---

The task: classify leaf photos into six classes using **only fully connected layers**, no convolution. Random guessing scores about 16.7%.

The largest gain came from changing the input, not the network. A dense layer has one weight per pixel position, so it cannot recognize a lesion wherever it appears. **Histograms of colour and texture count a lesion the same wherever it is**, giving the MLP the position invariance the rules forbid getting from convolution.

| Day | Main change                                                          | Local test score |
| --- | -------------------------------------------------------------------- | ---------------- |
| 1   | Baseline MLP on 200 × 200 raw pixels                                 | 0.391            |
| 3   | Adam, BatchNorm, Kaiming initialization, deeper and narrower network | 0.420            |
| 4   | Geometric data augmentation                                          | 0.473            |
| 5   | Early stopping, learning-rate schedule, class weights                | 0.497            |
| 6   | **Feature MLP** on colour and texture histograms                     | 0.847            |
| 7   | 5-fold ensembles, test-time crops, spot and metadata features        | **0.908**        |

{% include figure.liquid path="assets/img/projects/dl_augmentation.png" title="Geometric data augmentation preview" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    Each row is one training leaf (left) followed by five random versions of it: flips, rotations of up to 20°, and zooms and shifts of up to 10%, with mirrored edges so no black corners appear.
</div>

The score is (macro F1 + Cohen's κ) / 2 on a held-out test split; accuracy of the final model is 0.923.

**Tools:** Python, TensorFlow/Keras, scikit-learn.

**Code:** [DL_ImageClassification on GitHub](https://github.com/IngriKatherine/DL_ImageClassification)
