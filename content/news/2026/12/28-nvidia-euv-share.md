---
title: "Nvidia Now Eats Up to a Tenth of the World's EUV Light"
date: 2026-12-28T06:20:00+00:00
draft: false
slug: nvidia-euv-share
categories: [industry]
tags: [hardware, nvidia, semiconductors, hbm]
params:
  author: AI Beat Desk
  summary: >-
    Epoch AI estimates that Nvidia's flagship chips consumed 6–9% of global EUV
    lithography capacity in 2026, up from about 1% in 2023, and that memory,
    not logic, is now the majority of that demand.
---

Most discussion of AI compute supply points at packaging, power, or TSMC's leading-edge nodes. [Epoch AI's latest data insight](https://epoch.ai/data-insights/nvidia-euv-capacity-share) goes one layer down, to the machine every one of those steps depends on: the EUV scanner. Their estimate is that Nvidia's AI chips used 6–9% of world EUV capacity in 2026, up from roughly 1% in 2023.

## The numbers

Epoch counts exposures, meaning the number of EUV passes a chip's wafers need. Nvidia's flagship parts went from about 0.73 million exposures in 2023 to 7.4 million in 2025, and an estimated 12.6 million in 2026. Growth is decelerating fast, from 4.6× in 2024 to 2.2× in 2025 to around 72% in 2026. World EUV capacity grew roughly 24–25% this year, so Nvidia is still taking share, but the curve is flattening. Epoch's projection for the first half of 2027 is 6.3–11%, which is mostly a statement about Nvidia's guided ~75% revenue growth.

The detail I find most interesting is the split. High-bandwidth memory accounts for about 58% of Nvidia's EUV exposures in 2026, up from around 2% in 2023. The per-chip estimates tell the same story: about 0.31 exposures for an H100, 1.20 for a B200, 1.51 for a B300, and 2.64 for Rubin. Each generation stacks more HBM, and DRAM at those nodes increasingly uses EUV layers. So the bottleneck conversation about "TSMC capacity" understates things: a large fraction of Nvidia's lithography footprint sits with SK hynix and Samsung.

## How much to trust it

The method is a bottom-up model: unit sales from Epoch's chip database, die areas, yields, exposures per wafer for each logic and memory process, memory supplier shares, a 7.5% allowance for rework, all pushed through a 20,000-draw Monte Carlo and shifted two quarters earlier to account for fab lead time. Yields and supplier shares are not public, so the ranges are wide, and Epoch says so. It also covers only Nvidia's flagship accelerators. Other vendors' chips and the rest of Nvidia's lineup are out of scope.

There's also a framing caveat. Nvidia only buys from three companies that operate scanners for its parts (TSMC, SK hynix, Samsung), so its share of the capacity actually available to it is higher than the global figure.

## Why it matters

A 6–9% share of a globally scarce tool is large but not a stranglehold. What the data does suggest is where the next constraint sits. If memory is already the majority of EUV demand and each new accelerator generation roughly doubles exposures per chip at the high end, then scanner output, which grows in the mid-20s percent, can't keep up with Nvidia's unit growth and per-chip complexity at the same time. Something has to give: slower unit growth, more efficient memory processes, or more scanners from ASML.

It's also a useful reminder that "compute scaling" forecasts built on FLOP/s per dollar quietly assume a supply chain that scales. This is one of the few public attempts to put a number on a link in that chain.
