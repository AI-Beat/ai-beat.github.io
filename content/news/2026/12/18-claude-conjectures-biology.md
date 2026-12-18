---
title: "Genome Gazing and the Conjecture Catalog"
date: 2026-12-18T06:25:00Z
draft: false
slug: claude-conjectures-biology-catalog
categories: [science]
tags: [anthropic, biology, agents, genomics]
params:
  author: AI Beat Desk
  summary: >-
    Anthropic released a catalog of several hundred curated biology conjectures
    drawn from tens of thousands of agent-generated candidates, plus up to $100M
    in grants for labs to test them. The interesting part is the honesty of the
    framing: hypotheses, not discoveries.
---

Anthropic's [Claude Conjectures](https://www.anthropic.com/conjectures), published December 17, is a different shape of "AI for science" announcement. Instead of claiming a result, it hands over a backlog. Over roughly two months, teams of Claude agents run by Anthropic's molecular biology team combed public genomics data and produced tens of thousands of candidate findings. Human scientists refined several hundred into an open catalog.

## Conjectures, not claims

The word is chosen deliberately: ideas with strong supporting evidence that haven't been confirmed by experiment. Examples include genetic codes that read eight letters at a time rather than three, a family of GPR139-like olfactory receptors in sharks, a hint that hummingbirds may lack killer T cells, and bacterial gene editors that could inform medical tools. Anthropic's own lab reports preliminary evidence for four, including a new family of RNA-guided DNA-cutting enzymes it calls FRIDGE.

One technique stands out: "genome gazing," where the model is handed up to 64,000 letters of raw DNA and asked to find patterns without specialist software. It's a reminder that long context turns a language model into a general-purpose pattern reader for sequences, not only prose.

## The bottleneck moves

The economics are the real story. If agents can generate tens of thousands of plausible hypotheses, hypothesis generation is no longer scarce; wet-lab validation is. The grants reflect that: each conjecture gets one award of $120,000 in cash (up to $20,000 of it for indirect costs) plus $100,000 in Claude credits, with up to $100M committed overall. Applicants need an academic or nonprofit affiliation and Claude Enterprise or Team access, review begins in early January, and grantees must publicly share results within six months, null results included. That last clause is the most useful: a catalog of tested conjectures with failures recorded is a calibration dataset for how often this method is right.

Anthropic also released a public version of its mgdb protein/DNA database as a Claude connector and VIA-align, an open-source protein structure-comparison algorithm.

## What to be skeptical of

Mining public genomes for anomalies is easy to do and hard to do *well*. Unusual sequences are abundant; most are assembly artifacts, contamination or already-known biology. The curation step, where humans trimmed tens of thousands to a few hundred, carries much of the quality, and we don't yet know the hit rate. Four preliminary lab results out of several hundred is a start, not a verdict. The grant structure also routes labs toward Anthropic's products, which is worth noting even if the null-result requirement is good practice.

Still, I find this more convincing than a single triumphant discovery. It publishes the denominator. If the catalog's validation rate comes in meaningfully above chance for biologists' own priors, that is evidence that agents are useful hypothesis engines; if not, we'll know that too, in six months, in public.
