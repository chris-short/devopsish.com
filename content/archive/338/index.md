---
author: Chris Short
date: '2026-12-06'
description: "Anthropic fumbles the rollout of a lattice crypto finding, Amazon ships an open-weights coding model, someone wrote a Rust Nvidia driver with AI help, and your browser tab can now be a Kubernetes node."
slug: '338'
title: "DevOps'ish 338: Anthropic's crypto rollout chaos, Amazon Ergo, a Rust Nvidia driver, and more"
---

{{< subscribe >}}

[**More AI commits. More CI runs. Same budget.**](https://www.warpbuild.com/start?utm_source=devopsish&utm_medium=newsletter&utm_campaign=h2-2026&utm_content=devopsish-2026-12-06)

AI agents open more pull requests, and every one runs your pipeline. WarpBuild runs GitHub Actions twice as fast at half the cost, with unlimited concurrency. Plan for 2027 build volume without a bigger CI bill and zero maintenance. Try it with $50 in free credits using code START50.

[**Rebuilding a 2,500-VM test lab on KubeVirt: Keeping IPMI provisioning with KubeVirtBMC**](https://www.cncf.io/blog/2026/12/03/rebuilding-2500-vm-test-lab-on-kubevirt/) (11 minute read)

An unnamed adopter moved about 2,500 test VMs across roughly 300 hosts and 10 team-owned vSphere clusters onto KubeVirt, in place and batch by batch. The interesting part isn't the VMs. Their tests drove machines over IPMI through Metal3 and VirtualBMC, so moving only compute and disks would have broken every BareMetalHost. Forklift handled the workload migration while KubeVirtBMC recreated a virtual BMC for each VM as a declarative Kubernetes resource, and Metal3 only needed a new BMC address and credentials. The maintainers are upfront that "equivalent" doesn't mean full IPMI command coverage, so check the commands your tooling actually uses before cutover.

[**Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention**](https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/) (7 minute read)

Nitin Ware ran the same busy-loop workload three ways on a two-CPU node. kubectl top showed 2001m both times, but CPU pressure went from 0.33% to 99.63% once six loops were fighting over two cores. A pod with a 500m limit on a mostly idle node still hit 75% pressure from throttling. PSI metrics are stable as of Kubernetes v1.36 and come out of the kubelet Summary API and the cAdvisor endpoint, so if you've been chasing latency with utilization graphs alone, this is the signal you were missing. The appendix has the full kind setup if you want to reproduce it.

[**Inside the chaotic rollout of Anthropic's cryptographic breakthrough**](https://www.fastcompany.com/91650570/chaotic-rollout-anthropic-cryptographic-breakthrough) (6 minute read)

Anthropic dropped a draft paper on an unreleased Claude's lattice math findings into an academics' Slack channel the night before MIT's invite-only Lattice Frontier workshop, then didn't show up to explain it. Peter Schwabe, who helps oversee two of the CRYSTALS algorithms in question, says nobody from Anthropic told his team. He got the paper through the academic whisper network. The finding doesn't threaten anything practically today because the compute required is enormous, but Chris Stokel-Walker's piece is really about disclosure. A two-week rumor mill full of cryptographers panicking is not how you want the post-quantum world to learn about potential weaknesses.

[**Introducing Amazon Ergo: A fast, cost-effective open-weights model**](https://www.aboutamazon.com/amazon-ergo) (5 minute read)

Amazon announced Ergo at re:Invent, an agentic coding model with open weights on Hugging Face. It's a mixture-of-experts model with 1.1 trillion total parameters, 55 billion active per token, and a 1M token context window. On Bedrock it runs on Trainium3 at over 400 output tokens per second for $1 per million input tokens and $3 per million output. Amazon says it ranks first among U.S. open-weights models on the seven coding benchmarks it reports, which is a carefully drawn box. Note the weights ship under the Amazon Ergo Open-Weights License, a custom license and not an OSI one, so read it before you build on it.

[**New Open-Source Rust-based Nvidia Linux Driver promises AI performance boost**](https://www.patreon.com/OpenSourceWatch/posts/new-open-source-176864022?post_id=176864022) (3 minute read)

Eric Hartford (Dolphin, QuixiAI) released nvdriver, a Rust kernel module written with AI help that aims to replace Nvidia's proprietary one. He claims it unlocks PCIe peer-to-peer on consumer RTX cards, full Resizable BAR, and VM passthrough without an enterprise license, while working with stock CUDA, PyTorch, and NCCL. Open Source Watch pokes the right holes. It's v0.1, real hardware testing was mostly on eight V100s, nobody has independently checked the claims, and calling it clean-room is a stretch when it came from picking apart Nvidia's binary. Over a thousand stars in two days says people want this badly. Keep it off anything that matters for now.

[**tabernetes: a Kubernetes cluster whose nodes are browser tabs**](https://tabernet.es/) (3 minute read)

Open the page and your browser (or phone) joins a live Kubernetes cluster as a node. The tab boots a WebAssembly-compiled Linux kernel, the scheduler hands it a pod, and when you close the tab Kubernetes reschedules the pod on someone else's. A custom runtime called tabc does the work, and opting in takes one line: runtimeClassName: tab. There's a shared button that renders a Mandelbrot set split into 64 tiles computed in awk across everyone's tabs. Completely silly, genuinely clever, and a nice way to explain what a node actually is.

[**How to show Kubernetes Secrets are encrypted at rest**](https://nirmata.com/2026/11/30/how-to-show-kubernetes-secrets-encryption-at-rest-to-auditors/) (11 minute read)

Encryption at rest for Secrets is off by default, base64 is not encryption, and disk encryption doesn't count. This walks through the three things an auditor actually needs to see: an EncryptionConfiguration whose first provider isn't identity, a new Secret landing in etcd with the provider's prefix, and proof that existing Secrets were rewritten after the change. There's a handy table comparing providers (KMS v2 is the recommendation, aescbc is not) and an FAQ covering key loss and automatic config reload. It's on a vendor blog but sticks to what the kubernetes.io docs say and cites them.

[**You have to be disagreeable to use AI well**](https://www.seangoedecke.com/you-have-to-be-disagreeable-to-use-ai-well/) (5 minute read)

Sean Goedecke compares LLMs to the palantir. The people it broke were smart, and the one who used it well had the willpower not to trust it. When a model hands you a thousand-line diff and swears every line is essential, you need enough ego to tell it to come back with something simpler, even when you don't fully follow its reasoning. Hand off as much as you can, but keep your own taste. He says about 80% of his posts ship with at least one point the models begged him to change.

[**Just pick the smarter model**](https://www.seangoedecke.com/just-pick-the-smarter-model/) (3 minute read)

Goedecke again, arguing you should use the smartest model you can afford instead of the smallest one that might do. You pay per token, not per solution, so a model that costs five times as much but needs a tenth of the tokens comes out ahead. Real problems also tend to hide a pile of other problems underneath, and a smarter model is more likely to notice them. He carves out batch processing and mechanical rewrites as the exceptions. Pairs nicely with the post above.

[**Self-hosted software development factory**](https://kudmitry.com/articles/self-hosted-software-development-factory/) (12 minute read)

Dmitry Kudryavtsev moved his agent work off a warm MacBook onto a refurbished Dell OptiPlex Micro running Proxmox, with a VM per project running Claude Code. Services and dev machines live on separate VLANs, so a misbehaving agent can't wander over to the CI/CD management ports. Technitium does DNS and DHCP with per-VM hostnames, a dnsmasq LXC relays DHCP across VLANs, and Forgejo is where he hands work to the agents. Everything is self-hosted with no subscriptions. He admits it's 99% vibe-coded, but the network segmentation thinking is the part worth stealing.

[**Git Beyond the Basics: Worktrees, Cherry-Picks and Signed Commits**](https://hofstede.it/git-beyond-the-basics-worktrees-cherry-picks-and-signed-commits/) (29 minute read)

Most Git tutorials stop at add, commit, push, and one merge conflict. This one picks up from there. It covers rerere, the reflog, fixup commits with autosquash, stacked branches whose refs update automatically during a rebase, range-diff, worktrees for reviewing PRs, and commit signing with OpenPGP smartcards. It's tested against Git 2.56.1 and lists the minimum version for each feature, which is a kindness to anyone on an enterprise distro. One gotcha worth remembering: rewriting history drops signatures unless you tell Git to sign again. Long, but worth bookmarking.

[**ai-driven-dev/framework**](https://github.com/ai-driven-dev/framework) - MIT License - Marketplace Framework AI-Driven Dev : Context Engineering, Plugins, Agents, Skills, Hooks, Templates, SDLC

{{< sponsor >}}
