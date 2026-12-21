---
title: "What is platform engineering? A practical explanation from an HPC engineer"
description: "What platform engineering really means, what a platform team builds, what the research says it delivers, and why HPC clusters were internal platforms long before the term existed."
date: 2026-12-21
topics: ["Platform engineering", "HPC"]
---

As engineering teams grow, every team ends up solving the same infrastructure problems on its own. One team builds its own deployment pipeline. Another runs its own Kubernetes cluster. Someone else writes scripts to create virtual machines. Before long there are five ways of doing the same thing, each with a different level of reliability and security.

Platform engineering is the answer most organisations are reaching for. Gartner predicted that by 2026, 80% of large software engineering organisations would have platform engineering teams, up from 45% in 2022. Here's what it actually is, with the parts most explanations leave out.

## What platform engineering is

The CNCF's platforms white paper defines a platform as "an integrated collection of capabilities defined and presented according to the needs of the platform's users".

In plain words: a platform team takes the things every team needs (compute, storage, networking, pipelines, monitoring, security) and turns them into services other teams can use without being experts in each one.

The point isn't the tools. Team Topologies, the book that shaped much of this thinking, puts it well: the goal of an internal platform is to reduce the cognitive load on the people using it. Or, in Evan Bottcher's words, "make the right thing the easiest thing to do".

## HPC got here first

Here's something I don't see mentioned often. If you've worked in research computing, you've been using an internal platform for years.

Think about what a researcher does on a well-run HPC cluster:

| Platform idea | What it looks like on an HPC cluster |
|---|---|
| Self-service | Write a job script, run `sbatch`, and Slurm finds the resources |
| Golden paths | `module load` gives you a tested compiler, MPI or Python stack |
| Abstraction | Users ask for CPUs, memory and GPUs, not specific machines |
| Guardrails | Partitions, quotas and fair-share stop one user taking everything |
| Shared services | The same home and scratch storage on every node |
| Observability | Job accounting shows what ran, where and for how long |

The researcher never installs a node, configures a network or mounts storage. They describe what they need, and the platform handles the rest. That's exactly what platform engineering aims to give software teams.

The lesson works both ways. HPC teams can learn from modern platform engineering (infrastructure as code, CI, treating the platform as a product), and platform teams can learn from how long HPC has run shared, self-service systems for hundreds of demanding users.

## What a platform team actually builds

There's no fixed list, but most platform teams own some mix of these:

- **Infrastructure provisioning:** virtual machines, networks and storage defined as code, with tools like OpenTofu or Terraform
- **Configuration:** consistent systems built by Ansible or similar, not by hand
- **Container platforms:** Kubernetes or Podman, including networking, storage and scheduling
- **Pipelines:** a standard way to build, test and deploy, in GitHub Actions, GitLab CI or Jenkins
- **Observability:** metrics, logs and alerts with Prometheus, Grafana or similar
- **Security built in:** identity, access control, secrets and policy, so the secure way is the default

Underneath all of it sit Linux, networking and storage. A Kubernetes cluster without solid networking, storage and monitoring isn't a platform. It's a demo.

## Treat it as a product, and keep it thin

Two ideas separate platforms that work from platforms nobody uses.

**Platform as a product.** The platform exists to serve its users, so it should be designed and changed based on what they need, like any other product. That means talking to the teams who use it, watching where they get stuck, and fixing that first.

**The thinnest viable platform.** Team Topologies coined this term: build the smallest set of services that actually helps, and nothing more. If a wiki page with three approved patterns solves the problem, that's your platform. As Allan Kelly put it, developers love building platforms and, without strong product management, will build a bigger one than needed.

## What the research says

Platform engineering is popular, but it isn't free. Google's 2024 DORA report found that people using an internal developer platform had 8% higher individual productivity and 10% higher team performance. The same report found throughput and change stability dropped by 8% and 14%, which the authors called a surprising result.

DORA's advice is to implement platforms carefully, with a focus on developer independence. In practice, a platform should let teams do their work without waiting on the platform team. If every change needs a ticket, you've built a queue, not a platform.

## Platform engineering, DevOps and SRE

These overlap, and real teams often do all three.

- **DevOps** is a culture and set of practices: development and operations work together, automate, and share responsibility for running software.
- **Platform engineering** is a way of scaling those DevOps principles, by delivering one platform that serves the whole organisation.
- **Site reliability engineering (SRE)** focuses on keeping services reliable: availability, incidents, capacity and service-level objectives.

A DevOps team might build a pipeline for its own application. A platform team builds the pipeline service that twenty teams use.

## A small, working example

I built a [platform engineering lab](https://github.com/harunaadoga/platform-engineering-lab) to practise these patterns at a scale anyone can reproduce on one machine. It runs on a single Proxmox server:

- OpenTofu creates six Rocky Linux 9 VMs from a cloud-init template, and `tofu destroy` removes them again
- Ansible configures them: a Slurm cluster, NFS for shared home and scratch, and SSH between nodes
- Nagios monitors every host, with Prometheus and Grafana planned alongside it, because real monitoring migrations are a period of running both, not a single switch-over

The design rules are the same ones a real platform needs: everything as code, monitored from the moment a VM exists, and test environments created and destroyed on demand rather than kept by hand.

## How to get into platform engineering

If you come from Linux or systems administration, you already have the hardest part. I'd learn in this order:

1. **Linux:** services, storage, permissions, networking and troubleshooting. My free [RHCSA labs](https://github.com/harunaadoga/rhcsa-ex200-exam-labs) cover this, with a video for every lab.
2. **Networking:** DNS, routing, firewalls and load balancing.
3. **Virtualisation and cloud:** hypervisors, VMs and cloud networking.
4. **Automation:** Ansible and OpenTofu or Terraform. Stop configuring by hand.
5. **Containers, then Kubernetes:** images, registries, then deployments, services, storage and RBAC.
6. **Pipelines and observability:** build it, monitor it, and fix it when it breaks.

Don't just learn the commands. Build something, break it and rebuild it. That's where the understanding comes from.

The goal of platform engineering isn't to hide infrastructure from developers. It's to make infrastructure easier, safer and more consistent to use.

## Sources

- [CNCF Platforms white paper](https://www.cncf.io/blog/2023/04/11/announcing-a-white-paper-on-platforms-for-cloud-native-computing/)
- [Team Topologies: what is a thinnest viable platform?](https://teamtopologies.com/key-concepts-content/what-is-a-thinnest-viable-platform-tvp)
- [Evan Bottcher: What I talk about when I talk about platforms](https://martinfowler.com/articles/talk-about-platforms.html)
- [DORA: 2024 Accelerate State of DevOps report](https://dora.dev/dora-report-2024)
- [Gartner: the business case for a platform engineering team](https://www.gartner.com/en/articles/making-the-business-case-for-a-dedicated-platform-engineering-team)
