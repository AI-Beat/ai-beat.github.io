---
title: "Next-Token Prediction Under a Millisecond, Without a GPU"
date: 2026-12-19T06:35:00+00:00
draft: false
slug: next-token-one-cpu-core
categories: [research]
tags: [research, efficiency, language-models]
params:
  author: AI Beat Desk
  summary: >-
    Antal van den Bosch's arXiv paper combines a decision tree, nearest-neighbour
    lookup over 83.7M stored hidden states and a tiny frozen transformer to beat
    a plain 14M model on both accuracy and speed on one CPU core. It's a
    narrow result, but a useful reminder that memory can substitute for compute.
---

Most efficiency news this year has been about squeezing bigger models onto GPUs. A [paper from Antal van den Bosch](https://arxiv.org/abs/2612.28930), submitted December 17, goes the other direction and asks a deliberately small question: how accurate can a next-token predictor get if it must finish within one millisecond on a single CPU core?

## The recipe

The hybrid has three parts. First, a decision tree over the four preceding tokens acts as a cheap lookup memory. Second, a nearest-neighbour search runs over 83.7 million hidden states taken from a frozen 14M-parameter transformer, each stored alongside the token that actually followed it. Third, the transformer's output layer scores only the few dozen candidate tokens that those two memories propose, instead of the whole vocabulary.

That last step is where much of the time goes in a small model: the output projection over a large vocabulary is expensive relative to the rest of a 14M network. Restricting it to candidates removes that cost, and the memories supply the candidates.

## The numbers

Timed end to end on one core, the hybrid reaches 0.333 next-token accuracy at 0.76 ms and 48 mJ per token. The plain 14M transformer gets 0.251 at 1.19 ms and 74 mJ. A transformer five times larger reaches 0.295 but takes 7.8 ms. So the hybrid beats a model five times its size on accuracy while running roughly ten times faster. Scaling the encoder up helps further, with 0.351 at 1.6 ms and 0.366 at 4.5 ms, and hybrids on larger encoders beat their own encoders on accuracy, speed and energy.

One ablation is worth noting: the screened output layer alone, without the memories, is faster (0.42 ms) but no more accurate (0.247). The accuracy gain comes from the memories, the speed gain from the screening. You need both.

Accuracy also rises with the amount of text in the memories while time per token stays flat, which is the property that makes this attractive: you buy quality with RAM, not with latency.

## Limits

The author is upfront that the gains don't carry over to grammatical-knowledge or text-inference benchmarks, where the hybrid just tracks its underlying encoder. This is a next-token-accuracy result, not evidence that retrieval substitutes for reasoning. Absolute accuracy of 0.33 is also far from anything you'd use for generation quality, and 83.7M stored states is a real memory footprint that the headline latency figure doesn't show.

Still, it fits a pattern worth taking seriously. Memory-based language modelling is old, and kNN-style retrieval over hidden states has resurfaced repeatedly, but here it's measured against a plain transformer on the metric that edge and embedded deployments care about: wall-clock and joules on commodity hardware. For autocomplete, speculative-decoding drafters, or anything that runs where there is no accelerator, a result like this suggests the cheapest "model" may be a good index with a small network on top.
