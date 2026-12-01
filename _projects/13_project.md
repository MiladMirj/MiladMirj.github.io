---
layout: page
title: "Robust video summarization (SumRob)"
description: "Context sensitivity analysis and set-consistency training (2026)"
icon: fa-shield-alt
category: Research
importance: 1
---

<p style="text-align: justify;">We evaluate video summarization as a dual-axis problem: besides clean benchmark accuracy, we measure how stable the frame-importance ranking is under contextual perturbations. SumRob is a label-free robustness benchmark featuring a Context Sensitivity Index (CSI) that measures self-contradiction under environmental changes, and an identifiability analysis based on the slowness eigengap showing that context and content subspaces are deeply entangled. For reliable selection when features cannot be cleaned, we propose a scale-invariant set-consistency training method built on a differentiable perturbed top-k operator. We validate the techniques across several temporal-attention architectures and large-scale datasets (TVSum, SumMe, and Mr.HiSum) and release the measurement infrastructure for reproducibility. Python, PyTorch.</p>
