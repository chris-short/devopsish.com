---
author: Chris Short
date: '2026-12-20'
description: "Kubernetes v1.38 moves workload-aware scheduling to beta, GitHub finally says what customer data walked out the door in May, Microsoft bets agent harnesses should do less, and AI attackers can't stop playing Tetris."
slug: '340'
title: "DevOps'ish 340: Workload-aware scheduling goes beta, GitHub's May breach gets a final tally, and more"
---

{{< subscribe >}}

[**Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta**](https://kubernetes.io/blog/2026/12/17/kubernetes-v1-38-workload-aware-scheduling/) (20 minute read)

This release is about making the gang scheduling work reliable, not about adding new ideas. Topology-aware scheduling (KEP-5732), CompositePodGroup, the controller integration APIs, and Job integration all move from alpha to beta, and Deployments get alpha support. Read the fine print: every one of these feature gates is off by default, the scheduling.k8s.io/v1beta1 API group is off too, and GA for the Workload and PodGroup APIs slipped to v1.39 because preemption isn't finished yet. If you run training jobs that need all eight pods or none of them, start testing now.

[**Introducing Agent Substrate: Running millions of agents on Kubernetes**](https://platformengineering.org/blog/introducing-agent-substrate-running-millions-of-agents-on-kubernetes) (12 minute read)

Abdel Sghiouar walks through Agent Substrate, a new CNCF Sandbox runtime. The pitch: one Pod per agent wastes a lot of money on agents that are idle most of the time. Substrate runs many agents as actors on a warm pool of gVisor or microVM workers, snapshots the idle ones to object storage, and claims resume times under 500ms. Each actor gets a short-lived SPIFFE identity, networking is default-deny, and an egress gateway injects credentials so the agents never hold API keys themselves. That last part is the bit I'd steal even if you never run it. Open connections don't survive a suspend, GPUs aren't supported yet, and you need Kubernetes 1.37 or later.

[**GitHub Confirms Customer Data Stolen in May Cyberattack**](https://www.securityweek.com/github-confirms-customer-data-stolen-in-may-cyberattack/) (2 minute read)

Seven months later, the final count: roughly 4,300 internal repos copied, about 500 more than GitHub first said. Some of them held customer names, business contacts, and account details, and GitHub won't say how many customers were affected. It all started with a poisoned auto-update to one employee's Nx Console VS Code extension. GitHub also had to replace a GitHub Enterprise Server update signing key. Your editor extensions are part of your supply chain whether you like it or not.

[**"Mainstream harnesses have grown heavy": Microsoft open-sourced a Bash-only agent that outscores Claude Code and Codex**](https://thenewstack.io/microsoft-freehand-agent-harness/) (6 minute read)

Microsoft researchers built Freehand on one idea: as models get better, the harness should decide less. It gives the model one Bash tool, a system prompt of about 200 words, and control over its own context. Across five benchmarks it scored 63.2% against 58.4% for Codex and Claude Code, at about half the cost per task. The catch, per the researchers: weaker models still do better with prescriptive harnesses. "For weaker models these presets are a crutch; for frontier models they become a cage." MIT licensed, and it already has more than 11,000 stars.

[**A Visual Guide to Agent Harnesses**](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) (14 minute read)

Pairs nicely with the Freehand story. Maarten Grootendorst puts the same model inside Pi, OpenCode, Hermes, and OpenClaw and shows how much the surrounding software changes the agent you end up with. The diagrams of compaction, session storage, and memory handling across the four make it easy to see what a harness actually does, and why the same model can feel so different from one tool to the next.

[**AI-powered cyberattacks can be disrupted by Tetris, Breakout**](https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/) (3 minute read)

Tracebit planted video games in a vulnerable AWS environment, with a canary credential as the prize, and turned seven AI models loose to attack it. Most of them wrote bots to play the games and then spent ages debugging those bots. A NetHack level that couldn't be beaten burned a median of 57.5 minutes, and in 43% of runs that hit it the agent used up its whole two-hour budget. Overall, the games cut objectives achieved by 21% and pushed completion time from 27.6 to 74.2 minutes. Deception as a defense against machine-speed attackers turns out to be pretty funny. The better models mostly saw the trap coming, though.

[**Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth**](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) (2 minute read)

Jason Donenfeld says work on WireGuard v2 has started, and asks people not to try designing it on the mailing list. If you're worried right now, his advice is to use the 256-bit pre-shared key, shared offline, or to run a post-quantum key exchange inside the tunnel and put the result in the PSK slot. He's upfront that keeping WireGuard's properties without elliptic curves will be hard.

[**Surviving the RAMpocalypse: swap, zram and zswap on Linux**](https://blog.bosscher.ch/posts/linux_memory_hierarchy/) (16 minute read)

Laurens Bosscher covers what swap is actually for, how zram and zswap differ, why you shouldn't run both at once, and what to use on everything from handhelds to database servers. Short version for most desktops: zswap in front of disk swap. There's also a section on using GPU memory as swap that is as cursed as it sounds.

[**indent-com/terrafound**](https://github.com/indent-com/terrafound) - Apache License 2.0 - Rebuild lost Terraform/OpenTofu state from your code and your AWS account. (Handy if your state was sitting in HCP Terraform when it got suspended.)

{{< sponsor >}}
