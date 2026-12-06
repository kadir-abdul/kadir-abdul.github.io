---
layout: single
title: "Research"
permalink: /research/
author_profile: true
---

<p class="hero__lead">My goal is to make foundation models <strong>inspectable, correctable, and robust</strong>: to move from "the model was wrong" to "here is the mechanism that made it wrong, and here is a minimal fix."</p>

<div class="card-grid">
  <div class="card">
    <span class="card__num">01</span>
    <h3>Interpretability of vision–language models</h3>
    <p>How do large VLMs represent visual concepts, and which components drive their behaviour?</p>
    <ul>
      <li><strong>Concept discovery without dense labels.</strong> Text-guided concept learning extracts sparse, faithful concept vectors from patch-level activations. <a href="/publication/2026-tgcl">NeurIPS 2026 Spotlight</a></li>
      <li><strong>Auditing interpretability tools.</strong> What "visual head" discovery scores really measure, and where random controls mislead. <a href="/publication/2026-visual-head-discovery">arXiv 2026</a> · <a href="https://mak-ta-reque.github.io/headfinder-page/">headfinder</a></li>
      <li><strong>Steering vs. blocking heads.</strong> Which selected heads actually steer or block an image region, tested against hundreds of random head groups. <a href="https://mak-ta-reque.github.io/vis-routing-page/">Heads That Steer or Block</a></li>
      <li><strong>Localising knowledge in LLMs.</strong> A handful of causally validated attention heads explain how LLMs retrieve network facts; single neurons do not. <a href="/publication/2026-llm-network-retrieval-heads">arXiv 2026</a></li>
      <li><strong>Beyond saliency maps.</strong> Unsupervised concept graphs that explain predictions as structured reasoning. <a href="/publication/2026-beyond-heatmaps">IJCAI-ECAI XAI 2026</a></li>
    </ul>
  </div>
  <div class="card">
    <span class="card__num">02</span>
    <h3>Robustness and backdoor security</h3>
    <p>Where do adversarial behaviours live inside a network, and can we remove them cheaply?</p>
    <ul>
      <li><strong>Localising backdoors.</strong> Backdoor training is absorbed mainly by Batch Normalization; FlashBN (training-free) and ReBN (few-shot) exploit this to neutralise attacks. <a href="/publication/2026-flashbn-rebn">NeurIPS 2026</a></li>
      <li><strong>Attacks on explanations.</strong> Explanation-aware backdoors that manipulate attribution maps, and defenses against them. <a href="/publication/2024-explanation-aware-backdoors">arXiv 2024</a></li>
    </ul>
  </div>
  <div class="card">
    <span class="card__num">03 · Ongoing</span>
    <h3>Mitigating hallucination and sycophancy</h3>
    <p>Using mechanistic interpretability to locate the internal circuits behind failure modes in LLMs and LVLMs, and to correct them with targeted interventions rather than retraining.</p>
    <ul>
      <li><strong>Hallucination.</strong> Training-free mitigators remove some hallucinations but introduce new ones. <em>Fix One, Add One: Gated Rollback</em> (in preparation) uses an attention-based detector to rewind generation and apply mitigation only when needed.</li>
      <li><strong>Hallucination heads.</strong> A tiny set of visual attention heads drives "Yes" answers about absent objects; masking them reduces hallucination across 17 VLMs. <a href="https://mak-ta-reque.github.io/halhead-page/">Hallucination-HeadFinder</a></li>
      <li><strong>Visual evidence.</strong> How much of an object a VLM must see before it stops hallucinating it. <a href="https://mak-ta-reque.github.io/spacial-haluciantion-/">CropGround</a></li>
      <li><strong>Sycophancy.</strong> Identifying the mechanisms that make models defer to a user's stated beliefs over the truth, and steering them back toward faithful answers. Conflict-gated pressure masking defends against it without training. <a href="https://mak-ta-reque.github.io/antisyco-page/">CGPM</a></li>
    </ul>
  </div>
  <div class="card">
    <span class="card__num">04</span>
    <h3>Reliable models for high-stakes domains</h3>
    <p>Deploying foundation models where errors are expensive, with explanations experts can check.</p>
    <ul>
      <li><strong>Finance and auditing.</strong> LLM-based fraud detection in double-entry bookkeeping with auditable rationales. <a href="/publication/2025-auditcopilot">NeurIPS 2025 Workshop</a></li>
      <li><strong>Medical imaging.</strong> Concept-bottleneck multi-agent RAG for interpretable radiology reports; active learning for OCT segmentation. ECIR 2025 · EICS 2025 · <a href="/publication/2023-edgeal-oct-segmentation">MICCAI 2023</a></li>
    </ul>
  </div>
</div>

## Open source

<div class="card-grid card-grid--2">
  <a class="card card--link" href="https://github.com/Mak-Ta-Reque/TGCL-LVLM"><h3>TGCL-LVLM</h3><p>Concept learning for vision–language models.</p></a>
  <a class="card card--link" href="https://mak-ta-reque.github.io/headfinder-page/"><h3>headfinder</h3><p>Model-agnostic discovery and causal validation of visual attention heads. <code>pip install headfinder</code></p></a>
  <a class="card card--link" href="https://github.com/Mak-Ta-Reque/flashbn_rebn"><h3>FlashBN / ReBN</h3><p>Backdoor defenses via Batch Normalization, with released models.</p></a>
</div>

## Collaboration

I supervise MSc theses and welcome collaborations on these topics. See the <a href="/thesis/">open Master thesis topics</a> or <a href="mailto:abdul.kadir@dfki.de">email me</a>.
