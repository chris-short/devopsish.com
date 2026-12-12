---
author: Chris Short
date: '2026-12-13'
description: "Someone walked off with HashiCorp's release keys, a neutral Ed25519 key let Sigstore certificates live forever, OpenSSH changes its default key type, and Kueue finally learns to wait for Karpenter."
slug: '339'
title: "DevOps'ish 339: Stolen HashiCorp keys, an immortal Sigstore cert, OpenSSH picks P-384, and more"
---

{{< subscribe >}}

[**Runners, cache, and Docker builders in one place**](https://www.warpbuild.com/start?utm_source=devopsish&utm_medium=newsletter&utm_campaign=h2-2026&utm_content=devopsish-2026-12-13) (SPONSOR)

WarpBuild gives you Linux x64, Linux ARM64, macOS, and Windows runners, a fast cache, and remote Docker builders. Pricing is usage based, with no base fee, platform fee, or seat fee. US and EU regions, SSO, and SOC 2 Type 2 are ready when you need them. Try it with $50 in free credits using code START50.

[**Kueue Now Works with Karpenter: Capacity-Aware Admission with CapacityBuffers**](https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/) (4 minute read)

Quota is a budget, not a node. Before this, Kueue could admit a job with quota for 16 GPUs into a cluster that had zero GPU nodes, and the pods would sit Pending while holding quota everybody else in the queue wanted. Cluster Autoscaler users had ProvisioningRequest for this. Karpenter users had nothing. Kueue v0.21 adds an alpha CapacityBuffer admission check: Kueue asks Karpenter for room, waits until Karpenter says it has it, and only then admits the workload. Set a timeout and Kueue hands the quota back and requeues if the nodes never show. You need Kueue v0.21 and Karpenter v1.14 with feature gates on both sides, and Jigisha Patil is honest about the rough edges, like Karpenter reporting room while new nodes are still booting.

[**Stolen HashiCorp release keys put Terraform and Vault users at risk**](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk) (10 minute read)

On December 5, two HashiCorp bot accounts pushed workflows and Go tests to 12 hashicorp repos that were built to steal CI secrets. Aikido's Oliver Smith says credentials left the CI environments for Vault, Packer, the developer site, and the AWS, Google, Azure, and HCP Terraform providers. The haul reportedly includes release signing keys, Artifactory tokens, a Terraform Registry sync token, GitHub tokens, and a Vercel token for the site that hosts your install commands. Nothing malicious had shipped as of the update, and HashiCorp says it found no evidence the signing key itself left the building, though it did suspend HCP Terraform after finding unauthorized access there. The worry is the next release. Pin versions, commit your .terraform.lock.hcl, pause Renovate and Dependabot for these, and don't trust a valid signature on its own this month.

[**No, not RSA-2048: The small-order Ed25519 bug that made Sigstore certificates last forever**](https://www.chainguard.dev/unchained/no-not-rsa-2048-the-small-order-ed25519-bug-that-made-sigstore-certificates-last-forever) (15 minute read)

Sigstore's Ed25519 key validation was a no-op, with a comment that literally said there was nothing to validate. So the identity point was accepted as a public key, and under that key one fixed 64-byte signature verifies any message. Combine that with timestamps that cover the signature rather than the payload, and a single stolen OIDC token turns into the ability to forge signed blobs, attestations, and OCI images indefinitely. Revoking secrets doesn't help. Chainguard's harness found it during a roughly $700 overnight run aimed at the rattler conda package manager, and the Go, Rust, and Python maintainers shipped fixes the same day it was reported. Upgrade your verifiers (cosign 3.1.6, sigstore-go 1.4.1, and friends) and read GHSA-2j42-fv92-333f.

[**OpenSSH Dropped Ed25519 as Default Key and Upgraded to ECDSA P-384 Curve**](https://cybersecuritynews.com/openssh-ecdsa-p-384-default-key/) (3 minute read)

A December 3 commit to the OpenSSH development branch makes plain ssh-keygen produce an ECDSA P-384 key instead of Ed25519. This follows a December 1 NSA advisory that doesn't list EdDSA among approved algorithms for National Security Systems. To be clear, Ed25519 isn't broken, isn't being removed, and your existing keys are fine. P-384 also does nothing against quantum computers. The real risk is provisioning scripts that call ssh-keygen with no -t flag and quietly start producing a different key type after an upgrade. Pin the key type and move on.

[**Our PRs doubled every 45 days. Here's how code review kept up.**](https://claude.dev/blog/our-prs-doubled-every-45-days/) (13 minute read)

Mohamed Hegazy writes up how Anthropic's Claude Code and app teams went from 3,099 merged changes a week to 38,876 in 23 weeks without the wheels coming off. Some teams had started rubber-stamping each other in Slack, which is the honest part. The fix was a deterministic approvals system that routes each change to one human, two, or none depending on a risk classifier, plus evals built from a year of real incidents and reverts instead of review comments. Reverts per 1,000 changes fell from 4.9 to 1.6 while monthly merges went from about 13,000 to over 100,000. It's a vendor post about its own products, so season accordingly, but the outcome-data approach to "what is safe" is worth borrowing.

[**What's a "software factory" anyway?**](https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory?r=1sqzhv&shareImageVariant=template_none&triedRedirect=true) (13 minute read)

Gergely Orosz traces the phrase back to 1968 and Bob Bemer, then through Hitachi (late projects fell from 74% to 7% in four years, mostly through training) and SDC, whose factory broke on an LAPD system where requirements took two years. Then he lands on 2026: Ralph loops, Gas Town, and Dex Horthy building a "dark factory" that worked for months until nobody could understand the codebase. His take is that most of this is better tooling, not a new idea. The back half is for paid subscribers.

[**Kubernetes Has a New Way to Host AI Agents.**](https://medium.com/google-cloud/kubernetes-has-a-new-way-to-host-ai-agents-5722e0d281e5) (7 minute read)

An agent isn't a web app. It's untrusted code generation as a service, writing scripts and running bash while it works. One sandboxed pod per agent works for ten agents and falls over at scale. This walks through Google's open source Agent Substrate, which decouples agent sessions from pods so each session gets its own gVisor boundary and can hibernate and thaw on its own schedule. The example has an ADK research agent and a coding agent time-sharing a single warm gVisor pod.

[**Post-Quantum Cryptography, Explained**](https://pqc101.com/) (33 minute read)

Dr. Alvaro Cintas, who's worked on PQC for about a decade, wrote the explainer I'd send to anyone who panicked about the lattice news last week. It starts at "what is encryption" and works up through Shor and Grover, harvest now and decrypt later, ML-KEM and ML-DSA, and why the recent structured lattice attack is real math but impractical. There's a Bitcoin section, a glossary, and a sensible migration checklist: inventory your crypto, turn on hybrid key exchange, design for agility.

[**Got PQC?**](https://www.gotpqc.com/) (1 minute read)

A free checker from HAProxy. Give it a domain and it tells you whether it negotiates a post-quantum key exchange and whether its certificate chain is ready for Chrome distrusting ECDSA P-256 in March 2027. It's a sales funnel, sure, but it's also a 10 second answer to a question your security team is about to ask.

[**Welcome Qwen 4: Cutting-edge intelligence on-device**](https://huggingface.co/blog/qwen4) (9 minute read)

Alibaba's Qwen team released Qwen4-35B-A3B under Apache-2.0. It's a multimodal mixture-of-experts model with about 3.8B active parameters per token, a 1M token context window, and text, image, and video input. There are GGUF and MLX quants, reasoning effort levels, and a multi-token prediction drafter that gave a 22% speedup on an Apple M5. Day-zero support in transformers, llama.cpp, vLLM, and SGLang means you can actually run it this weekend instead of waiting for the ecosystem to catch up.

[**boracomet/go-anything**](https://github.com/boracomet/go-anything) - MIT License - Rewrite your app in Go, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript, Python, Rust, Ruby, Java, C, PHP, C#, Kotlin, PowerShell and Swift.

[**fzakaria/tabc**](https://github.com/fzakaria/tabc) - MIT License - An OCI runtime that runs each container in a browser tab. (The runtime behind last week's tabernetes.)

{{< sponsor >}}
