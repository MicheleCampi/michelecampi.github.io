---
layout: page
title: Inference platform
permalink: /platform/
---

**What it is.** An LLM inference platform on Kubernetes, built from public
repositories: a Rust operator that treats a model's cold start as a
lifecycle state, GKE infrastructure in Terraform delivered through GitOps
with Argo CD and Helm, and the load, SLO and cost tooling that judges both.
Designed, built and verified under simulated production load; the evidence
is in CI and in archived GPU runs.

**What it is not.** It has not served production traffic. The GPU scale
measured is one NVIDIA L4 running Qwen2.5-7B-Instruct in bf16, on vLLM
v0.11.0 and, since 7 December 2026, on the current v0.34.0. Fleets, faults and autoscaling are exercised on multi-node kind,
against a simulator calibrated to that GPU, which states what it does not
reproduce.

## Architecture

    Terraform (GCS backend)                      gke-llm-inference-platform
      VPC + subnet, private Google access
      GKE regional cluster, Workload Identity, least-privilege node SA
        system-pool  e2-standard-2: Argo CD, operator, Alloy
        gpu-pool     g2-standard-4 + 1 L4, 0..1 nodes, flex-start, 4 h cap

    Argo CD (installed once with Helm, then managing itself; sync waves)
      wave -1  argo-cd, external-secrets (GCP Secret Manager, no keys)
      wave  0  monitoring, vllm-coldstart-operator (signed OCI chart, 0.23.0)
      wave  1  alloy  ->  Grafana Cloud: metrics, SLO burn-rate alerts

    vllm-coldstart-operator (Rust, kube-rs)       vllm-coldstart-operator
      VllmService   one model; cold start is a phase, not a timeout
      FleetService  N replicas across nodes; preemption and drain
                    move replicas make-before-break, without cascade
      KEDA (on kind) 1..N on load; 0 -> 1 through the HTTP add-on
        -> vLLM pods on the GPU pool

## Measured

- **Current vLLM on a real L4, live (7 December 2026):** vLLM v0.34.0
  under the operator, hypotheses written first. At the objectives below
  one L4 holds 2 requests a second of 512-in/128-out requests, at 0.76 EUR
  per million output tokens (GPU node price; 0.96 EUR with the whole
  cluster); 821 requests, 0 failed. vLLM's CUDA 13 images need the R580
  driver while GKE's default for the L4 is R535: found and fixed before
  any spend. The operator scaled the GPU pool from zero by itself
  ([evidence](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/evidence/live-a032-2026-12-07.md)).
- **Objectives per GPU class, on one L4:** time to first token at most
  1 s, or 2 s for prompts over 2048 tokens; time per output token at most
  100 ms; 99.5% of requests served
  ([ADR-0020](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0020-time-per-output-token-per-gpu-class.md),
  [ADR-0022](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0022-time-to-first-token-of-long-prompts-per-gpu-class.md)).
- **Capacity of one L4** on a load profile derived from a production
  trace: 0.229 to 0.345 requests a second within those objectives
  (ADR-0022).
- **Cost:** 4.38 to 8.07 EUR per million generated tokens within the
  objectives, at a declared 0.793 EUR/h; 1.16 EUR in overload, where the
  objectives no longer hold
  ([ADR-0025](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0025-the-cost-of-a-run-per-million-generated-tokens.md)).
- **Cold start on GKE:** 20 min 40 s from the Argo CD root application to
  a serving model, of which 18 min 46 s from pod to Ready.
- **Faults under load, in CI on every change:** a node drain and a
  preemption notice cut no stream in flight; the same test cuts 3 of 4
  streams without the fix
  ([ADR-0019](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0019-a-pod-leaves-the-service-before-it-stops-serving.md),
  [ADR-0024](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0024-the-simulator-runs-at-the-speed-of-one-l4.md)).
- **Scale from zero** through the KEDA HTTP add-on: first token at 8.2 s,
  worst wait 10.9 s, on kind
  ([ADR-0015](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0015-a-fleet-woken-from-zero-through-the-http-add-on.md)).
- **Alerting:** burn-rate alerts on the time to first token fired by email
  on real series from the L4
  ([ADR-0021](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0021-burn-rate-alerts-on-the-time-to-first-token.md)).
- **Current vLLM on the L4, live:** vLLM v0.34.0 under the operator holds
  2 req/s of 512-in/128-out requests within the objectives at 0.76 EUR per
  million output tokens, 821 requests, 0 failed
  ([evidence](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/evidence/live-a032-2026-12-07.md)).
- **GPU fault to eviction with no human action, live:** the L4 handed out
  through Dynamic Resource Allocation; an Xid 79 injected into DCGM was
  fenced by a NoExecute DeviceTaintRule, Kubernetes requested the pod's
  eviction at 3 s and the service read Ready=False 1 s later
  ([evidence](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/evidence/live-a033-2026-12-13.md));
  repair took 204 s, 110 s of it a drain a faulty GPU does not need, and
  operator v0.28.0 skips it: on kind the evicted pod is gone in 23-37 s
  instead of 117 s
  ([evidence](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/dra-no-drain-2026-12-15.md)).
- **GPU budget:** 4.42 EUR spent of a 100 EUR ceiling; every run is
  estimated before it starts and reconciled with the bill after.

## Twin on AWS: measured on EKS

