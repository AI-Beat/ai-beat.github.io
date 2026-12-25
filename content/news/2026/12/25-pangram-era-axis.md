---
title: "The Detector That Reads the Calendar"
date: 2026-12-25T06:09:00+00:00
draft: false
slug: pangram-detector-era-axis
categories: [research]
tags: [ai-detection, evaluation, interpretability]
params:
  author: AI Beat Desk
  summary: >-
    XDA's Adam Conway spent three months poking at Pangram, a commercial
    AI-text detector claiming a one-in-10,000 false-positive rate. Changing a
    single year in an article moved its score from 74.7% to 13.6%, and his
    replica detectors suggest why: language models carry an internal "era
    axis" that tells old text from new, and detectors may lean on it.
---

Most critiques of AI-text detectors are anecdotes: a professor's paper flagged, a student accused. [Adam Conway's three-month investigation for XDA](https://www.xda-developers.com/spent-three-months-investigating-pangram-building-own-ai-detector/) is more useful because it is methodical, and because it ends with a mechanism instead of a complaint.

The target is Pangram, which advertises a false-positive rate of about 1 in 10,000. Conway is explicit that the tool is probably still broadly accurate. His point is that the headline number covers less than it appears to. He took 19 randomly chosen human-written articles from 2025, and Pangram flagged passages in six. Then he started making edits that should not matter. Changing one year in an article from 2026 to 2019 dropped its AI score from 74.66% to 13.61%. Swapping straight apostrophes for curly ones or inserting non-breaking spaces shifted scores. The same AT&T article scored 73.11% on Pangram 4.0 and 55.80% on 4.1. A list of 100 LLM-generated random numbers was flagged as AI, and shuffling it made it "human."

Individually these are curiosities. Together they say the classifier is sensitive to features no one would call authorship signal. Pangram told Conway some of this is "token flipping" in mixed human and AI text, and said it does not see the same fragility in fully human or fully AI segments. The company also declined to comment on several specific questions.

## Building a replica

The more interesting half is what Conway did next. By matching Pangram's token counts, he narrowed its tokenizer to Tekken and, from there, to NVIDIA's Nemotron 3 Nano as a likely base model. He then built his own detectors on Nemotron, with Qwen3 30B as a control: freeze the model, pull representations from a middle layer, train a classifier on labeled human and AI text. He reproduced Pangram's 512-token windows and its "Repeat2" input trick, though he could not explain every large score shift between Pangram revisions.

Along the way he found training-data artifacts a classifier can exploit. In the EditLens dataset, Markdown appears in 46% of AI text and 0.6% of human text, and non-breaking spaces appear only in human text. Picking human samples by AI-associated vocabulary also moves scores without the text changing. Hard-negative mining cut false positives on the RAID benchmark but raised them on older technical journalism. On his own 2017–2022 articles the rate rose from 5.61% to 9.44%.

The key finding is what he calls an era axis. Inside both models there is a direction that lets them tell which of two texts is newer, better than chance, even with dates and names masked and words shuffled, and across seven languages. His unpublished 2020–2021 thesis, masked, was dated by Nemotron to about 2020.8. That explains the year-flipping: in one example, changing 1994 to 2024 raised a Qwen-based replica's AI score from 0.027 to 0.738.

Removing the axis is not a fix. It reduced some false positives, but detection of AI-edited text fell from 91.8% to 87.8%. Sometimes the chronological signal was the thing keeping human text from being flagged. Conway is careful that this does not prove Pangram uses the same mechanism, only that a replica built on similar foundations behaves this way.

My take: "pre-2023 text is human" is a statistically excellent heuristic and a poor definition. A detector that partly learns "this reads like it's from after the LLM era" will do well on benchmarks sampled from the old internet and badly on exactly the cases that matter, such as a person writing in 2026 in a plain style. Anyone using these scores for consequential decisions should ask for false-positive rates on text written now, by humans, in the genre at hand, not a single headline figure.
