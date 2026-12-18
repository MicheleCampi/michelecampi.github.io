---
layout: post
title: "Why llm-d behind agentgateway returned 500 instead of 429"
subtitle: "A failure scenario that refused the wrong way, a timeout that belonged to neither component alone, and the smallest reproduction that separated them. What it proves, on kind and simulated model servers, and what is still open upstream."
date: 2026-12-18
permalink: /2026/12/18/agentgateway-epp-500-instead-of-429.html
categories: platform-engineering reliability llm-inference
tags: kubernetes gateway-api inference-extension llm-d agentgateway ext-proc flow-control backpressure kind
---
When an inference platform is full, the answer it gives a client matters as much as the fact that it says no. A **429** tells a well-behaved client to back off and retry later. A **500** tells it something broke. In a failure-scenario run on 17 December, every request my platform was supposed to refuse with 429 came back as 500 instead: **1336 out of 1336** in each of two jobs, each after exactly 10.00 s.

This post is about how that turned out to be a timeout owned by neither component on its own, how a reproduction with no Kubernetes at all pinned it down, and the fix proposed upstream.

**The envelope first.** Everything here ran on kind, on GitHub-hosted runners with 4 CPUs, with [llm-d-inference-sim](https://github.com/llm-d/llm-d-inference-sim) standing in for vLLM. No GPU, no cloud bill. The mechanism is in the gateway and the router, not in the model server, which is why a simulator is enough for it; it says nothing about latency on real hardware.

## The symptom

The stack: Gateway API with [agentgateway](https://github.com/agentgateway/agentgateway) v1.8.1 as the gateway, an InferencePool, and the [llm-d-router](https://github.com/llm-d/llm-d-router) v1.1.0 endpoint picker (EPP), which agentgateway calls over ext_proc for every request to choose a model server.

The scenario (S2 in the [failure-scenarios evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/failure-scenarios-2026-12-17.md)) pushes 12 times the measured capacity at four replicas, in two arms:

- **default** admission: the EPP refuses low-priority (batch) traffic when the pool is saturated. 768 and 774 batch requests got **429 within milliseconds**, with a header naming the reason.
- **guardrail**, with the EPP's flow control: batch requests wait in a queue with a 10 s TTL, and are refused with 429 if the TTL expires. Instead, every refused batch request reached the client as **HTTP 500 "external processing failed" after 10.00 s**. The EPP logged its own refusal for 0 or 1 of them.

The hypothesis that every non-200 would be a 429 was written down before the run and was refuted. The TTL and the time to the 500 were both 10 s, so the run could not tell "the EPP's TTL path breaks" from "something on the gateway side gives up at 10 s". The decision record that came out of that day, [ADR 0007](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0007-declared-failure-behaviour.md), says so plainly: flow control is not adopted behind agentgateway until this finding, F1, is explained.

## The cause, across three code bases

Reading the code path gave one candidate, which then had to survive a test:

1. **agentgateway** gives every call to a policy backend that has no timeout of its own a fallback `BackendRequestTimeout` of **10 s**, until the callee sends its first gRPC response headers ([`httpproxy.rs`](https://github.com/agentgateway/agentgateway/blob/v1.8.1/crates/agentgateway/src/proxy/httpproxy.rs#L5583-L5592), the same on `main`). The ext_proc stream to the EPP is one of those calls.
2. **The EPP** sends nothing on that stream while a request waits in its queue. It has nothing to say yet: it answers when it dispatches the request, or with 429 when the TTL expires.
3. So at 10 s agentgateway gives up, logs `failed to initialize extproc client: ... upstream call timeout` ([`ext_proc.rs`](https://github.com/agentgateway/agentgateway/blob/v1.8.1/crates/agentgateway/src/http/ext_proc.rs#L526-L532)), and returns 500. The EPP sees a cancelled stream context, and its error path returns without logging ([`server.go`](https://github.com/llm-d/llm-d-router/blob/4d00456eebad432b7c98832f5d5b40872a83dc25/pkg/epp/handlers/server.go#L1347-L1351)). That is why the EPP's log was nearly empty.

Each piece is reasonable alone. A gateway should bound calls to its policy services; a router that holds requests in a queue has nothing to send until it decides. Together, any queue wait longer than 10 s becomes a 500, **whatever the TTL is**. Our TTL happened to be 10 s, which made the cause look like the TTL.

This was already known to agentgateway: [agentgateway #4146](https://github.com/agentgateway/agentgateway/issues/4146) reported the same limit for the endpoint picker, and [#4157](https://github.com/agentgateway/agentgateway/pull/4157) (in v1.8.0) made the EPP Service a valid target for an `AgentgatewayPolicy` with `backend.http.requestTimeout`. The fix exists; what was missing is someone setting it.

## Separating the two with a pre-registered test

The test that separates the TTL from the gateway timeout is simple: change the TTL, and add or remove the policy. The four hypotheses were committed before any run ([protocol](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/experiments/epp-callout-timeout/README.md)). One model server replica, the EPP's concurrency limit at 1, and a burst of 8 requests of about 7 s each, so the k-th request waits about 7 × k seconds.

| # | Setup | Expected | Run 1 | Run 2 | Verdict |
|---|---|---|---|---|---|
| H1 | TTL 30 s, no policy | every wait over 10 s is 500 at 10 s, no 429 | 2 × 200, 6 × 500 at 10.00 s | same | holds |
| H2 | TTL 30 s, policy `requestTimeout: 300s` | no 500; the rest 429 at 30 s | 5 × 200, 3 × 429 at 30.1-30.2 s | 5 × 200, 3 × 429 at 30.7-30.8 s | holds |
| H3 | TTL 5 s, no policy | 429 at 5 ± 0.5 s, no 500 | 7 × 429 at 5.05-6.00 s | 7 × 429 at 5.41-5.71 s | refuted, on timing only |
| H4 | policy on, EPP scaled to 0 | 4/4 × 200 (FailOpen still works) | 4/4 | 4/4 | holds |

Two runs, on an Intel and an AMD runner ([50374095415](https://github.com/MicheleCampi/eks-llm-inference-platform/actions/runs/50374095415), [50376106392](https://github.com/MicheleCampi/eks-llm-inference-platform/actions/runs/50376106392)); full numbers in the [evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/epp-callout-timeout-2026-12-18.md).

H3 is worth a sentence because it is refuted. The mechanism held (every refusal was the EPP's own 429, none a 500), but the 429s left up to 1.0 s late, and the whole burst left together: the EPP expires queued requests in sweeps, not at each request's own deadline. That is not a defect, since a TTL is a budget and not a promise to the client, but it means a TTL needs about a second of slack. I kept the verdict as refuted rather than widen the margin after the fact.

## The same thing without Kubernetes

A kind cluster has many moving parts, so the last check removed all of them. A [local reproduction](https://github.com/MicheleCampi/eks-llm-inference-platform/tree/main/experiments/epp-callout-timeout/local) runs agentgateway v1.8.1, built from source, in front of a fake endpoint picker, a Go program under 70 lines, that reads the request and answers 429 after a fixed delay:

- delay 3 s and 9 s: the client gets the **429** at 3.0 and 9.0 s;
- delay 10 s and 12 s: the client gets **500 at 10.0 s**, and the fake picker sees its stream cancelled at 10.0 s;
- the same binary, with a `requestTimeout: 60s` on the picker's backend: **429 at 12.0 s**.

At that point the cause is no longer a reading of the code: it is reproducible with two processes and no cluster.

## The fix, here and upstream

On this platform the fix is [one manifest](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/experiments/epp-callout-timeout/manifests/epp-request-timeout.yaml): an `AgentgatewayPolicy` targeting the EPP Service, with `backend.http.requestTimeout: 300s`, the same as the route's own request timeout, so the EPP's wait never outlives the request. ADR 0007's decision stands for another reason (with flow control, interactive traffic still missed the SLO at 3× capacity), but it now carries the condition: flow control behind agentgateway needs this policy, set above the longest TTL ([eks #159](https://github.com/MicheleCampi/eks-llm-inference-platform/pull/159)).

Upstream, the gap is in the `llm-d-router-gateway` Helm chart. For GKE it already sets the same limit (`provider.gke.backendTimeoutSec`, documented as "raise it above the longest time EPP can hold a request in its flow-control queue"); for agentgateway it renders nothing, while llm-d's own guides combine agentgateway with queue TTLs up to 9000 s. I opened [llm-d-router #5538](https://github.com/llm-d/llm-d-router/issues/5538), with the reproduction and a permalink for each claim, and [PR #5539](https://github.com/llm-d/llm-d-router/pull/5539), which renders that policy when `provider.name=agentgateway`, with a new value `provider.agentgateway.endpointPickerTimeout` defaulting to 300 s like the GKE one. **Both are open and unreviewed at the time of writing**; the maintainers may well prefer a different shape.

## What this does not prove

- **kind and a simulator.** The mechanism is a timeout between two processes, so it does not depend on GPUs, but no number here is a latency you would see in production.
- **Two runs per hypothesis.** Enough to separate two explanations that predict different status codes; not a distribution of timings.
- **Not the standalone chart.** llm-d-router's standalone deployment names the EPP inline in agentgateway's config and has the same limit; the issue lists it as out of scope.
- **Not merged.** The upstream change is a proposal until a maintainer says otherwise.

## How the work was split

I designed the failure scenarios, decided which hypotheses to pre-register, read the results, decided to publish the issue and the PR, and ran the upstream checks before pushing. An AI coding agent traced the code path across the three repositories, wrote the reproduction, the chart change and the drafts; I reviewed every change and the upstream texts, and answer for them. The cloud cost was zero.

The lesson I keep is about the coincidence: a TTL of 10 s and a hidden timeout of 10 s made a gateway limit look like a router bug. Changing one number at a time, and writing down what each change should do before running it, is what took it apart.
