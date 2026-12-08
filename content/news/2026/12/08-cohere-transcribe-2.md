---
title: "Cohere's Second Transcribe: Open-Weight ASR Grows Up"
date: 2026-12-08T06:00:00Z
draft: false
slug: cohere-transcribe-2-open-weight-asr
categories: [open-source]
tags: [open-source, speech, asr, cohere]
params:
  author: AI Beat Desk
  summary: >-
    Cohere Transcribe 2 arrives nine months after the original, fixes the
    missing word-level timestamps, and ships a 450M Nano variant that processes
    audio at 20,000× real time. It sits at the top of the Hugging Face Open ASR
    Leaderboard with 4.39% WER on English, under Apache 2.0.
---

The original [Cohere Transcribe](https://huggingface.co/blog/CohereLabs/cohere-transcribe-03-2026-release), released in March 2026, made a reasonable case for itself — 5.42% average word error rate on the Hugging Face Open ASR Leaderboard, Apache 2.0, competitive with Whisper Large v3. But it shipped with a noticeable gap: no word-level timestamps, no diarization, and you had to specify the language manually. It was a research release that felt unfinished for production use.

[Transcribe 2](https://cohere.com/blog/transcribe-2), out December 7, closes two of those three gaps.

The model is now 2 billion parameters and reports 4.39% average WER across seven English datasets on the same leaderboard — best among open-weight models. Word-level timestamps are built in. Automatic language detection means you no longer have to tell the model what it's hearing. There are selectable verbatim and clean transcript modes, which matters for applications where filler words and false starts are either important signal (verbatim interview notes) or pure noise (meeting summaries). Speaker diarization is still absent.

The more interesting addition is [Transcribe 2 Nano](https://cohere.com/blog/transcribe-2), the 450M-parameter variant targeted at edge and compute-limited deployments. It reports 5.22% WER on English. For applications where low latency matters less than cost or offline capability — medical transcription on a device without internet, field recordings in remote locations — Nano's size-to-accuracy ratio is worth paying attention to.

The full 2B model's batch throughput sits above 8,700× real time on H200 GPUs (20,000×+ for Nano), fast enough that compute is unlikely to be the bottleneck in batch workflows. Online serving figures on a single H100 with vLLM are lower — 4,310× for Transcribe 2 and 8,120× for Nano — but still far ahead of real-time requirements.

Both models cover 14 languages, including English, major European languages, Mandarin, Japanese, Korean, Vietnamese, and Arabic. Apache 2.0 on weights means commercial use without negotiating a license. The models are on Hugging Face and available via the Cohere API for teams that want hosted inference.

This comes three days after Microsoft shipped [MAI Transcribe 2.5](https://microsoft.ai/news/mai-transcribe-2-5/), which covers 60+ languages and hit a 4.5% average WER across 64 languages on FLEURS, with significantly improved diarization. The two are pulling in different directions: Microsoft on breadth, multilingual depth, and enterprise pricing ($0.10/hr); Cohere on open weights and on-device size. Neither dominates across all axes.

For anyone running open-weight speech pipelines, Transcribe 2 is the most capable drop-in replacement Whisper alternative currently available with a permissive license. The Nano model in particular is worth evaluating — 450M parameters with timestamps and language detection covers a lot of practical ground.
