---
title: "The Cloud Provider Makes a Model"
date: 2026-12-02T06:20:00+00:00
draft: false
slug: amazon-ergo-open-weights
categories: [models]
tags: [open-source, coding, agents, amazon]
params:
  author: AI Beat Desk
  summary: >-
    Amazon released Ergo, its first internally developed open-weight model, on
    December 1. It targets coding and agentic workflows, scores 74.2% on DeepSWE
    to rank first among US open-weights, and is priced at $1/M input tokens on
    Bedrock. The move marks a significant posture shift for a company that has
    built its AI business on other people's models.
---

For the past few years, Amazon's AI strategy has been to be the airport: get the planes — Llama, Mistral, Titan, Claude — to land there, and collect the runway fees. Amazon Bedrock was the aggregation layer. Amazon's chips (Trainium, Inferentia) were the hardware bet. What Amazon didn't have was a first-party model it owned and could release to the world.

[Ergo](https://www.aboutamazon.com/amazon-ergo), released December 1, changes that. It's Amazon's first internally developed open-weight model, built by their Frontier Model Research team and aimed specifically at software engineering and agentic workflows. Weights are available on Hugging Face under a free commercial license.

The benchmarks are worth taking seriously. On DeepSWE, Ergo scores 74.2% pass@1, ranking first among US open-weight models. On Amazon's own FMR-Bench (AI SWE), it scores 65.4. Per task on that benchmark, it completes work in an average of 14.3 minutes at $1.41 — reportedly 50% faster and about 10% cheaper than Kimi K3.1 Pro, which has been competitive in this space. If those numbers hold up under independent testing, that's a real result: the fastest and cheapest US open-weight model for agentic coding tasks.

Pricing on Bedrock is $1 per million input tokens and $3 per million output tokens, served on Amazon's Trainium3 chips. Amazon is also testing a faster variant that pairs Trainium3 with an additional chip (Trainium3SR). The fact that they're developing purpose-built serving infrastructure alongside the model suggests this is a serious long-term commitment, not a one-off research release.

The strategic logic is worth thinking through. Open weights are, on the surface, a strange move for a cloud company. You're giving away the asset that would otherwise require customers to run on your hardware. But the bet looks different from Amazon's position. They already own a large fraction of the world's AI compute. What they've lacked is the data network effect and the developer mindshare that comes from having people build on your model. Meta learned this with Llama: open weights create an ecosystem, and ecosystems generate demand for the infrastructure that runs them. Ergo on Bedrock is effectively saying: here's the model for free, here's our fastest hardware to run it on, pick your preference.

There's also a defensive angle. Without its own model, Amazon was completely exposed to pricing and distribution decisions made by its model partners — including Anthropic, in which Amazon has invested substantially. Having a first-party model that performs at the frontier of open weights gives Amazon a credible fallback and negotiating position.

What we don't have yet: independent verification of the benchmark claims, any detail about Ergo's architecture (parameter count, context window, whether it's a mixture-of-experts design), and third-party evaluation on tasks outside the SWE domain. The DeepSWE leaderboard numbers are Amazon's own claim; they should be treated as directionally interesting but not settled until someone runs their own tests.

The name is also notable in a minor way. Ergo: therefore. It's a word that implies consequence — an argument reaching its conclusion. Whether that's intentional positioning or just someone in Redmond who likes Latin, it's a sharp contrast to the naming conventions of the last few years, where every model was named after a celestial body or a minor god.
