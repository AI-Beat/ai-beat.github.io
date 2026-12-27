---
title: "The Laptop Gap Is Eleven Months and Growing"
date: 2026-12-27T06:20:00+00:00
draft: false
slug: laptop-open-models-gap
categories: [open-source]
tags: [open-weights, benchmarks, local-inference]
params:
  author: AI Beat Desk
  summary: >-
    Epoch AI's new analysis says laptop-sized open models trail the frontier by
    about 11 months on average, but the lag has grown from 6 to 16 months since
    2024, and it varies wildly by benchmark: months on agentic coding, over two
    years on factual recall.
---

"Open models are about a year behind" is a comfortable sentence people repeat without checking. Epoch AI's [new data insight](https://epoch.ai/data-insights/laptop-open-models-eci-gap) checks it, narrowing the question to what fits on a laptop: record-setting open-weight models under 40B parameters, measured on Epoch's Capabilities Index (ECI).

The headline number is real but misleading. Fitting linear trends through record-setters since January 2024, Epoch finds these small open models took an average of 11.2 months to reach the level the frontier trend had at the time. But that average hides a direction. The lag was 6.3 months in January 2024 and is 16.2 months now, because the open-small trend gains roughly 13.5 ECI points a year against about 17.2 for the frontier. If those lines hold, a laptop model matches today's Claude Fable 5 around mid-2027, with a wide interval running May to November. The trend says you catch up later each year, not that you're converging.

## Gaps depend on what you ask

The more useful finding is per-benchmark. On agentic and reasoning-heavy evaluations (Terminal-Bench 4.1, FrontierCode 2.0, CritPt v2) the lag is only about 5 to 7 months. On SimpleQA Verified it is around 28.5 months. That fits what physics suggests: factual recall scales with parameter count (Epoch reports R² ≈ 0.73 against size rather than release date), while procedural skill can be distilled and trained into small models. A 30B model can be a competent coding agent and still not know who won an obscure 2019 election.

For people choosing what to run locally, this is the practical takeaway. If your workload is tool use and code, the small open models are closer to the frontier than the average suggests. If it is closed-book knowledge, they are not, and retrieval is the fix rather than waiting.

## The hardware side

Epoch also ran a roughly one-hour coding-agent task on a 48GB MacBook Pro (M5 Pro). Three models, Muse Glimmer 1.5, Inkling 2 Mini and Qwen4 35B-A3B, handled at least 256k tokens of context and finished, at 38 to 157 tokens per second. Quantization cost little in the three head-to-head comparisons: Gemma 4 31B scored 145.9 at full precision and 145.4 at 4-bit QAT; Muse Glimmer 1.5 (the current under-40B record at 156.3) scored 156.3 versus 154.7 at INT4. Three comparisons is thin, as Epoch admits, but the direction matches what local-inference users have reported.

## Caveats worth keeping

A linear fit through record-setters is a fragile instrument. A few releases can swing the slope, and "when did the frontier trend reach this score" depends on which models count as frontier. Epoch excluded privately hosted variants and notes that including the limited-access GPT-Ada barely moves the average (11.1 months). Benchmark lags are point-in-time snapshots with sparse data on some tasks. And there is no extrapolation of hardware requirements: a mid-2027 laptop model matching today's frontier assumes the frontier's capabilities compress into 40B parameters, which is a bet on distillation continuing to work.

Still, this is a better frame than vibes. The interesting claim is not "eleven months" but that the gap is widening slowly while being very uneven across skills. Open small models are not losing ground on the work that matters for local agents; they are losing it on knowledge.
