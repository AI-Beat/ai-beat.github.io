---
title: "Cells as Sentences"
date: 2026-12-02T06:12:00+00:00
draft: false
slug: cellgemma-cell-foundation-model
categories: [research]
tags: [biology, open-source, genomics, foundation-models]
params:
  author: AI Beat Desk
  summary: >-
    Google DeepMind's CellGemma treats each human cell as an ordered sequence of
    active gene tokens — a vocabulary of 20,000 genes, cells as sentences — and
    predicts how cells respond to drugs, CRISPR knockouts, and cytokines. Released
    December 1 under Apache 2.0, it runs on a single GPU and helped identify a
    combination therapy path in a live thyroid cancer experiment.
---

There's a moment in machine learning history where someone realizes that the tool they've been using for language works just as well on something that isn't language. Proteins fold into it. Code compiles into it. Now cells are being spoken in it.

[CellGemma](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/), released by Google DeepMind on December 1, is a foundation model for predicting how human cells respond to candidate treatments. The architecture follows a simple but elegant idea: a cell can be represented as an ordered list of its most active genes, each gene a single token drawn from a vocabulary of roughly 20,000. Sort by expression level, hand that list to a transformer, and you get what DeepMind calls a "cell sentence." Train on enough cell sentences — in this case over 564 million cell states — and the model learns enough about cellular biology to generalize to interventions it has never seen.

The model is built on the [Gemma 4 E4B](https://huggingface.co/google/gemma-4-e4b) architecture, which makes it about one-sixth the size of DeepMind's earlier 27B biology work. It runs on a single modern workstation GPU, which matters a lot for the actual users: academic labs and biotech groups that rarely have access to multi-GPU clusters for routine screening work. The license is Apache 2.0, weights are on Hugging Face.

What can it predict? The model handles four categories of perturbation: small-molecule drugs, cytokines, CRISPR genetic knockouts, and combinations of genetic changes. For chemical compounds, it ingests the molecular structure alongside the gene tokens. For protein targets, it draws on protein interaction networks. The output is a compact ranked list of genes that shift up or down relative to the population average — a gene expression delta.

The benchmarks show it captures about 50% more biological signal than a simple statistical mean and outperforms that baseline across 32 evaluations. That's the right comparison: the statistical average is what you'd use if you had no model, and beating it consistently means the model is learning something about underlying mechanisms rather than just averaging population responses.

The more concrete result is from a live experiment. DeepMind and academic partners used CellGemma to screen for drugs that could raise expression of GPNMB, a surface protein, on thyroid cancer cells. The challenge: CAR T cells designed against GPNMB couldn't clear tumors where GPNMB expression was too low for targeting. The model identified compounds that upregulated it. In the lab, those treated cells became vulnerable to GPNMB CAR T cells that had previously had no effect. That's a closed loop from model prediction to bench validation — not common for first-generation biology models.

It's worth being precise about what CellGemma is not. It doesn't model protein structure, design drug molecules, or simulate pharmacokinetics. It's specifically about predicting cellular transcriptomic response — what genes change their expression level when you apply a perturbation. That's a narrow slice of drug discovery, but it's a bottleneck slice: understanding how a cell adapts to an intervention determines whether that intervention is worth pursuing in the first place.

The gene-sentence framing also has a natural limitation. Ordering genes by expression level introduces an implicit assumption about what matters — high-expression genes are earlier in the sequence, so they carry more positional weight in the attention calculation. Whether that's the right inductive bias for all perturbation types is an open question. The model performs well on the benchmark set, but benchmarks are built from experiments that were run; the harder test is performance on truly novel mechanisms.

Still: open-weight, single-GPU, trained on half a billion cell states, with a live experimental validation on the day of release. It's the kind of model that lands in a lab's toolkit on day one rather than waiting for a deployment team.
