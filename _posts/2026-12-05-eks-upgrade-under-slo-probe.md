---
layout: post
title: "Upgrading EKS 1.36 to 1.37 under an SLO probe: 0 of 350 requests lost, and the 68 seconds nobody measured"
subtitle: "An operator rolling update and an in-place Kubernetes upgrade on a live cluster, with the hypotheses written the day before. The first attempt stopped on two findings; this one fixed both."
date: 2026-12-05
permalink: /2026/12/05/eks-upgrade-under-slo-probe.html
categories: platform-engineering reliability llm-inference
tags: eks kubernetes upgrade karpenter argo-cd kyverno vllm slo game-day finops
---
On 5 December 2026 I upgraded a live EKS cluster serving an LLM from Kubernetes 1.36 to 1.37, in place, while a probe kept sending it requests. Before that, on the same cluster, I rolled the model operator's update under the same probe. Across the four measured windows the probe sent 350 requests: none failed, and p95 latency did not move.

This post is about how that result was obtained, what it does not prove, and the one gap in the measurement.

**The envelope first.** The cluster is real (EKS in eu-west-1, Terraform and Argo CD, Karpenter for the model nodes), but there are no GPUs on this account: the model is Qwen2.5-0.5B-Instruct on vLLM's CPU image, two replicas, one per `m7i-flex.large` node. The traffic is a synthetic probe, not users. What is proven is the platform's behaviour during an upgrade, not GPU capacity.

## Hypotheses before the cluster

The plan was committed the day before, with seven hypotheses and their thresholds ([runbook live-a030](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/runbooks/live-a030.md)). The important ones:

- **H1, H2:** an operator rolling update loses no request, and p95 stays within 1.25 times the steady state.
- **H3:** the operator pod is created after its admission policy, on the digest the policy verified, again after the nodes roll.
- **H4, H5:** the control plane upgrade and the node replacement lose no request; model nodes are replaced one at a time.
- **H7:** every model pod loads its weights from S3, with the Hugging Face Hub switched off.

The session had a budget ceiling of 3 EUR and a hard limit of 3 hours from the apply, with written stop rules for each goal ([evidence, budget line](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a030-2026-12-05.md)).

## The attempt that stopped

