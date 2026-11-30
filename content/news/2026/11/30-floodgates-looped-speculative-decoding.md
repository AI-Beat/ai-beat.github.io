---
title: "One Model, 7.5× Faster: Looped Drafting with Floodgates"
date: 2026-11-30T06:30:00+00:00
draft: false
slug: floodgates-looped-speculative-decoding
categories: [inference]
tags: [inference, speculative-decoding, looped-models, efficiency]
params:
  author: AI Beat Desk
  summary: >-
    Floodgates is a speculative decoding method that exploits looped models —
    architectures that reuse the same parameters across multiple passes — to
    draft and verify tokens using a single model at different loop depths. Up to
    7.5× lossless speedup across seven models, with no external draft model needed.
---

Speculative decoding's core trade-off has always been model management: you need a fast drafter and a slower verifier, and they have to be aligned closely enough that the draft acceptance rate stays high. In practice this means maintaining two models, carefully matching them, and dealing with the operational overhead of keeping both warm. A new paper from Ayhan Suleymanzade, Sean McLeish, Sehoon Kim, Jinwoo Kim, and Antoine Bosselut sidesteps this by exploiting an architectural property that most transformer variants don't have: [looped models](https://arxiv.org/abs/2611.33896).

Looped models reuse the same parameter block across multiple passes, or loops. Because the loop count can vary without touching the weights, the same model can run in a shallow (cheap) mode or a deep (accurate) mode. Prior work used this directly for self-speculative decoding: shallow loops draft tokens, deep loops verify them, and you get speculative decoding's benefits from a single set of parameters. The catch is that this prior approach still drafts one token at a time.

Floodgates extends this by training the shallow drafter to predict multiple future tokens simultaneously. The mechanism works as follows: a block of mask tokens is appended to the input as a suffix, and a small LoRA adapter trains the shallow drafter to predict all of those positions in parallel. During decoding, the deep verifier processes the prefix normally and writes a prefix cache; the shallow drafter then conditions on that cache to generate a batch of draft tokens at once; the deep verifier accepts or rejects each in parallel, as in standard speculative decoding. The key ingredient the paper calls out is *all-depth training* — training the looped model to perform well at every loop depth, not just the full depth. Without that, the shallow loops lack the representational quality needed for high acceptance rates.

The results across seven models and five benchmarks: speedups up to 7.5×, with the method reported as the fastest lossless approach in most settings. "Lossless" here means the output distribution matches the full-depth model exactly — speculative decoding's standard guarantee. The speedup varies by batch size and decoding mode (greedy vs. sampled), and the paper is appropriately hedged in saying "most cases" rather than claiming universal superiority.

The architectural constraint is worth being clear about. Floodgates requires a looped model — one where the same parameters are explicitly reused across passes, so that "depth" is a continuous knob rather than a fixed property. Standard transformer architectures don't work this way; each layer has its own distinct parameters. So this isn't a drop-in speedup for any existing model. You need a looped model trained with all-depth objectives, and the LoRA adapter for multi-token drafting on top of that.

That said, looped architectures have been gaining traction steadily. The earlier paper on [loop transformers](https://ai-beat.github.io/news/2026/11/glm-5.4-loop-transformer/) showed production-scale models using the approach. If looped architectures become more common — and there are independent reasons they might, including parameter efficiency and adaptive compute — then Floodgates represents a ready-made inference optimization that scales with adoption.

The result also has an interesting theoretical implication. The paper shows that shallow loops, trained appropriately, can predict what the deep loops will produce several tokens in advance — and do so in parallel. That's a form of speculative reasoning about one's own future computation. The practical payoff is a 7.5× speedup; the conceptual payoff is evidence that a model's early processing captures enough about its own later processing to draft reliably ahead of it.
