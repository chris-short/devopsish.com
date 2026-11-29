---
author: Chris Short
date: '2026-11-29'
description: "Hackers breach the Air Force's Cloud One, 1Password loses customer data, Kubernetes v1.38 changes cgroup rules, and Allstate goes dark for Thanksgiving."
slug: '337'
title: "DevOps'ish 337: Hackers ground the Air Force's cloud, 1Password popped, K8s 1.38 sneak peek, and more"
---

{{< subscribe >}}

[**See why your GitHub Actions jobs are slow**](https://www.warpbuild.com/start?utm_source=devopsish&utm_medium=newsletter&utm_campaign=h2-2026&utm_content=devopsish-2026-11-29) (SPONSOR)

WarpBuild shows CPU, memory, disk, and network usage for your CI jobs, alongside the runner and workflow logs. It flags jobs that could run faster or cheaper on a different runner size, and you can export the data to your own OpenTelemetry backend. Try it with $50 in free credits using code START50.

[**Google Donates Agent Substrate and gVisor to the CNCF to Secure AI Agents at Scale**](https://www.infoq.com/news/2026/11/google-substrate-gvisor-cncf/) (2 minute read)

Google is handing Agent Substrate and gVisor to the CNCF, and it's open sourcing OpenRL, its reinforcement learning orchestration project, too. Agent Substrate keeps agent session state separate from the compute running it, so an agent can pick back up on a pre-warmed worker without spinning up a fresh Pod. Google claims resumes land in under 500 milliseconds. gVisor is the sandbox piece. Its user-space kernel intercepts syscalls, which matters a lot when the code running is whatever an LLM just made up. Vendor-neutral governance for the isolation layer under AI agents is the right call. I'll be watching to see whether anyone outside Google shows up to maintain it.

[**Kubernetes v1.38 Sneak Peek**](https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/) (6 minute read)

v1.38 is due December 16. The one that'll bite people is the cgroup driver change. The kubelet's cgroupDriver field is deprecated, the container runtime now has to report the driver, and if the kubelet can't get it after retrying, it exits before the node registers. That means the runtime has to be up before the kubelet starts. kubeadm also stops defaulting to systemd. kubectl drops the env vars for opting out of WebSockets. On the happier side, kuberc, Pod-level resources, and DRA partitionable devices all graduate to stable, and there's a new alpha EvictionRequest API. Check your node bootstrap order before the upgrade, not during it.

[**Hackers breach US Air Force flagship Cloud One computing platform**](https://www.reuters.com/world/hackers-breach-us-air-force-flagship-cloud-one-computing-platform-2026-11-27/) (4 minute read)

Reuters, citing three sources, says hackers got into Cloud One, the Air Force's main cloud platform since 2017. It hosts the Cloud-Based Command and Control system that pulls together air defense radar across North America, plus munitions tracking for more than 200 Air Force locations. One source says the attackers used a software vulnerability to reach the control plane. The intrusion turned up during an upgrade, Cyber Command was called in, and app updates on the platform are blocked right as a fresh batch of serious vulnerabilities is being disclosed industry-wide. Nobody knows yet who did it or whether data left. The Air Force told Reuters it "does not comment on the security posture, vulnerabilities or operational status of specific networks and systems."

[**1Password said hackers broke into its internal systems, but customer passwords are safe**](https://techcrunch.com/2026/11/25/1password-said-hackers-broke-into-its-internal-systems-but-customer-passwords-are-safe/) (2 minute read)

On November 19, an attacker got into a 1Password employee's corporate GitHub account and used it to push malicious code to internal servers. They walked off with customer names, login emails, account creation dates, and last login dates. 1Password says vaults were "at no point" accessible and it never holds your account password or secret key anyway, so the zero-knowledge design did its job. Still unanswered: how the employee account got popped, how many customers are affected, and whether they've been told. Expect phishing aimed at 1Password users. The attackers now have a nice clean email list for it.

[**Allstate suffers multiday tech outage ahead of Thanksgiving**](https://techcrunch.com/2026/11/25/allstate-suffers-multi-day-tech-outage-ahead-of-thanksgiving/) (2 minute read)

Allstate's website and mobile app have been down nationwide since Monday morning, right as half the country hit the road for Thanksgiving. Customers can't get to accounts, policies, claims, or bill pay. The company hasn't said what broke or when it'll be fixed, only that some access is restricted for 48 hours. Agents, phone lines, and local offices still work, and nobody loses coverage or gets late fees over missed payments. A multi-day outage with no cause given is the part I'd want a postmortem on.

[**Inside Nvidia, Not Everyone Is Celebrating Jensen Huang's Return**](https://www.wired.com/story/inside-nvidia-not-everyone-is-celebrating-jensen-huangs-return/) (5 minute read)

The latest chapter in the Huang saga. Nvidia's board reinstated him as CEO and a loud faction of employees welcomed him back with chants and hugs. Paresh Dave talked to staffers who weren't cheering. Some saw his exit as a rare shot at changing the "one team" culture, which they describe as tolerating abusive behavior and discouraging anyone who pushes back on leadership. On an internal platform, one employee wrote, "If Jensen comes back, I'm not doing any HR trainings ever again." The board says the independent investigation into whether Huang was a foreign intelligence target will continue. If you've ever worked somewhere with a cult of personality at the top, this piece will feel familiar.

[**AI made open source fun again**](https://ben.balter.com/2026/11/15/ai-made-open-source-fun-again/) (13 minute read)

Ben Balter has maintained the WP Document Revisions WordPress plugin since 2011, and his own commits had pretty much stopped. In 2026, AI agents wrote 478 of the project's 756 commits, all reviewed by him before merge, and the plugin shipped 33 releases. What I like is that he doesn't hide the downside. There were 11 security advisories this year, and four were bugs in agent-written code he merged himself. A maintainer telling the truth about what it actually costs to use these tools is worth more than a dozen vendor case studies.

[**Tech predictions for 2027 and beyond**](https://www.allthingsdistributed.com/2026/11/tech-predictions-for-2027-and-beyond.html) (17 minute read)

Werner Vogels' annual predictions post. This year: brain-inspired chips that store and compute in the same place because energy costs force it, AI agents doing adversarial testing at every stage of development, sovereignty treated as a non-functional requirement you have to prove on every deployment, scientists and agents teaming up on cures, and non-invasive brain interfaces making it into daily life. The sovereignty one is the most useful for operators right now. Data location, key ownership, and model choice are already showing up in procurement checklists.

[**Ladybird is now in alpha**](https://ladybird.org/posts/alpha/) (2 minute read)

Ladybird, the browser running its own engine built from scratch instead of forked, now has an alpha for macOS and Linux. It's a rolling channel with automatic updates. The team is upfront that some sites will break, it'll crash, and there are no security promises yet. It supports WebDriver and the Firefox DevTools protocol, so web developers can start testing against it. A brand-new independent engine in 2026 is a pretty rare thing.

[**Why PostgreSQL Connection Pooling Gets Harder in Kubernetes**](https://cloudnativenow.com/contributed-content/why-postgresql-connection-pooling-gets-harder-in-kubernetes/) (5 minute read)

Michael Chukwube explains how a plain rollout can run PostgreSQL out of connections with zero extra traffic. New pods open their pools while terminating pods are still holding sessions. With a 12-pod example, he shows per-worker pools pushing direct connections past 240, and how every PgBouncer replica stacks on its own backend limits. His advice: confirm your app actually works with transaction pooling, measure waits at each layer, and plan graceful shutdown with staggered reconnects.

[**Why you shouldn't do application-level sharding**](https://planetscale.com/blog/why-you-shouldnt-do-app-level-sharding) (21 minute read)

Since we're already on database pain. Ahmed Darwich follows a made-up marketplace through what happens after app code starts deciding which database each row lives in: resharding, queries with no shard key, hot shards, cross-shard transactions, schema changes, failover, and connection pooling (hi again). He recommends a dedicated sharding layer like Vitess or PlanetScale's Neki for Postgres instead. It's a vendor blog arguing for the vendor's product, so read it that way. To their credit, they say outright that Neki doesn't make cross-shard writes atomic.

[**Tracer-Cloud/opensre**](https://github.com/Tracer-Cloud/opensre) - Apache License 2.0 - The open-source agent for CI/CD reliability.

{{< sponsor >}}
