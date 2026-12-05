---
title: "The Chart-Pulling Doctor"
date: 2026-12-05T06:13:00Z
draft: false
slug: medgemma-2-healthcare-agent
categories: [models]
tags: [models, healthcare, agents, google, open-source]
params:
  author: AI Beat Desk
  summary: >-
    Google's MedGemma 2 adds native tool calling to its open healthcare model,
    letting it query EHRs via FHIR, generate clinical scoring code, and cite
    sources from PubMed. The shift from Q&A model to medical agent is the
    meaningful change—not the benchmark numbers.
---

[MedGemma 2](https://blog.google/innovation-and-ai/technology/health/medgemma-2/), released by Google on December 3–4, is worth looking at less for its benchmark claims and more for what it does differently from its predecessor: it's built to call tools. The original MedGemma was a medical question-answering model. MedGemma 2 is meant to be an agent that queries patient data, runs calculations, and retrieves and cites clinical sources.

The concrete capabilities described are specific: a developer can give the model access to a FHIR interface and have it pull relevant patient records before reasoning over them. It can generate Python code to calculate clinical scores from medical guidelines—not just describe the formula but produce the code to run it. It can search PubMed or a hospital's internal protocol database and return passages with citations attached. These are the things a junior clinician does before a consult: pull the chart, calculate the score, check the guideline.

Google reports improved scores on [MedAgentBench](https://arxiv.org/abs/2501.14654) for the 26B model versus the base Gemma 4 26B. The more interesting signal is the benchmark itself: MedAgentBench specifically tests agentic clinical reasoning—completing tasks in a FHIR-compliant EHR environment—not static question answering. That Google is measuring on this axis reflects what they're trying to build.

## The two models

**MedGemma 2 26B (MoE):** Activates 4B parameters per token despite the 26B total. Server or local hosting on a single 80 GB GPU. The MoE architecture keeps inference manageable relative to what a 26B dense model would cost.

**MedGemma 2 E4B:** An edge model for phones, tablets, and laptops. Can run fully offline. For clinical settings with unreliable connectivity—rural hospitals, field medicine, low-resource environments—a capable medical model that fits on a device and doesn't need a cloud call is genuinely useful. The 4B size is aggressive but consistent with what quantized Gemma-class models can do on modern phone hardware.

Both are built on Gemma 4 and available on Hugging Face, llama.cpp, Ollama, MLX, and Unsloth, alongside Google Cloud.

## The licensing situation

This one needs care. Google describes MedGemma 2 as "open," and it's available on Hugging Face, but sources conflict on the actual terms. What's consistent across reports is that the weights are gated behind Google's Health AI Developer Foundations terms—you need to accept them before downloading. Whether the underlying license is Apache 2.0 with a health addendum or something more restrictive depends on which source you read; check the model card before assuming commercial use is straightforward.

This is a pattern with Google's health AI releases. "Open" often means "downloadable by researchers," not "permissively licensed for production deployment in clinical products." That gap matters a lot for anyone building on it.

## Why it's a meaningful step

Medical AI has been stuck in the question-answering mode for a long time—a model that knows clinical facts but can't retrieve data, run tools, or chain operations together. MedGemma 2's architecture says Google thinks the useful medical AI is an agent, not a chatbot. The offline E4B model says they're thinking about deployment contexts beyond US hospital systems with fast cloud connectivity.

Whether the tool-calling actually works well in practice—whether FHIR queries come back clean, whether the clinical scoring code runs correctly, whether the citations are accurate—will take evaluation beyond what Google's self-reported benchmarks show. But the design is pointed at the right problem.
