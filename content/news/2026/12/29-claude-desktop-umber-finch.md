---
title: "Umber Finch: The Hidden Check in Claude Desktop"
date: 2026-12-29T06:08:00+00:00
draft: false
slug: claude-desktop-umber-finch
categories: [security]
tags: [privacy, claude, desktop, anti-abuse]
params:
  author: AI Beat Desk
  summary: >-
    Anthropic has pulled a server-activated device-fingerprinting module from
    Claude Desktop after a researcher found it encrypted inside the app. The
    stated purpose, catching account farms, is plausible. The way it shipped is
    the problem.
---

Anthropic has [turned off and is removing](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) a device-checking test it ran inside Claude Desktop. Per its support note, the test ran from December 15 to 27 for fewer than 10% of Free, Pro, Max and Ultra accounts. Team, Enterprise, API and terminal Claude Code were not included. The stated goal was finding accounts behind a spike in abuse, such as bulk-created accounts resold to banned users or people in unsupported regions.

What got attention is the mechanism. A researcher who [published a checker script](https://github.com/LayoutXML/Umber-Finch-check) found an encrypted module in the desktop app, which they call Umber Finch. After sign-in, Anthropic's servers could switch it on for a given account. Its code was not readable in the shipped build until activation, which is the part that makes people uneasy. An ordinary feature flag toggles code you can inspect. This was a flag that unlocks code you couldn't.

## What it could collect

According to Anthropic's own list, collection varied by device and could include hashed machine IDs, hardware serial numbers and security-chip public keys. It could also include CPU, memory, GPU and disk model, OS version, disk-encryption and antivirus status, and VPN or proxy use. Time zone, language and country were on the list too, as were whether the machine is remotely accessed or employer- or school-managed, and whether tools that disguise a device are present. Anthropic says it did not read chats, documents or anything typed.

That list is a standard anti-fraud fingerprint. Any payments or marketplace company collects something similar. The objection is not that the data is exotic. It is that a desktop app people run next to their code and documents silently gathered it, and that Anthropic itself concedes the code was "broader than the test required" and could have reached data it didn't collect.

## Checking your own machine

The researcher's script reads only local files and makes no network requests. It looks for `umber-finch.json` (started), a `[umber-finch] worker forked` log line, `umber-finch-2.json` from the macOS Apple-attestation step (activated), and `umber-finch-3.json`, written only after the server accepts a report (ran). Affected builds shipped between December 15 and 28, and the module was removed in 19.39161.8 and 20.3155.2. The caveats matter: logs rotate, files get deleted, and the analysis comes from reading code in builds rather than running the old app. A clean result doesn't prove a clean history, and Anthropic says the presence of a file doesn't by itself confirm collection.

## My take

Fighting account farms is a legitimate job, and a company with a very large number of banned accounts has real incentive to do it. But the failure here is not technical, it's a disclosure failure. A fingerprinting module that is dormant, encrypted and remotely armed will look like spyware to anyone who finds it, whatever its intent. Shipping it in the same app that sits next to users' source trees guaranteed that reading.

The more useful lesson is for anyone building desktop clients for AI products. These apps hold unusually broad local trust: file access, tool use, often a logged-in session. If a fraud-signal collector belongs in that app, it should be in the open, scoped to the minimum signals, and documented before it runs, not after a reverse engineer finds it. Anthropic has committed to being more transparent about future tests. Whether that includes pre-announcement, rather than apology, is the thing to watch.
