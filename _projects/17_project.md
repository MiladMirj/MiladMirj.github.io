---
layout: page
title: "Video tracklet profiler and refinement"
description: "Improving human tracking in difficult scenarios (2026)"
icon: fa-bullseye
category: Research
importance: 5
---

<p style="text-align: justify;">The Profiler project enhances human detection and tracking in difficult scenarios. The pipeline includes a shot-transition detector, a robust human detector, and feature extraction (AdaFace and TransReID). ByteTrack produces the initial tracklets, and a ground-truth matcher categorizes the tracker outputs (pure, clean switch, fragmented, chaos drift). A profiler script extracts descriptive data from them, which was used to design a synthetic dataset for training a deep learning model that refines the initial tracklets from features, confidence, and spatial information. Python.</p>
