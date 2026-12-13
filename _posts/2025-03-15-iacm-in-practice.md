---
layout: post
title: "IaCM in practice"
subtitle: "Managing Terraform like an application, not a folder of scripts"
author: "Christopher Black"
cover-img: /assets/img/iacm-cover.jpg
thumbnail-img: /assets/img/iacm-thumb.jpg
share-img: /assets/img/iacm-cover.jpg
tags: [iacm, terraform, infrastructure-as-code, harness, devops]
---

Terraform is easy to start and hard to run well. The first `terraform apply` feels like magic. The hundredth, with three people on the team, a state file on somebody's laptop, and nobody quite sure what's actually running in the account, feels like a liability.

At Harness I built a handful of small AWS labs to show the alternative. Here's what building them taught me.

## A folder of scripts

Most Terraform starts life the same way: a directory of `.tf` files, a README with the commands to run, and a working assumption that whoever runs them knows what they're doing.

It works until it doesn't. Someone applies from a branch. Someone else changes a security group in the console at 2 a.m. and never tells anyone. Two people apply at once and the state file loses the argument. Nobody reviewed any of it, because there was nothing to review: just a person, a terminal, and their credentials.

None of these are Terraform problems. They're process problems, and we solved them for application code years ago: pull requests, pipelines, approvals, an audit trail. Infrastructure as Code Management (IaCM) is mostly the decision to give Terraform the same treatment.

## Treat it like an application

The shift is simple to say: every infrastructure change takes the same path as code.

1. It starts as a commit.
2. A pipeline runs `terraform plan`, and the plan is the diff someone reviews.
3. Scanners and policies check it before anything touches the account.
4. A human approves it.
5. The pipeline applies it, records who, what and when, and keeps state remote and locked.

Then it keeps watching. Hand-edit a resource in the console and that's drift: a visible gap between what Git says and what's actually running.

The labs below are small on purpose. The ideas are the point.

## Lab one: same code, separate state

The first lab, [aws-iacm-ec2-baseline](https://github.com/aedifex/aws-iacm-ec2-baseline), is a single file: one EC2 instance, one security group, a web server that says hello.

The trick is what happens around it. The same configuration runs in several IaCM workspaces, each with its own state. The instances are identical by design; each one is its own lifecycle that can be planned, applied, scanned and torn down without touching the others.

And it's deliberately wrong in one place:

```hcl
ingress {
  description = "SSH"
  from_port   = 22
  to_port     = 22
  protocol    = "tcp"
  cidr_blocks = ["0.0.0.0/0"] # intentionally insecure for demo
}
```

SSH open to the whole internet, on purpose, so scanners like tfsec and Checkov have something to catch. A guardrail you've never seen fire is a guardrail you don't trust, so the lab hands it a target.

## Lab two: two lifecycles in one repo

The second lab, [aws-iacm-ecs-baseline](https://github.com/aedifex/aws-iacm-ecs-baseline), is where it clicked for me. It runs a small service on ECS Fargate, split in two:

- **`infra/`** is the platform: the ECS cluster, the load balancer, the target group, security groups, the IAM execution role and the container registry. It's applied once and changed rarely.
- **`app/`** is the workload: the task definition and the service. It changes every time the application does.

Same repo, two workspaces, each pointed at its own directory with its own state. The app layer doesn't own the platform. It looks it up:

```hcl
data "aws_ecs_cluster" "main" {
  cluster_name = "hx-ecs-cluster"
}

data "aws_lb" "alb" {
  name = "hx-ecs-alb"
}
```

So shipping a new version of the app can't delete the load balancer or touch the IAM role. The worst a bad app deploy can do is break the app. That's blast radius, managed with nothing fancier than a directory boundary and a separate state file.

## The aha

Infrastructure has a lifecycle, just like code, and different parts of it move at different speeds.

A cluster changes a few times a year; a task definition changes every deploy. Put them in one Terraform root and every deploy is a chance to change the cluster by accident. Split them by how often they change, give each its own state, and each gets exactly as much ceremony as it needs.

It's the same idea I ran into later with Lambda: Terraform builds the house once, and the pipeline handles everything that moves. IaCM is what lets you run both halves through the same review, the same policies and the same audit trail.

## What's next

Both labs are honest about being labs. The open SSH port is intentional. The app layer finds the platform by name instead of reading the infra workspace's outputs, and the container image is pinned rather than injected by CI. Fixing both is the next step.

The lesson holds at any size. Stop running Terraform from a laptop. Plan in a pipeline, review the plan like a pull request, separate what changes often from what doesn't, and let the system tell you when reality drifts from Git.