The same operator runs on [EKS](https://github.com/MicheleCampi/eks-llm-inference-platform)
(Terraform, Argo CD, Karpenter, Kyverno), CPU only: the AWS account has no GPUs.

- **Zero-downtime upgrades, live:** the operator's rolling update and an
  in-place Kubernetes 1.36 → 1.37 upgrade under an SLO probe, 0 of 350
  requests failed, p95 unchanged; weights load from S3 in about 5 s
  ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a030-2026-12-05.md)).
- **Game day:** three injected failures within SLO, 1 failed request of
  455; the refuted hypothesis became a postmortem and fixes proven in a
  [live re-run](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/gameday-rerun-2026-11-21.md).
- **Prefix-aware routing** with llm-d-router in two zones: time to first
  token p50 from 1.43 s to 0.43 s
  ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a025-2026-11-25.md)).
- **Disaster recovery:** RTO and RPO written first
  ([ADR 0004](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0004-disaster-recovery.md)); a monthly
  drill rebuilds serving from Git and the weights bucket alone, empty
  cluster to first HTTP 200 in 298-310 s on kind
  ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/dr-rebuild-2026-12-05.md)).
- **Supply chain, image to weights:** the operator is admitted only with
  SLSA provenance signed by its own release (Kyverno + Sigstore, 7 of 7
  cases on kind,
  [evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/provenance-2026-11-29.md));
  model weights are signed at staging with OpenSSF Model Signing and
  verified in the pod before vLLM loads them: 7 of 7 unsigned, tampered,
  wrong-signer and offline cases refused before load, on kind
  ([evidence](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/model-signature-2026-12-06.md)).
- **Installable by others:** the operator ships as a signed, attested OCI
  Helm chart on
  [Artifact Hub](https://artifacthub.io/packages/helm/vllm-coldstart-operator/vllm-coldstart-operator);
  its quickstart runs as written in CI, zero to first completion in
  151-291 s, on Kubernetes 1.34-1.37
  ([evidence](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/distribution-2026-12-06.md)).
- **Gateway API, SLO autoscaling and failure behaviour, on kind** with
  simulated model servers: llm-d's scheduler behind Gateway API
  (InferencePool) routes as it does standalone, for +1.0-1.2 ms p50
  ([ADR 0005](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0005-gateway-api-inference-pool.md)); KEDA scales on requests in
  flight per replica, target 2.0 chosen by a rule written first, within
  the error budget at 0.54-0.57x a fixed pool's replica-seconds
  ([ADR 0006](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0006-autoscaling-signals.md)); six failure scenarios traced with
  OpenTelemetry, 17 of 20 pre-registered hypotheses hold
  ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/failure-scenarios-2026-12-17.md)). The refuted one
  that mattered, queue refusals reaching clients as 500 instead of 429,
  was traced to a 10 s gateway timeout and fixed on kind
  ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/epp-callout-timeout-2026-12-18.md),
  [write-up](/2026/12/18/agentgateway-epp-500-instead-of-429.html)); the chart fix is
  proposed upstream, still open.

## Key decisions

1. **Cold start is a state, not a timeout**
   ([ADR-0002](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0002-coldstart-as-first-class-state.md)).
2. **A preemption or a drain moves replicas make-before-break, without
   cascade**
   ([ADR-0005](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0005-spot-preemption-reschedule-without-cascade.md),
   [ADR-0017](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0017-a-cordon-displaces-placements-like-a-preemption-notice.md)).
3. **Objectives per GPU class, with error budgets and burn-rate alerts**
   (ADR-0013, ADR-0020, ADR-0021, ADR-0022).
4. **The CI simulator runs at the speed of one L4, and says what it does
   not prove** (ADR-0024).
5. **Cost is a range tied to a load and its objectives, never one
   number** (ADR-0025).
6. **No secrets in git and no service-account keys:** Workload Identity
   and external-secrets
   ([gke-llm-inference-platform](https://github.com/MicheleCampi/gke-llm-inference-platform#design-decisions)).

## Status

- **Built and verified:** the operator and its CI, the GKE infrastructure
  with GitOps, the EKS twin run live, objectives and alerts, faults under
  load, the calibrated simulator, the cost model, a STRIDE threat model,
  a runbook and a production readiness review
  ([llm-inference-platform](https://github.com/MicheleCampi/llm-inference-platform)),
  SLSA provenance verified at admission, signed model weights, a signed
  chart on Artifact Hub, a disaster-recovery drill timed live on EKS
  ([21 min 28 s](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a031-2026-12-07.md)
  against a 45-minute objective), current vLLM measured on a real L4, and
  a [Go controller](https://github.com/MicheleCampi/model-promotion-bridge)
  that keeps a served model on the revision MLflow promoted, run
  [end to end on kind](https://github.com/MicheleCampi/model-promotion-bridge/blob/main/docs/evidence/e2e-kind-2026-12-07.md) with a real MLflow and signed weights: a
  tampered revision is stopped while the previous one serves.

## Next, in order

1. **One platform definition for GKE and EKS.** The same Argo CD
   applications and Helm values on both clouds, with Terraform per cloud
   behind one contract
   ([eks-llm-inference-platform](https://github.com/MicheleCampi/eks-llm-inference-platform)).
2. **The simulator's tails.** Fit its dispersion to the L4, so CI can
   judge capacity as well as timing (ADR-0024).

## Evidence

- [vllm-coldstart-operator](https://github.com/MicheleCampi/vllm-coldstart-operator):
  38 architecture decision records, CI on multi-node kind.
- [gke-llm-inference-platform](https://github.com/MicheleCampi/gke-llm-inference-platform):
  Terraform, Argo CD applications, CI that validates and plans.
- [inferscope](https://github.com/MicheleCampi/inferscope): measurement
  and cost attribution for inference runs.
