---
author: Chris Short
date: '2026-12-27'
description: "kuberc goes stable in Kubernetes v1.38, Microsoft traces Sunday's Azure storage outage to its own security scan, Anthropic rewrites its Claude Code best practices, and Agent Substrate gets a real benchmark."
slug: '341'
title: "DevOps'ish 341: kuberc is stable, Azure's own security scan takes down storage, and more"
---

{{< subscribe >}}

[**Kubernetes v1.38: kubectl user preferences (kuberc) are now stable**](https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/) (4 minute read)

kubectl can't change its defaults without breaking somebody's scripts, so SIG CLI gave each user a file to opt into safer behavior instead. kuberc lives at ~/.kube/kuberc and covers aliases, flag defaults, and a credential plugin policy. Run kubectl kuberc view on v1.38, and it offers to generate a file that turns on server-side apply and interactive delete. The part I'd actually go set today is credentialPluginPolicy. The default is still AllowAll for backward compatibility, which means kubectl will run whatever exec plugin your kubeconfig points at. DenyAll or an Allowlist fixes that.

[**AMD Inference Microservices on Kubernetes with Argo CD**](https://chernand.io/blog/amd-inference-microservices-on-kubernetes-with-argo-cd/) (20 minute read)

Christian Hernandez, an Argo CD maintainer, goes from an empty k3s cluster to gpt-oss-120b on an AMD Instinct MI325X with every layer managed from Git. NFD, the AMD GPU Operator, KServe, and AIM Engine all go in through one app-of-apps. The best lessons are the gotchas. Argo CD hasn't checked the health of Application resources since v1.8, so sync waves won't wait unless you add the check back. AIM Engine also had no health check, so Argo CD said Healthy while the model was still starting. AMD's tuned profile was about 3.2 times faster than plain vLLM for a single user. The cheaper MI300X gave more tokens per dollar.

[**How I 6x'd AI Agent Capacity on the Same 3 Nodes with Agent Substrate**](https://medium.com/google-cloud/how-i-6xd-ai-agent-capacity-on-the-same-3-nodes-with-agent-substrate-cc620c1684d5) (8 minute read)

Last week we covered the Agent Substrate pitch. Karl Weinmeister put numbers on it. He moved a stateful Google ADK agent from one Pod per session to Substrate on three c3-standard-4 nodes, with no changes to the agent code. Plain Kubernetes hit a scheduling wall at 48 sessions. Scale-to-zero wiped in-memory state and took over 10 seconds to wake. Substrate ran 315 sessions with sub-second wakes. The honest bit: below about 65 concurrent sessions, Substrate's control plane and PostgreSQL make it cost more than plain Kubernetes. Above 100, the savings climb fast. He calls it an informal test, and the benchmark repo is there if you want to check his work.

[**Microsoft says its own security scan set off Sunday's Azure storage outage**](https://www.geekwire.com/2026/microsoft-says-its-own-security-scan-set-off-sundays-azure-storage-outage/) (3 minute read)

An internal vulnerability scan hit a dormant bug in the Host Agent that runs on Azure storage servers. The agent crashed, and Azure did what it's designed to do and pulled those servers out of service. The scan itself ended about an hour in. Recovery took most of the day because the reset procedure was new, and tooling and permissions problems slowed automation. More than two dozen Azure services that depend on storage went down, and IndiGo canceled 287 flights Monday. From now on, Microsoft says, security scans roll out in stages like any other change. The permanent fix arrives in April 2027. Your security tooling is part of your change management whether anyone wrote that down or not.

[**Rethinking Claude Code best practices**](https://claude.dev/blog/rethinking-claude-code-best-practices/) (38 minute read)

Lydia Hallie argues that Claude Code best practices moved from the prompt to the setup. The idea: if you aren't approving every step of a session that runs for hours, something else has to steer, approve, and check. She walks through cutting the IMPORTANT and NEVER lines out of CLAUDE.md, letting auto mode approve commands, deny rules for things you can't undo, sandboxing, checks in hooks, CI on every PR, and sessions that start other sessions. The line I keep coming back to: a "never" in CLAUDE.md is still up to the model. If something truly can't break, make it a deny rule, a hook, or a CI check. It's long, but she included prompts you can paste straight into a session.

[**What Building Our Software Factory Taught Us**](https://snyk.io/blog/building-snyk-software-factory-ai-agents/) (10 minute read)

Snyk's Manoj Nair on rebuilding R&D around agents. It's a vendor post, so expect some product talk, but the data is worth a look. Fewer than half of their repos had an AGENTS.md file in August. More than 95% did by September. Merged PRs per engineer per day went from 0.44 to 0.94, and PRs with an AI-signed commit failed the dependency check more often (2.7% against 1.7%). Their takeaway matches Hallie's: the generator can't be the validator. They also hit the same wall everyone hits. Agents wrote PRs faster than humans could review them.

[**Securing Self-Hosted CI Runners With Shirudo**](https://isovalent.com/blog/post/securing-self-hosted-ci-runners-with-shirudo/) (8 minute read)

Prompted by the HashiCorp CI compromise, Isovalent shows how Shirudo, an open source eBPF-based Linux security platform, locks down a self-hosted GitLab runner at the kernel level. With a signed shield loaded, the demo pipeline can't send data out, read the labeled secret file, connect to the journal socket, or snoop on other processes' environment variables. Checkout and the build still finish fine. They say plainly that sandboxing doesn't replace keeping release signing keys out of CI jobs in the first place. It just limits the damage when something slips through.

[**Concurrency in the Linux IP stack using RSS and IP fragmentation**](https://projectzero.google/2026/12/linux-ip-concurrency.html) (6 minute read)

Jann Horn shows another way to hit the recent Linux TCP race (CVE-2026-98432), and it doesn't need Multipath TCP. NICs using Receive-Side Scaling hash fragmented IP packets only on IP addresses, so fragments of a TCP connection can land on a different CPU core than its normal packets. This mixes the two, and two cores end up processing one connection at a time. He triggered a KASAN use-after-free against sshd with a widened race window. The point of the post is to make people treat this kind of concurrency as reachable when they rate the severity of these bugs. If "we don't use MPTCP" was your reason to put off patching, it isn't anymore.

[**rammux: Why We Wrote Our Own TCP Multiplexer**](https://metalbear.com/blog/rammux/) (18 minute read)

mirrord pushes every flow of a session over one TCP connection through the Kubernetes API server, the same path kubectl port-forward uses, so QUIC wasn't an option. MetalBear wanted fairness, isolation from slow readers, and a hard memory cap, and couldn't find a multiplexer with all three. Michał Smolarek's history of multiplexing (one shared buffer, fixed windows, adaptive windows) is the best part, and it explains why HTTP/2 stalls the way it does. Between two Google Cloud regions under the same memory limit, rammux moved 4.7 GiB against 2.2 GiB for hyper's HTTP/2 and 2.7 GiB for yamux. It's MIT-licensed and on crates.io.

[**Go vs Rust: What happens under the hood**](https://planetscale.com/blog/go-vs-rust) (15 minute read)

Ahmed Darwich at PlanetScale covers what Go and Rust share (native code, static types) and where they split: garbage collection versus ownership, and goroutines versus async and threads. He doesn't pick a winner. Rust for tight p99 latency, small RAM budgets, or embedding in something like Postgres. Go for network services, APIs, CLIs, and proxies. PlanetScale uses both. As a Go person, I'll admit the data race section stings a little. Go will happily compile one for you, and it's on you to catch it with -race.

[**Rune 1.4 and Tailscale: workspaces and tsnet for remote development**](https://tailscale.com/blog/rune-remote-workspace-tsnet) (3 minute read)

Rune is an open source editor and coding agent written in Go that looks like a terminal multiplexer. Version 1.4 opens tailscale:// workspaces on any machine in your tailnet with no SSH server or shared accounts. Laptops go through the local Tailscale client's LocalAPI, and headless build boxes embed tsnet. A small detail I like: Rune reads its auth key from RUNE_TS_AUTHKEY and clears TS_AUTHKEY from its environment so tsnet can't grab a key meant for another process. Access comes from tailnet policy grants, and removing a grant removes access within 10 seconds, even with a workspace open.

[**ClickHouse/loom**](https://github.com/ClickHouse/loom) - Apache License 2.0 - The context plane for coding agents: memory, code and docs linked on one self-hosted server. Lessons follow your code and get flagged when it changes.

[**goccy/go-linux**](https://github.com/goccy/go-linux) - MIT License - A Linux machine inside a Go process: a real Linux kernel translated to Go that runs Linux programs and OCI container images, with no daemon, root, hypervisor or cgo.

{{< sponsor >}}
