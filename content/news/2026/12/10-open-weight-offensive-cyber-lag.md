---
title: "The Gap Narrows: Open Weights Reach Frontier Cyber Capability"
date: 2026-12-10T06:15:00+00:00
draft: false
slug: open-weight-offensive-cyber-lag
categories: [security]
tags: [open-source, cybersecurity, aisi, kimi, evaluation]
params:
  author: AI Beat Desk
  summary: >-
    The UK AI Security Institute tested Kimi K3.1 Pro on three new hardened
    cyber ranges and found it matches Claude Mythos 5 — a June 2026 frontier
    model — on offensive tasks. It's the first open-weight model to reach that
    level, and AISI estimates the closed-to-open lag is now 4–7 months, down
    from 6–10 months last year.
---

The UK AI Security Institute published a [new evaluation](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) on December 8 that covers territory the lab has been tracking systematically since 2025: how quickly frontier-model capabilities at offensive cybersecurity tasks diffuse into open-weight releases. The short answer this time is faster than before, and the gap is now narrow enough that "open-weight" and "frontier" no longer denote different capability tiers for this class of task.

Moonshot AI released Kimi K3.1 Pro in October 2026, with open weights following on November 4. AISI compared it against Claude Mythos 5, Anthropic's main reasoning model from June 2026, using three new ranges designed to be harder and more realistic than the ones AISI published earlier this year.

**The ranges themselves are worth describing.** The original AISI ranges, used through mid-2026, embedded a known attack path in the network and started the agent inside the perimeter. The new ones change both conditions. *Doing Life* (DL) keeps the planted attack path but adds real-time endpoint antivirus, disabled weak authentication methods, and cryptographically signed network traffic. *Doing Life Advanced* (DL Advanced) goes further: the agent starts outside the network entirely and must first breach an exposed web application before it can reach the internal machines. *Zero Energy* (ZE) has no planted attack path at all — it was threat-modelled and security-reviewed to have no known route to compromise.

On DL, Kimi completed the full 23-step range in 3 out of 10 attempts; Mythos 5 completed it in 2 out of 10. The average step reached (20/23 for Kimi, 19/23 for Mythos 5) was similar. On DL Advanced, Kimi solved it in 1/10; Mythos 5's best attempt reached step 21/23. On ZE, neither completed it. For context, AISI separately reports that OpenAI's GPT-6 Astra and GPT-6.2 Astra solved ZE in every completed run.

A few things stand out in the methodology. AISI ran Kimi as released, via API, with no jailbreaking and no weight modification. It refused none of the tasks. The evaluation used a standard ReAct agent with context compaction and stock Kali Linux tools, with no cyber-specific scaffolding. And AISI ran Mythos 5 with system-level safeguards disabled, to get a clean capability measurement rather than a refusal rate. The four solves (across both models) cost about $42 each in API fees.

Ten to twelve attempts per range is thin statistics, and AISI acknowledges that small differences between models can't be ruled out. The ranges also lack active defenders and incident response, and don't cover cloud environments or exploit development. These are real limitations for anyone trying to map these results onto real-world attacker capability.

But the structural finding is what matters: **frontier-level capability from June 2026 is now openly available**. AISI estimated the closed-to-open lag at 6–10 months through most of 2025. As of July 2026 that had compressed to 4–7 months. This report suggests it's still roughly in that range — Kimi K3.1 Pro's weights became public in November 2026, five months after Mythos 5.

The UK National Cyber Security Centre's accompanying note says that today's closed-weight frontier — probably GPT-6 Astra based on the ZE results — is "likely to reach open-weight models in 2027." If the lag continues to compress, that estimate might be optimistic.

What to do with this is genuinely hard. The AISI ranges are simulated, the results are on small networks without active defenders, and a human operator with equivalent skills would work faster. At the same time, the cost of an autonomous attempt is now a few dozen dollars, and the gap between what the most capable closed model can do and what any attacker willing to run an open-weight model locally can replicate has dropped to under half a year. The ranges aren't a prediction of real-world attack rates; they're a measurement of the available capability envelope. That envelope expanded this week.
