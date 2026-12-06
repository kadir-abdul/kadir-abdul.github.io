---
permalink: /
title: "About"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<div class="hero">
  <p class="hero__eyebrow">AI Researcher · DFKI · University of Oldenburg</p>
  <h1 class="hero__title">What do large models actually compute, and how do we fix them when they are wrong?</h1>
  <p class="hero__lead">I'm Abdul Kadir, an AI researcher at the <strong>German Research Center for Artificial Intelligence (DFKI)</strong> in Saarbrücken and a PhD candidate at the <strong>University of Oldenburg</strong> (since 2022), advised by Prof. Daniel Sonntag. I currently work on mitigating <strong>hallucination</strong> and <strong>sycophancy</strong> in LLMs and LVLMs through mechanistic interpretability.</p>
  <div class="chips">
    <span class="chip">Mechanistic interpretability</span>
    <span class="chip">Vision–language models</span>
    <span class="chip">Robustness &amp; backdoors</span>
    <span class="chip">Hallucination &amp; sycophancy</span>
    <span class="chip">Reliable foundation models</span>
  </div>
  <div class="hero__cta">
    <a class="btn-pill btn-pill--solid" href="/publications/">Publications</a>
    <a class="btn-pill" href="/research/">Research</a>
    <a class="btn-pill" href="/cv/">CV</a>
  </div>
</div>

## Current work

<div class="card-grid card-grid--2">
  <a class="card card--link" href="https://mak-ta-reque.github.io/antisyco-page/">
    <span class="card__num">Sycophancy · Under review</span>
    <h3>Listen Only When the User Is Right</h3>
    <p>Conflict-Gated Pressure Masking (CGPM): a training-free defence that masks user pressure only when it flips a confident answer, cutting mean sycophancy from 56.7% to 29.2%.</p>
  </a>
  <a class="card card--link" href="https://mak-ta-reque.github.io/halhead-page/">
    <span class="card__num">Hallucination · Under review</span>
    <h3>Hallucination-HeadFinder</h3>
    <p>Finds the tiny visual circuit behind VLM object hallucinations; masking under 3% of heads substantially reduces hallucination across 17 models at ~1.0× inference cost.</p>
  </a>
  <a class="card card--link" href="https://mak-ta-reque.github.io/spacial-haluciantion-/">
    <span class="card__num">Hallucination · Benchmark</span>
    <h3>CropGround</h3>
    <p>How much of an object must a VLM see before it stops hallucinating? Models report objects from 2.5–19% visibility but need 26–88% for reliable recall.</p>
  </a>
  <a class="card card--link" href="https://mak-ta-reque.github.io/headfinder-page/">
    <span class="card__num">Interpretability · arXiv 2026</span>
    <h3>headfinder</h3>
    <p>Explains vision–language models by finding the attention heads that look at the image and testing them causally against random controls, across LVLMs, medical LVLMs, diffusion transformers, SAM 3 and robotics VLAs.</p>
  </a>
  <a class="card card--link" href="https://mak-ta-reque.github.io/vis-routing-page/">
    <span class="card__num">Interpretability</span>
    <h3>Heads That Steer or Block</h3>
    <p>Tests 12 head-selection methods against hundreds of random head groups: reading position and push strength largely decide whether chosen heads steer or block a region.</p>
  </a>
</div>

## News

<ul class="timeline">
  <li><span class="timeline__date">2026</span><div>Recognized as <strong>Top Reviewer</strong> at NeurIPS 2026</div></li>
  <li><span class="timeline__date">2026</span><div>New preprint: <a href="/publication/2026-llm-network-retrieval-heads"><em>Where Do LLMs Retrieve Network Information?</em></a></div></li>
  <li><span class="timeline__date">2026</span><div><em>Multimodal Concepts for Interpreting Large Vision–Language Models</em> accepted at <strong>NeurIPS 2026</strong> <span class="pub-badge pub-badge--award"><i class="fas fa-trophy" aria-hidden="true"></i> Spotlight</span></div></li>
  <li><span class="timeline__date">2026</span><div><em>Backdoor Attacks Rerouted: Batch Normalization as a Sink for Adversarial Signals</em> accepted at <strong>NeurIPS 2026</strong></div></li>
  <li><span class="timeline__date">2026</span><div><em>Beyond Heatmaps</em> accepted at the IJCAI-ECAI 2026 XAI Workshop</div></li>
  <li><span class="timeline__date">2025</span><div><em>AuditCopilot</em> presented at the NeurIPS 2025 Workshop on Generative AI in Finance</div></li>
  <li><span class="timeline__date">2025</span><div>Concept-bottleneck multi-agent RAG for radiology reports at ECIR 2025 and ACM EICS 2025</div></li>
  <li><span class="timeline__date">2024</span><div>Won a <strong>Google Research Grant</strong> and a <strong>BMBF Software Campus grant</strong>, both as project lead</div></li>
