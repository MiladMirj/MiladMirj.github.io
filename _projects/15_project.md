---
layout: page
title: "Graph-based video summarization"
description: "A two-floor graph neural network with score-guided topological rewiring (2026)"
icon: fa-project-diagram
category: Research
importance: 3
---

<p style="text-align: justify;">A video is modelled as a graph of frames, and a model learns to score each frame by its importance. The framework introduces a hybrid edge-construction method that combines temporal proximity, feature similarity, and contrastive scene-cut connections, together with a two-floor architecture: a frame-level graph builds rich per-frame representations and a latent dynamic graph distills them into a compact set of tokens for global reasoning. A score-guided iterative rewiring mechanism refines the graph topology during training so that informative frames become progressively better connected. On TVSum and SumMe under a rigorous correlation-based protocol, and through extensive ablations, the model is competitive with established methods such as VideoSAGE, PGL-SUM, and A2Summ while clarifying which design choices actually drive performance. Python, PyTorch, PyTorch Geometric.</p>
