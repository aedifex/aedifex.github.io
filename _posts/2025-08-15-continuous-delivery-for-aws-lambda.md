---
layout: post
title: "Continuous delivery for AWS Lambda"
subtitle: "Provision once with Terraform, deploy with a pipeline"
author: "Christopher Black"
cover-img: /assets/img/lambda-cover.jpg
share-img: /assets/img/lambda-cover.jpg
thumbnail-img: /assets/img/lambda-thumb.jpg
tags: [aws, lambda, serverless, continuous-delivery, terraform, harness]
---

I have built pipelines for containers, for virtual machines, for Kubernetes clusters held together with YAML and good intentions. Lambda never seemed to need one. You zip a file, you upload it, you're done. What is there to deliver?

Then I actually built one, and it changed how I think about what a deployment is.

## The lab

The project is deliberately small: [harness-lambda-cd-pipeline](https://github.com/aedifex/harness-lambda-cd-pipeline). One Python function behind a public URL. Ask it who it is, and it tells you: its version, its environment, whether you caught it on a cold start.

```json
{
  "message": "hello from lambda",
  "version": "32",
  "environment": "dev",
  "status": "ok"
}
```

That's the whole application. The interesting part is everything around it.

<figure style="margin:2em 0">
  <a href="/assets/img/lambda-architecture.png"><img src="/assets/img/lambda-architecture.png" style="width:100%" alt="Harness Lambda CD pipeline: lambda_function.py is built into a versioned ZIP, published to an S3 bucket, and deployed by a CD pipeline to an AWS Lambda function whose infrastructure Terraform provisioned. The same immutable ZIP is promoted from dev to qa to prod, with configuration such as VERSION injected at deploy time."></a>
  <figcaption style="font-size:0.8em;font-style:italic;color:#777;text-align:left;margin-top:0.5em;padding-left:0.8em;border-left:3px solid #ddd">The whole flow. Build a ZIP once, park it in S3, and let the pipeline carry it from dev to qa to prod. The ZIP never changes; only the configuration around it does.</figcaption>
</figure>

## Terraform builds the house, the pipeline moves in

The first decision was who owns what.

Terraform runs once. It creates the function, its IAM role, and a Function URL, and it bootstraps everything with a placeholder ZIP. Then it gets out of the way. Terraform owns the *shape* of the infrastructure: the things that rarely change and shouldn't change by accident.

The pipeline owns everything that moves: the code and the configuration. Every deploy after that first `terraform apply` goes through it.

That split sounds obvious written down. In practice, most of the Lambda setups I've seen blur it. The same Terraform that creates the function also ships the code, so every code change is an infrastructure change, and every infrastructure change is a chance to redeploy code you didn't mean to.

## One ZIP, three environments

CI builds `lambda_function.py` into a ZIP, versions it, and publishes it to S3. That ZIP is the artifact, and from that moment it is immutable.

Dev gets that ZIP. If it holds up, qa gets *the same* ZIP. Then prod gets *the same* ZIP. Not a rebuild from the same commit. Not "basically the same." The same bytes.

This is the part that matters when something goes wrong. What's running in prod is exactly what passed in qa, so the question "did it work in qa?" actually means something. And a rollback isn't a rebuild: it's redeploying a ZIP you already trust.

## The aha: the code doesn't know what version it is

Here's where it clicked.

If the artifact can never change, how does the function know it's version 32? How does it know it's in prod and not dev?

It doesn't. It asks.

```python
"version":     os.environ.get("VERSION", "unknown"),
"environment": os.environ.get("ENVIRONMENT", "dev"),
```

The answer lives outside the code, in a function definition kept in Git next to it:

```yaml
functionName: lambda_lab_function
handler: lambda_function.lambda_handler
runtime: python3.11

environment:
  variables:
    VERSION: <+pipeline.sequenceId>
    ENVIRONMENT: dev
```

That `<+pipeline.sequenceId>` is not a value. It's a question the pipeline answers at deploy time: which run is this? Run 32 deploys, and the function wakes up as version 32. Promote the same ZIP to qa, and the environment changes with it. The code never moved. The configuration around it did.

My old instinct would have been to stamp the version into the source during CI: sed a string into a file, rebuild, ship. That works right up until you realise you've built a different artifact for every environment, and "tested in qa" no longer means "running in prod."

Code is immutable. Configuration is applied at deploy time. Once you see it, you can't unsee it, and it's not a serverless idea at all. It's the same principle behind every container that reads its settings from the environment instead of having them baked in. Lambda just makes it impossible to ignore, because the function is so small there's nowhere else for the difference to hide.

## Proof

Hit the Function URL and you get the JSON above. Open it in a browser and the function notices, and renders a small status card instead: the version in big type, the environment, a cold-start badge if you caught it waking up.

Deploy again and the version number climbs. Promote to qa and the environment changes. The ZIP's hash never does. That's the whole point, and it's satisfying to watch.

## What's next

It's a lab, so it keeps growing: structured logging, real dependencies, a containerised Lambda built on a minimal base image, and canary releases so a new version takes a slice of traffic before it takes all of it.

But the lesson is already there. Build once. Configure at deploy time. Let the pipeline decide what the code is allowed to know about where it's running.
