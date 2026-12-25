---
layout: post
title: "Joining Lacework"
subtitle: "From shipping code to securing it"
author: "Christopher Black"
thumbnail-img: /assets/img/lacework-thumb.jpg
share-img: /assets/img/lacework-diagram.png
tags: [lacework, security, cloud-security, career]
---

In March 2021 I joined Lacework and moved from software delivery into cloud security. For years my question had been "does it ship?" Now it was "is it safe?", and from a vendor's side of the table, I was new.

Not entirely new, though. At CircleCI, a lot of my work had been with federal and public-sector customers, where security reviews, compliance requirements and hard questions about who could touch what came before anything shipped. That turned out to be good preparation. I already knew that every pipeline I'd helped build ended somewhere: in a cloud account, running on someone's infrastructure, holding someone's data. I'd just never spent much time on what happened after the deploy.

<figure style="margin:2em 0">
  <a href="/assets/img/lacework-diagram.png"><img src="/assets/img/lacework-diagram.png" style="width:100%" alt="The cloud security problem space in 2021. On the left, a CI/CD pipeline (commit, build, test, deploy) points into the cloud. The cloud provider secures the cloud itself; the customer secures everything in it: posture (misconfigured buckets, open security groups, compliance benchmarks), workloads (hosts and containers, runtime behavior, vulnerabilities), Kubernetes (cluster config, audit logs, container images) and identity (IAM roles, permission sprawl, who can do what). Underneath: four tool categories, a pile of acronyms, and alerts with no shared context."></a>
  <figcaption style="font-size:0.8em;font-style:italic;color:#777;text-align:left;margin-top:0.5em;padding-left:0.8em;border-left:3px solid #ddd">What I walked into. The cloud provider secures the cloud; you secure everything in it, across posture, workloads, Kubernetes and identity, usually with a different tool and a different acronym for each.</figcaption>
</figure>

What I found on the other side was a problem space split four ways. Posture: misconfigured buckets and security groups open to the world. Workloads: what was actually running, and whether it was behaving. Kubernetes, with its own configuration, audit logs and images. And identity: thousands of IAM permissions nobody could fully explain. Each had its own category of tools and its own acronym, and none of them shared context. That fragmentation is what made Lacework's pitch land for me: what if it were all one data problem? More on that soon.
