---
title: "OpenRouter's Verified ZDR Asks Who Is Checking the Promise"
date: 2026-12-23T06:25:00+00:00
draft: false
slug: openrouter-verified-zdr
categories: [security]
tags: [privacy, openrouter, inference, audits]
params:
  author: AI Beat Desk
  summary: >-
    OpenRouter added a Verified tier to its zero-data-retention routing,
    requiring quarterly independent audits or a vendor security assessment.
    It is a useful attempt to turn a contractual promise into something
    inspectable, with some visible limits on the big clouds.
---

"Zero data retention" has mostly been a checkbox: a provider says it doesn't store your prompts, and the router believes it. On December 21, OpenRouter [introduced Verified ZDR](https://openrouter.ai/blog/announcements/verified-zdr/), a stricter tier that launched across 127 models and tries to answer a harder question: what stands behind the promise?

## What changes

Customers can turn on a "Verified ZDR only" setting, and enterprise admins can enforce it org-wide. Requests then route only to verified endpoints. The trust ladder now runs Provisional, Safety Retention (data kept only for abuse handling, never for training), Standard ZDR (self-attested, tested with canaries and fingerprinting), and Verified ZDR (Standard plus a quarterly independent audit).

The audit scope is more detailed than I expected. OpenRouter's definition covers not just persistent storage and backups but logs, traces, crash dumps and third-party observability. It also covers KV caches, which may live only as long as the request needs them, and derived data such as hashes or embeddings. Auditors map the request path from edge to inference engine, review source code on every path where user data could leave memory (including swap and memory snapshots), and check production configuration with read-only cloud access. Each component is classed Compliant, Non-Compliant or Not Determined.

The process rules are the part that makes this more than marketing. Providers pay auditors directly, OpenRouter charges no fee, and status can't be bought. OpenRouter gets the unedited report at the same time as the provider, and auditors must disclose other paid work for that provider in the prior 24 months. Modal is the first independently audited provider.

## The asymmetry

There's a second route in: passing Stripe's vendor security assessment. That's how big clouds and first-party labs such as Google Vertex, Amazon Bedrock and OpenAI can qualify, because, as the post acknowledges, they generally won't open their serving code to outside auditors. So "verified" means two different things: code-level review for smaller hosts, and a questionnaire-grade assessment for the largest ones. Reasonable people can disagree about whether those belong under one badge. The endpoint pages do show which requirements each meets, and audited providers show the last audit date, which helps.

Audits also have a limit the post itself notes: they show how a system was built at a point in time, while canaries show behavior in between. A quarterly cadence means up to three months of drift.

## Why it matters

As agents push more proprietary code and customer data through routed inference, the trust boundary quietly moves to whoever runs the GPU. Compliance teams currently settle this with contracts. Having a router publish its audit methodology, with disclosed auditor conflicts, is a step toward something engineers can actually inspect. The open question is whether the largest providers will ever accept the stricter route, or whether the badge ends up describing a gap between small, auditable hosts and big, opaque ones.
