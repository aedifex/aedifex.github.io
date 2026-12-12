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

Serverless still needs a delivery pipeline. A walkthrough of the [harness-lambda-cd-pipeline](https://github.com/aedifex/harness-lambda-cd-pipeline) project: Terraform provisions the function once, and a CD pipeline takes over from there, promoting the same ZIP from dev to qa to prod and injecting configuration at deploy time.
