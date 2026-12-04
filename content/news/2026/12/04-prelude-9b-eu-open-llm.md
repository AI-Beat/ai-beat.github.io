---
title: "Prelude 9B: What Open Looks Like When You Mean It"
date: 2026-12-04T06:30:00Z
draft: false
slug: prelude-9b-eu-open-llm
categories: [open-source]
tags: [open-source, models, europe, training-data]
params:
  author: AI Beat Desk
  summary: >-
    The OpenEuroLLM consortium released Prelude 9B, its first base model,
    trained on 10 trillion tokens across 35 languages on the EU's Leonardo
    supercomputer. It ships with training data, code, logs, and 1,000+
    intermediate checkpoints—a level of transparency that's unusual even
    among genuinely open models.
---

[Prelude 9B](https://openeurollm.eu/blog/prelude-announcement) is the first model out of the [OpenEuroLLM consortium](https://openeurollm.eu), a EU co-funded project under the Digital Europe Programme. It's a 9B-parameter dense base model trained on 10 trillion tokens across 35 languages, using 1,024 GPUs on Italy's [Leonardo supercomputer](https://www.cineca.it/en/supercomputing/systems/leonardo/) at CINECA in Bologna.

The model itself is competitive at its size. On multilingual and decontaminated English benchmarks it holds its own against other fully open 9B models, though it's not claiming to outperform instruction-tuned models three times its size. That's not what this release is about.

What's notable is what ships with it.

The base model weights are Apache 2.0. The training code is open. So are the evaluation logs, training configurations, and intermediate checkpoints saved every 2,400 iterations throughout training—covering the full trajectory from initial pretraining through the annealing phase. The [Hugging Face repository](https://huggingface.co/openeurollm/prelude-base) includes pre-anneal and post-anneal branches separately, with individual checkpoints accessible by revision.

That's a qualitatively different kind of openness than what most labs deliver when they say "open." Most open-weight releases give you the final checkpoint under a permissive license and call it done. Some publish a technical report. Almost none release training data at this scale, and fewer still release intermediate checkpoints with training logs. Ai2's OLMo lineage and the recent [Olmicro release](https://huggingface.co/blog/allenai/olmicro) are the main counterexamples.

What you can do with granular intermediate checkpoints that you can't do with just a final model: trace exactly when capabilities emerge, study how loss dynamics relate to downstream task performance, reproduce the training from any saved point, and audit the data influence on specific behaviors. It turns a released model into a research artifact with actual scientific value.

## The European angle

The consortium is explicit that this is partly about sovereignty. Multilingual coverage matters for the EU because the dominant English-heavy models perform worse on Czech, Finnish, and Romanian than they do on English—and "worse" in a clinical or legal application isn't just a usability problem. The 35-language training mix (~80% English, math, and code, ~20% other languages) is a deliberate choice to build something competitive on European languages without sacrificing English-language capability.

The architecture follows Qwen 3 closely (36 layers, untied embeddings, 256K context via rope scaling from a 4K training window). That's an interesting choice: the consortium is building on existing research rather than designing a custom architecture. The implied reasoning is that the scarce resource isn't architecture design, it's publicly funded compute time and transparent data. Using a proven architecture keeps the research surface focused on what's actually novel here.

The 256K context window via RoPE extension is worth noting. Training at 4K and extending via frequency scaling is a standard technique, but 64× extension is aggressive. The evaluation section of the technical report should tell whether that holds in practice.

## What's missing

Prelude 9B is a base model. No instruction tuning, no RLHF, no safety filtering. The announcement says a post-trained version is coming in the next few weeks. So the story of whether this becomes actually useful for end users is unfinished.

The knowledge cutoff is end-2025, which is a year behind where newer models sit. That's the nature of a training run on public compute that has to be scheduled and budgeted months in advance.

None of that makes this less significant. A fully transparent 9B model trained on EU-funded supercomputer time with 35 languages and 10 trillion tokens of attributed data is exactly what researchers studying AI training dynamics need—and it's what policy work on AI transparency claims to want. Prelude 9B delivers it.
