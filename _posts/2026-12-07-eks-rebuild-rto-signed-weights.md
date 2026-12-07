---
layout: post
title: "Rebuilding an EKS inference platform from nothing in 21 minutes, with signed model weights"
subtitle: "A recovery objective written before any data, a drill that runs every month on kind, and one live session that timed it on AWS. Where the 21 minutes go, and what the measurement does not prove."
date: 2026-12-07
permalink: /2026/12/07/eks-rebuild-rto-signed-weights.html
categories: platform-engineering reliability llm-inference
tags: eks kubernetes disaster-recovery rto argo-cd kyverno sigstore model-signing vllm finops
---
On 7 December 2026 I rebuilt an LLM inference platform on EKS from nothing: no VPC, no cluster, no Argo CD. From the moment the rebuild was dispatched to the first HTTP 200 from the model took **21 min 28 s**. The objective, written two days earlier, was 45 minutes. The model served weights whose signature was checked inside the pod before vLLM loaded them, and two deployments that did not meet the signing policy were refused at admission.

This post is about how the objective was set, how the clock was read, and what one sample can and cannot tell you.

**The envelope first.** The cluster is real (EKS 1.37 in eu-west-1, Terraform, Argo CD, Karpenter, Kyverno), but there are no GPUs on this AWS account: the model is Qwen2.5-0.5B-Instruct on vLLM's CPU image, two replicas. The scenario is the one the decision record covers: the cluster and everything in it are gone, while the region, the Terraform state bucket and the model weights bucket survive. It is one sample, not a distribution.

## Objective first, then a drill, then the live

A recovery time objective that has never been timed is a hope. So the order was:

1. **Write it down before any data.** [ADR 0004](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0004-disaster-recovery.md) lists every piece of state, where it lives and what is lost if it goes. Infrastructure is Terraform in Git, the platform is Argo CD applications pinned by tag and digest, the weights sit in a versioned S3 bucket under the Hub commit they came from. Nothing lives only in the cluster, so there is no etcd backup on purpose: the recovery point for configuration and pinned weights is zero. The objective: **45 minutes** from the decision to rebuild to the first HTTP 200.
2. **Make the path a test.** A drill rebuilds the platform from an empty kind cluster, from Git and the bucket alone, every month and on every release tag. It ran 298 to 310 s in its first three runs ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/dr-rebuild-2026-12-05.md)), and the tag that the live session used, v2.9.1, rebuilt 3 of 3. A drill on kind proves the GitOps half; it says nothing about how long AWS takes to give you a control plane.
3. **Time it once, live, with the hypotheses committed the day before** ([runbook](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/runbooks/live-a031.md)). The live session had a cost ceiling of 2 EUR and a hard limit of two hours, approved before anything was created.

The five hypotheses:

| # | Hypothesis | Result |
|---|---|---|
| H1 | Dispatch to first HTTP 200 within 45 min | Holds: 21 min 28 s |
| H2 | The same, minus the two human waits, within 35 min | Holds: 19 min 49 s |
| H3 | Nobody types a command between the bootstrap and the first 200 | Holds: one command |
| H4 | Both model pods verify the signature against the staging workflow's identity, load with the Hub switched off, no restart | Holds |
| H5 | Two deployments that break the signing policy are refused at admission | Holds: both refused, each with its own message |

## Where the 21 minutes go

| Phase | Time | Share |
|---|---|---|
| Plan, then a human approves the apply | 1 min 22 s | |
| `terraform apply`: VPC, EKS control plane, system node group | 11 min 22 s | 53 % |
| Human gap before the bootstrap | 17 s | |
| Bootstrap: Argo CD, then Kyverno, policies and the operator Healthy | 4 min 36 s | |
| Model: two Karpenter nodes, copy from S3, signature check, vLLM start | 3 min 46 s | |
| First request | 5 s | |

The bootstrap is one script (`scripts/bootstrap-gitops.sh`) that waits for the apply, installs Argo CD, and then only watches: everything else comes from Git. On kind the same script takes 262 to 435 s; on EKS it took 8 min 27 s, because the model phase includes launching two nodes.

The useful number is the 53 %. The next minute saved will not come from the GitOps half, which is already one command: it would come from the EKS control plane. The evidence-backed way to cut that is a warm standby, and that costs money every hour. That is a cost decision, not a code change, so it is written down as one and left for later.

## Signed weights, verified where they load

Container images have had a supply chain story for years. Model weights mostly have not: a pod downloads a few gigabytes from somewhere and trusts them.

Here the weights are signed when they are staged into the bucket, by a GitHub Actions workflow on `main`, with [OpenSSF Model Signing](https://github.com/sigstore/model-transparency) and Sigstore keyless signing. Two checks then guard them:

- **At admission**, a Kyverno policy refuses a model that reads from the bucket without naming a pinned revision, or that names a different signer than the staging workflow. In the live session both refusals came back from the API server with their own messages, and nothing was created.
- **In the pod**, an init container verifies the signature against that workflow identity before vLLM starts, with the Hugging Face Hub switched off. Both replicas printed `Verification succeeded`, exited 0, and loaded with zero log lines naming the Hub.

On kind the same check refused 7 of 7 unsigned, tampered, wrong-signer and offline cases before load, in about 2 s ([evidence](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/model-signature-2026-12-06.md)). The live session added the part kind cannot show: the same verification inside a real rebuild, on the critical path of the recovery time, without pushing it past the objective.

## The finding: a destroy that needed a second run

The rebuild was clean; the teardown was not. The billable resources were gone 47 minutes after the apply started, but `terraform destroy` then waited 20 minutes on a subnet and failed with `DependencyViolation`. The teardown check named the two objects: a network interface left `available` by the VPC CNI for a node that no longer existed, and the cluster security group that EKS creates outside Terraform.

It was the second time in five EKS sessions. Each time it cost about 25 minutes of operator time and a second approval, and nothing in money. Both objects were read, then deleted by hand under the runbook, and the second destroy finished clean. The fix is now in the destroy workflow: once the cluster is gone, it deletes only those two kinds of leftovers in the session's VPC, then lets Terraform finish ([eks #134](https://github.com/MicheleCampi/eks-llm-inference-platform/pull/134)). It takes effect from the next release tag, and the next live session will show whether it holds.

## What this does not prove

- **One sample.** The control plane time varies; a distribution needs more sessions, and each costs money.
- **Not a region loss.** The region, the state bucket and the weights bucket survived. Losing the weights bucket is a separate, slower path (stage the same Hub commit again), outside this objective.
- **Not GPU.** The model is small and runs on CPU. On GPUs, node launch and weight load would take a larger share of the clock.
- **The first 200 goes through a port-forward** to the Service, as in the drill, not through a public load balancer.

## How the work was split

I ran every command, approved the apply and the destroy, and decided when to stop. An AI coding agent wrote the plan, the scripts and the evidence; I reviewed and merged every change before the session. The session's estimated cost is about 0.6 EUR; the billed figure comes from Cost Explorer by the session's cost tag.

The full record, with the clock, the pod states and the admission messages: [live-a031 evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a031-2026-12-07.md).
