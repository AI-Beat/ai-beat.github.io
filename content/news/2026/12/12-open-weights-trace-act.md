---
title: "Open Weights and Paper Trails"
date: 2026-12-12T06:11:39+00:00
draft: false
slug: open-weights-trace-act
categories: [policy]
tags: [open-source, regulation, hugging-face, bittorrent, trace-act]
params:
  author: AI Beat Desk
  summary: >-
    Two things happened this week that belong together: Congress introduced a
    bill requiring identity verification for downloads of covered open-weight
    AI models, and a volunteer project launched a BitTorrent-based archive
    designed to make those models available without any central point of control.
    The TRACE Act's technical scope is broader than its press framing suggests,
    and OpenFace's response has its own limitations — but their simultaneous
    appearance makes the underlying tension unusually visible.
---

On December 9, Reps. Josh Gottheimer and John Moolenaar introduced the [TRACE Act](https://cryptobriefing.com/bipartisan-bill-kyc-open-weight-ai-models/) (H.R. 11301), a bipartisan House bill that would require platforms like Hugging Face and GitHub to collect and verify the identities of users who upload or download "covered" AI models. The press framing leaned heavily on Chinese hackers and national security. The bill's actual scope is considerably messier.

Covered models include those tied to "foreign entities of concern" — China, Iran, and North Korea by name. So far, easy to frame as a targeted measure. But according to [one close reading of the bill](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants), the covered-model definition includes derivatives: fine-tunes, distillations, model merges, and quantizations. The full text hadn't been posted publicly as of December 10, so this reading isn't yet confirmed against the actual statutory language. If accurate, the technical surface area expands significantly. Qwen has over 180,000 derivative models on Hugging Face. Converting a Qwen checkpoint to GGUF for local use — something done tens of millions of times a month, judging from download counts — would not remove the file from scope. Commerce would hold authority to adjust thresholds and add new designations later. The bill was referred to the House Energy and Commerce Committee. No hearings are scheduled.

Whether this passes, stalls, or gets narrowed significantly in committee is uncertain. What's notable is that it represents the clearest articulation yet of a regulatory approach that treats model weights as controlled distribution items — analogous, in some lawmakers' framing, to export-controlled hardware. That framing has been building for two years; the TRACE Act is its most specific legislative form.

Two days later, [OpenFace](https://openface.co/) appeared on Hacker News.

OpenFace is a volunteer-run archive of open-weight models and datasets distributed over BitTorrent v2 and HTTP WebSeeds. Its design is explicitly oriented around the problem of centralized control. The central service stores only manifests, search indexes, and torrent metadata — not the model files themselves. "Witness workers" stream-hash files in RAM without touching disk, verify SHA-256 values, sign the results with Ed25519, and publish a canonical `.torrent`. Volunteer nodes monitor swarm health and preferentially seed the least-replicated archives; swarms with fewer than three copies are marked Endangered. The site estimates its core infrastructure costs around $40–50/month since it stores no weights itself.

The technical decisions are coherent for the stated goal. By pushing storage and distribution to a volunteer peer-to-peer swarm, OpenFace avoids the single point of failure that makes a Hugging Face takedown order straightforward to execute. The CLI supports both seeding from new downloads and seeding from an existing local HuggingFace cache, which lowers the barrier to becoming a node. The drop-in `HF_ENDPOINT` proxy means existing tooling — `transformers`, `hf_hub`, whatever you use — works without modification.

The HN thread was skeptical in useful ways. The most pointed criticism: OpenFace's current deployment depends on Cloudflare for DNS and CDN, which sits in direct tension with the project's resilience goals. If US authorities issued a takedown, the first target would be Cloudflare, not the BitTorrent swarm. The second criticism lands differently: a permanent BitTorrent archive of a poisoned or backdoored model checkpoint is also permanent. The integrity guarantees cover file corruption, not the legitimacy of what was archived in the first place. The team's response in the thread acknowledged both issues and mentioned Tor and `.onion` endpoints as partial answers to the first.

It's worth being precise about what OpenFace actually solves. If the TRACE Act passes in its current form and Hugging Face is required to implement identity verification, OpenFace's role isn't to help anonymous users circumvent that requirement on HF — it's to provide an alternative distribution channel that doesn't route through any covered platform. Whether that counts as compliant depends on how the final regulations are written and whether they extend to downstream distribution. That question has not been answered, partly because the bill doesn't have text that the public has verified.

What both stories share is a collision that has been approaching for some time: the open-source AI ecosystem was built on the assumption that model weights are more like data than like controlled exports. That assumption is now contested in legislation. How the community responds — through technical infrastructure like OpenFace, through legal lobbying, or through both — will shape whether the next generation of open-weight models is as widely accessible as the current one.
