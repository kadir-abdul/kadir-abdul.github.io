---
title: "What Do Visual-Head Discovery Scores Actually Find? Attention Source, Necessity, and Random-Control Pitfalls in Vision-Language Models"
collection: publications
category: preprints
permalink: /publication/2026-visual-head-discovery
date: 2026-10-15
venue: "arXiv preprint"
paperurl: "https://arxiv.org/abs/2610.13111"
projecturl: "https://mak-ta-reque.github.io/headfinder-page/"
codeurl: "https://github.com/Mak-Ta-Reque/headfinder"
authors: "Abdul Kadir and Daniel Sonntag"
citation: 'Md Abdul Kadir and Daniel Sonntag. (2026). "What Do Visual-Head Discovery Scores Actually Find? Attention Source, Necessity, and Random-Control Pitfalls in Vision-Language Models." arXiv:2610.13111.'
excerpt: "headfinder: model-agnostic discovery and causal validation of visual attention heads across LVLMs, medical LVLMs, diffusion transformers, SAM 3, and robotics VLAs."
---

Visual-head discovery scores are widely used to find the attention heads that "look at" an image, but what do they actually find? We introduce **headfinder**, a model-agnostic toolkit that discovers visual attention heads with a referring and query-span method and validates them causally through head steering and knockout, always against layer-matched random controls.

Across LVLMs, a medical LVLM, diffusion transformers, SAM 3, and robotics VLAs, the discovered heads are causally important far beyond random:

- **MedGemma-1.5-4B:** 16 of 272 heads (5.9%) reach a steering score of +0.794 (random: +0.009) and a knockout score of +0.554 (random: +0.041).
- **Qwen3-VL-4B:** steering +0.967, knockout +0.646.
- **SAM 3:** the top-3 heads alone give a COCO Dice of 0.894.
- **SmolVLA:** knocking out action-expert cross-attention heads is 18.7× more damaging than random.

[arXiv:2610.13111](https://arxiv.org/abs/2610.13111) · [Project page](https://mak-ta-reque.github.io/headfinder-page/) · [Code](https://github.com/Mak-Ta-Reque/headfinder) · [Poster (PDF)](https://mak-ta-reque.github.io/headfinder-page/assets/headfinder_poster.pdf) · `pip install headfinder`
