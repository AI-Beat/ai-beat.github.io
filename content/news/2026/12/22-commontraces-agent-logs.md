---
title: "Commontraces Wants Your Agent Sessions in the Public Domain"
date: 2026-12-22T06:16:00+00:00
draft: false
slug: commontraces-agent-logs
categories: [open-source]
tags: [open-source, datasets, agents, coding]
params:
  author: AI Beat Desk
  summary: >-
    A new crowdsourced project, commontraces, collects redacted coding-agent
    session logs from volunteers and releases them under CC0, aiming to give
    open-weight researchers the kind of real-world trajectory data closed labs
    already get from their own users.
---

Open-weight coding models have a data problem that isn't about web text. The scarce resource is trajectories: real sessions where an agent reads a repo, runs commands, fails, backs up, and eventually works or doesn't. Labs that operate popular coding products see these at scale. Everyone else mostly trains on synthetic rollouts or scraped GitHub. [commontraces](https://commontraces.org/) is an attempt to close part of that gap by asking users to donate their own.

## How it works

The project's page describes a CLI (installable with `uv tool install commontraces` or a shell script) where you log in, then either ask your own coding agent to suggest sessions worth sharing or pick them in a terminal UI. Each selected session is redacted locally, so keys and personal details are stripped on your machine before upload, then published after you review it. You can flag sessions that should never be uploaded and publish anonymously, in which case the author isn't stored. Accounts don't require an email. Everything published is CC0, and the code lives in an open-source repository.

The page doesn't name the operators, gives no launch date, and shows no aggregate totals, so I can't tell you how large the corpus is. The recent contributions it displays run from 64 to 213 steps, with some tagged "worked" or "partly" and the models listed including claude-sonnet-5 and claude-sonnet-5.5. That outcome label is the most useful detail: trajectories with success annotations are far more valuable for preference or reward modeling than raw logs.

## What I'd want to know

The obvious concern is privacy, and client-side redaction is the right architecture, but it is only as good as its patterns. Agent sessions are unusually leaky: they contain file paths, internal hostnames, snippets of proprietary code, pasted stack traces, and environment dumps. Regex-style secret scrubbing catches API keys; it does not catch a client's schema or a half-formed product idea in a prompt. The review step before publishing is doing real work, and contributors should treat CC0 as irrevocable. Once a trace is in the public domain it can't be recalled.

There's also a licensing wrinkle the page doesn't address. Sessions contain model outputs, and providers' terms differ on whether outputs can be used to train competing models. Whether that matters depends on the provider and the contributor, and it's something a downstream user of the dataset will need to check rather than assume.

Selection bias is the other issue. People who volunteer sessions will skew toward ones that went well, or toward enthusiasts working on open-source code, which isn't the distribution of messy enterprise repos where agents struggle most. The "partly" and "worked" tags suggest the maintainers know this, and failures are exactly what a training set needs.

Still, the idea is a good one. Shared-trace corpora are one of the few ways open research can get closer to real usage, and making it a deliberate, reviewed donation rather than scraping is the more defensible route. Whether it reaches useful scale is the open question; a few thousand clean, labeled trajectories would already be interesting for evaluation, and tens of thousands would start to matter for training.