</ul>

## Awards

<ul class="timeline">
  <li><span class="timeline__date">2026</span><div><strong>Top Reviewer</strong>, NeurIPS 2026 · <a href="/files/top-reviewer-award.pdf">Certificate</a></div></li>
  <li><span class="timeline__date">2026</span><div><strong>Spotlight</strong>, NeurIPS 2026 · <em><a href="/publication/2026-tgcl">Multimodal Concepts for Interpreting Large Vision–Language Models</a></em></div></li>
  <li><span class="timeline__date">2023</span><div><strong>Best Demo Award</strong>, ACM IUI 2023 · <em><a href="/publication/2023-emile-ui">A User Interface for Explaining Machine Learning Model Explanations</a></em></div></li>
  <li><span class="timeline__date">2021</span><div><strong>Best Paper Award</strong>, CD-MAKE 2021 · <em><a href="/publication/2021-gradcam-explainable-features">On the Overlap Between Grad-CAM Saliency Maps and Explainable Visual Features in Skin Cancer Images</a></em></div></li>
</ul>

## Selected publications

<ul class="pub-list">
  <li class="pub-item">
    <a class="pub-title" href="/publication/2026-tgcl">Multimodal Concepts for Interpreting Large Vision–Language Models</a>
    <div class="pub-authors"><strong>Abdul Kadir</strong>, Omair Shahzad Bhatti, Daniel Sonntag</div>
    <div class="pub-venue"><em>NeurIPS 2026</em> <span class="pub-badge pub-badge--award"><i class="fas fa-trophy" aria-hidden="true"></i> Spotlight</span></div>
    <div class="pub-links"><a href="https://openreview.net/forum?id=JD1sWCq2rf">Paper</a> <a href="https://mak-ta-reque.github.io/TGCL-LVLM/">Project</a> <a href="https://github.com/Mak-Ta-Reque/TGCL-LVLM">Code</a></div>
  </li>
  <li class="pub-item">
    <a class="pub-title" href="/publication/2026-flashbn-rebn">Backdoor Attacks Rerouted: Batch Normalization as a Sink for Adversarial Signals</a>
    <div class="pub-authors"><strong>Abdul Kadir</strong>, Tuan Tran, Daniel Sonntag</div>
    <div class="pub-venue"><em>NeurIPS 2026</em> <span class="pub-badge">Poster</span></div>
    <div class="pub-links"><a href="https://openreview.net/forum?id=1YqAFIeJti">Paper</a> <a href="https://mak-ta-reque.github.io/flashbn_rebn/">Project</a> <a href="https://github.com/Mak-Ta-Reque/flashbn_rebn">Code</a></div>
  </li>
  <li class="pub-item">
    <a class="pub-title" href="/publication/2026-visual-head-discovery">What Do Visual-Head Discovery Scores Actually Find?</a>
    <div class="pub-authors"><strong>Abdul Kadir</strong>, Daniel Sonntag</div>
    <div class="pub-venue"><em>arXiv 2026</em></div>
    <div class="pub-links"><a href="https://arxiv.org/abs/2610.13111">Paper</a> <a href="https://mak-ta-reque.github.io/headfinder-page/">Project</a> <a href="https://github.com/Mak-Ta-Reque/headfinder">Code</a></div>
  </li>
  <li class="pub-item">
    <a class="pub-title" href="/publication/2025-auditcopilot">AuditCopilot: Leveraging LLMs for Fraud Detection in Double-Entry Bookkeeping</a>
    <div class="pub-authors"><strong>Abdul Kadir</strong>, Sai Suresh Macharla Vasu, Sidharth S. Nair, Daniel Sonntag</div>
    <div class="pub-venue"><em>NeurIPS 2025 Workshop on Generative AI in Finance</em></div>
    <div class="pub-links"><a href="https://arxiv.org/abs/2512.02726">Paper</a></div>
  </li>
</ul>

<p><a class="btn-pill" href="/publications/">All publications →</a></p>