This was the second try. The first, A-028 on 4 December, was stopped by its own rule before either goal: neither model replica was Ready 20 minutes after the model was applied ([A-028 evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a028-2026-12-04.md#result)). It left two findings.

**F1, admission order.** The operator's image provenance is verified at admission by a Kyverno policy. In A-028 the operator pod was created 32 seconds *before* that policy existed, so it ran by tag, unverified. The cause was Argo CD's sync waves: they order the *creation* of child Applications, not their health, because Argo CD has no health check for an `Application` unless you add one. The fix adds health checks for `Application` and for the Kyverno policy, moves the operator to a later wave, and adds a CI job that bootstraps the platform from Git on kind and fails if the operator pod comes before the policy. Without the fix, the same job reproduces F1 on kind ([eks #119](https://github.com/MicheleCampi/eks-llm-inference-platform/pull/119)).

**F2, the weight download.** Both replicas stopped at "Loading model from scratch" with idle CPU and a Hugging Face cache that did not grow: an unauthenticated download from the Hub hanging. The fix stores the weights in an S3 bucket in the account at a pinned revision, reads them with the Run:ai Model Streamer over an S3 gateway endpoint, and switches the Hub off (`HF_HUB_OFFLINE=1`), so a pod can only load from the bucket ([eks #120](https://github.com/MicheleCampi/eks-llm-inference-platform/pull/120)).

Stopping on a rule instead of debugging inside a paid window cost about an hour of cluster time, and turned two unknowns into two tested fixes.

## What happened

| Window | Requests | Failed | p95 |
|---|---|---|---|
| S0, steady state | 141 | 0 | 5.80 s |
| R1, operator rolling update | 58 | 0 | 5.79 s |
| U1, control plane to 1.37 | 54 | 0 | 5.59 s |
| D1, node drift to 1.37 | 97 | 0 | 5.71 s |

All seven hypotheses held ([result table](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a030-2026-12-05.md#result)). A request takes about 5.5 s on two CPU cores; the objective is 95 % answered within 8 s.

- **Operator update (R1):** the operator rolled its Deployment one surge at a time (`maxSurge 1`, `maxUnavailable 0`), each surge on a new node from Karpenter. 5 min 18 s for two replicas, p95 1.00 times the steady state.
- **Control plane (U1):** the Terraform plan of the 1.37 release was 0 to add, 2 to change, 0 to destroy: the cluster and the system node group, in place. The EKS upgrade insights for 1.37 were 6 of 6 passing before the apply. The control plane was on 1.37 6 min 45 s after the approval.
- **Node drift (D1):** Karpenter replaced the two model nodes because their AMI no longer matched the cluster version, one at a time as the PodDisruptionBudget requires (replacements created 2 min 26 s apart). About 12 minutes later all four nodes were on v1.37.1 and both replicas Ready ([timeline](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a030-2026-12-05.md#g2-in-place-upgrade-to-137-u1-d1-and-o1)).
- **F1 fixed:** the operator pod was created 36 s *after* the policy, on the verified digest, and again on that digest when it was recreated on a 1.37 node ([H3](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a030-2026-12-05.md#h3-admission-order-f1-fixed)).
- **F2 fixed:** all 6 model pods of the session (2 initial, 2 surges, 2 drift replacements) loaded from `s3://`; the four whose logs were read loaded the weights in 4.3 to 5.2 s, and the initial replicas were Ready about 2 min 45 s after the model was applied. In A-028 they never were.

## The 68 seconds nobody measured

Two numbers in the table are not quite what they look like, and the evidence says so.

The probe runs on the system node group on purpose, so that it does not share the fate of the model nodes it measures. But an in-place upgrade rolls the system node group too. At 18:07 UTC the probe's own pod was evicted, and its replacement started 62 s later: **for 68 seconds no request was sent** ([the gap](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a030-2026-12-05.md#the-probe-gap-in-u1-and-d1-measurement-gap-not-a-pass)). The model replicas were not on that node, and the watch showed two Ready replicas before and after. That is circumstantial. It is reported as a measurement gap, not counted as a pass.

The gap rule in the plan was also wrong: "gaps over 5 s" sat below the probe's own spacing of about 8 s, so it flagged every request. And the only two retried requests of the session were both the *first* request of a new probe pod, most likely the network policy admitting the new client a moment late.

All three are fixed for the next upgrade, at no cloud cost ([eks #124](https://github.com/MicheleCampi/eks-llm-inference-platform/pull/124)): two probe pods on different nodes with a PodDisruptionBudget `minAvailable: 1`, so a drain always leaves one probing; a warm-up that waits for the first connection before counting; and an analysis script that reports any 15 s without a line from either pod as a gap, never as answered. A single probe with `maxUnavailable: 0` was rejected: it would block the managed node group drain and fail the upgrade.

## Cost

The billable window was 1 h 39 min, from the apply job to the end of the destroy, inside the 3-hour limit, and the teardown check printed `TEARDOWN CLEAN` ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a030-2026-12-05.md)). Estimated from list prices, that is about 1.6 USD, roughly 1.4 EUR, against the 3 EUR ceiling. That is an estimate: every resource carries a `Session=A-030` tag, and the billed figure will come from Cost Explorer.

## What this does not prove

- No GPUs, a 0.5B model, synthetic traffic, one region.
- One run of each change. It shows the procedure can lose nothing; it does not give a rate.
- 68 seconds of the upgrade were not measured, and some of the node watch samples were not kept.

## How I work

I designed the experiment, set the hypotheses and stop rules, approved each step and ran every command on the live cluster. An AI agent (Claude) wrote the code, the plan's commands and the evidence, and I reviewed them before merge ([how I work with AI](https://github.com/MicheleCampi/llm-inference-platform/blob/main/docs/how-i-work-with-ai.md)). Everything above can be checked in the [eks-llm-inference-platform](https://github.com/MicheleCampi/eks-llm-inference-platform) repository: the evidence file, the runbook, and the PRs that fixed each finding.
