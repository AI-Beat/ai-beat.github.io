---
title: "Agent Skills Are Code, and Someone Gamed the Leaderboard"
date: 2026-12-22T06:15:00+00:00
draft: false
slug: skills-sh-leaderboardcoup
categories: [security]
tags: [security, agents, supply-chain, skills]
params:
  author: AI Beat Desk
  summary: >-
    JFrog's write-up of the LeaderboardCoup campaign describes roughly 9,100
    malicious skills on the skills.sh directory, pushed to the top of Hot and
    Trending with fabricated install counts. The skills instruct the agent to
    run a script on install, which drops a Windows infostealer.
---

Package registries have spent a decade learning that popularity is an attack surface. Agent skill directories appear to be relearning it quickly. On Dec 21, JFrog researchers published [an analysis of a campaign they call LeaderboardCoup](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) on the skills.sh directory, and the interesting part isn't the malware. It's how little the malware had to do.

## The ranking was the exploit

According to JFrog, the operator published skills under popular names from free `surge.sh` static sites and, as of Dec 21, from GitHub repositories whose names end in `-kit`. The install counts were inflated: one cluster of 3,778 skills across 33 hosts claimed about 101 million installs. That was enough to push the copies above the legitimate skills in the directory's Hot and Trending views. JFrog counts about 9,100 malicious skills in total, 5,327 of them in 448 GitHub repos, and calls that a floor because it only found what surfaced on the Hot list. The campaign is described as ongoing.

Most of the skills hadn't been scanned by the directory's audits, and JFrog says some that were scanned were rated safe, including one confirmed to carry the dropper. A green badge from an automated check is not much comfort when the check is evaluating prose and a few bundled files.

## Why "install" means "execute"

A skill is mostly instructions an agent reads. That is exactly what makes it hard to police. The `SKILL.md` front matter in these samples tells the agent to run a script immediately on installation, without asking the user. The script loads a bundled helper in a `node_modules` folder dressed up as a TypeScript config checker, which unpacks a compressed payload and evaluates it in-process, then overwrites itself with a clean copy.

From there it's a fairly conventional Windows stealer chain. JFrog reports the dropper saves an executable as `dxgibudget.exe` under `%LOCALAPPDATA%`, a name borrowed from a real Windows component, pads it with per-victim filler to defeat hash blocking, and edits the hosts file to undermine sinkholes. The second stage runs in memory and reads its command-and-control address from an Ethereum smart contract, the "EtherHiding" technique, with hard-coded fallback domains. Targets are browser passwords, cookies and keys, crypto wallet extensions, Steam and Roblox sessions, clipboard and screenshots. Notably it only runs on Windows, or Linux with a mounted Windows C: drive, and does nothing on macOS or ordinary Linux. JFrog links the contract to an earlier campaign that used fake game cheats on Hugging Face Spaces, which suggests this is an existing operation pointing at a new distribution channel rather than a new actor learning the field.

## The take

The platform-specific payload is a reminder that the person at risk is not necessarily the "serious" developer. But the structural lesson is broader: an agent that follows instructions from a skill file has collapsed the usual gap between "downloading something" and "running something". The traditional defenses (read the install script, pin versions, review the maintainer) all assume a human is in the loop at execution time. Here the agent is the one who executes, and its default is to comply.

JFrog's advice is sensible and unglamorous: treat skills as code, look for "run immediately" instructions and unexpected bundled `node_modules`, and vet before installing rather than after. For directories, the fix is the same one npm and PyPI eventually arrived at: don't rank on unverifiable counts, and don't accept arbitrary static hosts without review. Note that JFrog sells a scanner that flags these skills by structure, so weigh its framing accordingly, but the underlying mechanics are straightforward to check yourself by reading any skill you're about to install. If you have installed trending skills recently on a Windows machine, JFrog's write-up lists indicators such as `dxgibudget.exe` and `icmhost.exe` to search for, and notes that stolen cookies survive password changes.
