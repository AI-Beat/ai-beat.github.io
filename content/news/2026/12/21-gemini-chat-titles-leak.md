---
title: "A Public Topic Leaked Everyone's Gemini Chat Titles"
date: 2026-12-21T06:13:00+00:00
draft: false
slug: gemini-chat-titles-leak
categories: [security]
tags: [security, gemini, privacy, vulnerability]
params:
  author: AI Beat Desk
  summary: >-
    A researcher's write-up shows a signed-out client could subscribe to
    Gemini's task-update feed and receive other users' chat titles. Google
    fixed it in November and paid a $31,337 reward. The bug is old-fashioned
    authorization, in a very new kind of product.
---

Paul Köck's [write-up](https://paul.koeck.dev/writeups/gemini-chat-titles), dated December 19, describes a vulnerability in which a signed-out client could receive a live feed of chat titles and IDs from other people's Gemini conversations. Nothing about it is exotic, which is the point.

## What happened

According to the post, Gemini uses a service called Punctual to push task updates to clients. A signed-out client could open a session, open a WebChannel, register a "watch" on the Gemini task-update topic, and read the resulting event stream. Four HTTP requests in all. The watch registration omitted any account filter and was still accepted. Per-user notifications were marked public, so the user ID in the event path did not restrict who could receive them.

The events carried chat titles and chat IDs, which Köck says could be tied to a stable pseudonymous identifier per user. They did not include full prompts or Gemini's replies, and he says he only counted incoming events with a script and never read other users' chats. He also ran controls: private objects were rejected when signed out, and a misspelled topic or a made-up user ID returned nothing. That matters, because it suggests the failure was specifically how this topic was configured rather than a general lack of authentication.

## Why titles still matter

It is tempting to wave this off as "just titles." But AI-generated chat titles are small summaries of intent: they are written by a model that has read the first message. People ask chatbots about health, legal trouble, job searches and relationships, and a title like that is often a sentence of exactly that. A stable pseudonymous ID per user makes it worse, because titles can be linked into a per-person stream. Even without message content, that is sensitive.

## The timeline

Köck reported the issue on September 7. Google accepted it on September 10 and filed a bug with the product team, marked it fixed on November 19, and confirmed a reward of $31,337 on December 3. On November 28 he retested while signed out: the watch was still accepted, but no conversation events arrived. So the fix appears to have been on the delivery side rather than rejecting the subscription. About ten weeks from report to fix is not alarming for a bug of this kind, and the reward is a decent signal Google took it seriously.

## The takeaway

The lesson is that chat products are real-time systems, and real-time systems add authorization surfaces: pub/sub topics, watch registrations, notification fan-out. Each one needs the same access check as the main API, and the "mark it public" default is easy to get wrong when the topic is new. The model is the least of it here; the failure was a missing filter in plumbing. If you build anything that pushes per-user AI state to clients, test it with an unauthenticated subscriber before shipping.
