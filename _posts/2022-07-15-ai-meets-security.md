---
layout: post
title: "Where AI meets security"
subtitle: "Security as a data problem"
author: "Christopher Black"
thumbnail-img: /assets/img/ai-security-thumb.jpg
tags: [ai, security, machine-learning, lacework, cloud-security]
---

In the summer of 2022, "AI" in security mostly meant a slide in a pitch deck. At Lacework, the idea underneath the slide was more interesting, and it's one I still think about: security is a data problem.

## The hypothesis

The traditional approach is rules. Write a signature for every bad thing you can imagine, and alert when you see one. It works until an attacker does something nobody imagined, which is exactly what good attackers do. A rulebook can only ever describe the past.

Lacework flipped the question. Instead of asking "is this known to be bad?", ask "has this ever happened here before?"

Collect everything the cloud tells you: audit logs, workload processes and network connections, Kubernetes activity, identities and configuration. Put it in one platform. Build a graph of who normally talks to whom. Learn what normal looks like for *this* environment, and let machine learning surface what doesn't fit. Your API server has talked to the same three services for a year, and at 3 a.m. it opens a connection to a host it has never seen. No rule fired, because nobody wrote that rule. But it has never happened before, and that's enough to look. Lacework called the platform Polygraph.

<figure style="margin:2em 0">
  <a href="/assets/img/ai-security-diagram.png"><img src="/assets/img/ai-security-diagram.png" style="width:100%" alt="Security as a data problem. Left: rules match events against known-bad signatures, and something nobody wrote a rule for passes with no match and no alert. Right: a graph of the services that normally talk to each other, and a dashed red connection from the API to an unknown host, flagged because it has never happened before. Bottom: cloud signals flow into one data platform, then baselines and machine learning, then an alert with context; every new event refines what normal looks like."></a>
  <figcaption style="font-size:0.8em;font-style:italic;color:#777;text-align:left;margin-top:0.5em;padding-left:0.8em;border-left:3px solid #ddd">Rules find what you already know is bad. Data finds what has never happened before. Underneath, one pipeline: signals into a platform, baselines and machine learning, an alert a human can act on.</figcaption>
</figure>

## Was it right?

The hypothesis was right. Look at the industry a few years on: data lakes, security graphs, behavioral baselines and AI are on every vendor's roadmap. Treating security as one data platform instead of a drawer full of point tools is the mainstream view now, not the contrarian one.

Whether the platform delivered on all of it is a different story. Describing the idea is easy; building it is hard. Cloud-scale data is expensive to collect and keep. An anomaly isn't always a threat; sometimes it's just a Tuesday deploy. And spotting something strange is only half the job. If you can't tell a tired human *why* it's strange, it's just another alert in a queue that already has too many.

## Where it led

The idea outlived the product cycle. Model the system, learn what normal looks like, and explain the abnormal in terms a person can act on. It's the same bet I'm making today, in production reliability instead of security. The data changed. The hypothesis didn't.
