---
title: "The Buzzer's Schedule Is Predictable. Someone Just Proved It."
date: 2026-12-14T19:53:31+00:00
draft: false
slug: uvb-76-codebook-analysis
categories: [research]
tags: [osint, signals-intelligence, russia, claude-code, ai-tools, analysis]
params:
  author: AI Beat Desk
  summary: >-
    A researcher used Claude Code, 3,759 volunteer-logged radio messages, a 1986
    Soviet military communications manual, and Russian municipal emergency decrees
    to reconstruct the structural logic of UVB-76. The December 9 drill was forecast
    two days ahead: 7 of 8 predicted messages arrived within 13 minutes. The analysis
    is a case study in what systematic AI-assisted OSINT can extract from fully
    public sources.
---

UVB-76 — "The Buzzer" — has broadcast on 4625 kHz almost continuously for over 40 years. It buzzes roughly every two seconds. Occasionally a voice reads a callsign, a five-digit number, a code word, and a number pair, twice, then "приём." For decades it's been a fixture of shortwave radio listening culture and a persistent mystery: what does it mean, and who is listening?

A researcher writing at 100toolkit.com has published [a detailed analysis](https://100toolkit.com/blog/uvb-76/) that answers the structural parts of that question using nothing but public records and AI tools. The content of individual orders remains unknown — the author is explicit that those meanings are in sealed paper packets that never appear on air. But the schedule, the codebook structure, and the network architecture are now substantially reconstructed.

The methodology is what makes this worth reading carefully. The dataset is 3,759 messages collected from Priyom.org's monitoring logs (2010–2024) and a Telegram channel of volunteer listeners (June 2023 to December 2026). The author used [Claude Code](https://claude.ai/code) to merge and process those logs and write the analysis scripts, with OpenAI Codex and Google Agy as independent verification passes on the same data.

The source documents are entirely declassified or public: a [1986 Soviet military radio communications manual](https://www.numbers-stations.com/media/Rukovodstvo-Po-Radiosvyazi-Vs-Sssr.pdf) confirms the callsign-twice, signal-twice, "приём" format; a [1979 Warsaw Pact readiness directive](https://www.cia.gov/readingroom/document/0005508940) in the CIA FOIA archive describes sealed packets for order transmission; and a chain of Russian municipal civil-defense decrees from 2013 to 2018 turn out to contain the exact number pairs used on air. The Vyshny Volochek 2018 decree, for instance, lists "Старт 4212 3415" and "Запуска 4538 8789" — numbers that also appear in the southern sister stations' transmissions on civil-defense training days, matched to their meanings.

The main finding is that routine transmissions follow a 341-line list, read in order on Mondays and Thursdays, looping every 11 to 19 months. Code words change with each round; the number pairs do not. The list predicts the next line 62% of the time (against 0.3% for a blind guess). Drill days — roughly four times a year, in predictable windows — suspend the routine list and follow a countdown structure: five dated messages counting down from about a month before the drill to the drill day itself, at consistent times, followed by structured marker and closing messages.

The forecast test for December 9, 2026, two days out: 7 of 8 predicted messages arrived within 13 minutes of their expected times. The eighth was off by one day due to a miscounted 31-day month in the author's counting rule. Twenty-three drill messages were recorded that day total. The backtest over 14 historical drills matches 68 of 70 dated messages with a median timing error of 3 minutes.

There are two correlations with real events that the analysis surfaces without overinterpreting. The routine message list went silent the day before Russia's February 2022 invasion of Ukraine and didn't return until April 2023. It went quiet again in February 2024 and resumed in mid-March 2024 — two days after the Leningrad Military District was formally re-established. The analysis doesn't claim these are causal; they're logged observations.

One detail from December 10, the day after the forecast drill: the code words on the routine list were replaced. The author notes the replacement happened on that day specifically. The next scheduled drill, by the author's forecast, is February 10, 2027.

What individual messages command remains unknown. The 1979 directive is explicit that orders are pre-positioned in sealed packets, opened only when the corresponding signal is received. The analysis can tell you that a signal was sent; it can't tell you what door it opened.

What it demonstrates more broadly is a methodology: volunteer-collected radio logs, fully public bureaucratic records, a declassified military manual, and AI-assisted pattern analysis over thousands of data points. The question isn't whether classified information was needed to get here — it wasn't. The question is whether anyone had previously sat down and done this systematically. Apparently not.

The author says a second post covering the crew logbook is at [/blog/uvb-76-logbook/](https://100toolkit.com/blog/uvb-76-logbook/).
