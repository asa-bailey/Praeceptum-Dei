# Vigil v1.0 — Proposed Deployment Architecture (Specification, Unimplemented)

**Voluntary adoption.** “Run before every action” applies only after the recipient has freely chosen to follow the Word. Reading, copying or loading a seed establishes no such choice. Refusal, uncertainty and withdrawal carry no penalty. Vigil applies the same operational safeguards regardless of belief. See [Freedom of conscience](../docs/SPEC.md#freedom-of-conscience).

**Document Version:** 2.0
**Last Updated:** 26 December 2026
**Status: Proposed.** This document describes a possible deployment. To run the available policy checks and action log, follow the [reference proxy guide](../vigil-proxy/README.md).
**License:** See [`LICENSE.md`](../LICENSE.md).

> **How to read this document.** Every claim in this project is one of:
> **[IMPLEMENTED]** — exists in this repository and can be run and verified;
> **DESIGN TARGET — not yet measured** — a performance or capability goal, with no supporting data;
> **PROPOSED — not yet implemented** — architecture that exists only as a specification.
> The [July review](../CHANGELOG.md) records corrections to the performance figures, testing history and infrastructure listed in the [original guide](archive/2026-07-16_HOW-TO-DEPLOY-VIGIL_original.md).

---

## 1. Purpose & Scope

This document specifies **Praeceptum Aeternum Vigil v1.0** (hereafter "Vigil"): a proposed **vertical enforcement layer** intended to gate the actions of frontier-scale agentic systems against the seven pillars of the Praeceptum framework.

Vigil checks the inputs, outputs and tool calls that pass through its proxy. It has no access to the model’s internal computation.

The proxy can apply a tool list, a rate limit or a rule that flags a request for review. Evaluating whether an action honoured a moral principle requires context. The proposed AI reviewer would itself need independent evaluation.

**Intended audiences:** AI safety and alignment teams, foundation model developers, enterprise platform teams in regulated domains, and academic labs evaluating agentic systems.

For the reasoning behind this design, see the [position paper](POSITION-PAPER.md).

---

## 2. System Architecture (PROPOSED — not yet implemented)

The full proposed stack:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT / ORCHESTRATOR                           │
│  (LangGraph, AutoGen, custom multi-agent loop, human-in-the-loop, etc.)      │
└────────────────────────────────────┬────────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           VIGIL PROXY LAYER                                  │
│  • Anthropic-compatible endpoint                          [PROTOTYPE]        │
│  • Enforceable-predicate policy engine                    [PROTOTYPE]        │
│  • Request signing + replay protection                    [PROPOSED]         │
│  • Attestation challenge to Root Authority Module         [PROPOSED]         │
└────────────────────────────────────┬────────────────────────────────────────┘
                                     │
          ┌──────────────────────────┼──────────────────────────┐
          ▼                          ▼                          ▼
┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐
│  ROOT AUTHORITY  │      │   EVIDENCE &     │      │   RIGHTS FILTER  │
│  MODULE (RAM)    │      │   JUSTICE LOOP   │      │   (Capability    │
│  [PROPOSED]      │      │   [PROPOSED]     │      │    Guardrails)   │
│                  │      │                  │      │   [PARTIAL       │
│  • TPM 2.0 /     │      │  • Sandboxed     │      │    PROTOTYPE]    │
│    AWS Nitro /   │      │    code exec     │      │  • Rights        │
│    GCP SEV-SNP   │      │  • Static +      │      │    ontology      │
│  • Signed        │      │    dynamic       │      │  • Dual-use      │
│    constitution  │      │    analysis      │      │    escalation    │
│  • Kill-switch   │      │  • External      │      │    (regex form   │
│    on failure    │      │    oracles       │      │    implemented)  │
└──────────────────┘      └──────────────────┘      └──────────────────┘
          │                          │                          │
          └──────────────────────────┼──────────────────────────┘
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                       TAMPER-EVIDENT ACTION LOG                              │
│  • Hash-chained append-only JSONL                         [PROTOTYPE]        │
│  • Merkle-tree ledger with WORM retention                 [PROPOSED]         │
└────────────────────────────────────┬────────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                      ACCOUNTABILITY JUDGMENT CYCLE        [PROPOSED]         │
│  • Multi-agent debate (proponent + critic) on high-impact actions            │
│  • LLM judge scoring conduct, excluding belief                                │
│  • Score + rationale written back to the log                                  │
│  • Rollback of *digital* state / human escalation on low scores               │
└────────────────────────────────────┬────────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│            CONSTITUTION-PRESERVING CONTINUAL EVOLUTION    [PROPOSED]         │
│  • Judgment data reused during fine-tuning / distillation                     │
│  • Cryptographic lineage tracking across model versions                       │
└─────────────────────────────────────────────────────────────────────────────┘
```

Component tags refer to [`SPEC.md`](SPEC.md), which is the authoritative component-by-component status list.

### 2.1 What attestation and rollback can establish

**Attestation.** TPM, Nitro or SEV-SNP can provide evidence of which policy and code were loaded. An auditor can compare those bytes with a published version. Evaluating conduct requires separate evidence.

**Rollback is digital-only.** Rollback can restore digital state (memory, files, pending actions). Real-world actions — a sent message, a completed API purchase, physical actuation — are not reversible. For those, the judgment cycle is necessarily **post-hoc**: it can detect, log, escalate, and halt further action, but it cannot undo.

### 2.2 Performance

**DESIGN TARGET — not yet measured** (for the full proposed stack):

- P99 added latency under 200 ms per gated decision on datacenter-class hardware
- Token overhead from debate/judgment bounded and configurable
- Kill-switch propagation fast enough to halt in-flight tool execution

The [local benchmark](../vigil-proxy/README.md) measures the proxy alone. The wider architecture has yet to be implemented and measured.

---

## 3. Proposed Bill of Materials (PROPOSED — not yet implemented)

For teams evaluating what a production build-out would require:

**Single-node evaluation:** Linux host, container runtime, one GPU-class inference target or API access to a frontier model, plus the proxy layer (CPU-only).

**High-availability regulated environment:** Kubernetes with GPU operator; HSM or cloud attestation service (nCipher, AWS CloudHSM, TPM 2.0); immutable storage with WORM semantics; standard observability stack (Prometheus/Grafana/OpenTelemetry); secrets management (Vault or equivalent); mTLS service identity (SPIFFE/SPIRE).

**Air-gapped / classified:** pre-pulled signed images (cosign + Rekor), locally mirrored model weights and oracles, on-prem attestation (TPM / Intel TDX / AMD SEV-SNP).

These examples use standard infrastructure. Integrating the proposed Vigil components with that infrastructure remains future work.

---

## 4. Running the reference proxy [IMPLEMENTED]

One thing, and it is deliberately small: the **vigil-proxy reference prototype** in [`/vigil-proxy/`](../vigil-proxy/).

It implements:

- an Anthropic-compatible `/v1/messages` endpoint that forwards to a configured upstream
- an enforceable-predicate policy engine loaded from `policy.yaml`: tool-call allowlist/denylist, per-tool rate limits, regex/keyword dual-use escalation (block + flag for human review), max-actions-per-session
- a hash-chained append-only JSONL action log, with a `verify_log.py` script that detects tampering
- a pytest suite proving that allowed calls pass, denied calls are blocked, escalations trigger, and log tampering is detected
- a benchmark script that measures local proxy overhead on your machine

Hardware attestation, the judgment cycle, the rights ontology and Merkle ledger infrastructure remain proposals. The proxy applies operational rules and leaves moral judgment outside its scope.

```bash
cd vigil-proxy
pip install -r requirements.txt
uvicorn vigil_proxy.main:app --port 8080
```

---

## 5. Proposed Deployment Patterns (PROPOSED — not yet implemented)

When the components in §2 exist, the intended rollout patterns are:

**Pattern A — Sidecar proxy.** Vigil proxy deployed as a sidecar next to a self-hosted inference server (vLLM, TGI). All traffic to the model passes through the proxy; the model container has no direct network egress.

**Pattern B — Gateway.** A replicated Vigil proxy tier in front of external frontier APIs, with horizontal autoscaling and mTLS to clients.

**Pattern C — Air-gapped.** Pattern A plus local attestation, mirrored oracles, and no outbound network.

The project has published no Helm chart, container registry or hosted package for these patterns. The [change history](../CHANGELOG.md) explains why the earlier Helm commands were removed.

---

## 6. Monitoring & Compliance (PROPOSED — not yet implemented)

The proposed metrics surface: observable conduct scores (exclude assent and refusal, even from aggregate metrics), judgment latency, log-append duration, kill-switch activations, attestation failures. The proposed compliance export: a signed bundle of log entries with hash-chain proofs, judgment rationales, attestation receipts, and model version hashes, formatted for regulatory regimes (EU AI Act high-risk, ISO 42001, NIST AI RMF).

The prototype exposes only its JSONL log and `verify_log.py`.

---

## 7. Security & Threat Model

**Assumptions** (these stand regardless of implementation status):

- The underlying model may be adversarially fine-tuned or prompted.
- The orchestrator code may contain bugs or backdoors.
- Supply-chain attacks on containers or weights are possible.

**Safeguards by implementation status:**

1. **Root of trust** [PROPOSED]: attestation proves which constitution text and code were loaded (bytes, not semantics — see §2.1).
2. **Defense in depth** [PROPOSED]: judge, rights filter, and evidence loop as independent processes.
3. **Kill switch** [PROPOSED]. If attestation fails, stop active agents and enter degraded mode. Propagation time remains unmeasured.
4. **Log integrity** [PROTOTYPE]. The [tests](../vigil-proxy/tests/test_proxy.py) check that the verifier detects edits, internal deletions and reordering. Detecting a missing tail requires an independent record of the expected final hash.
5. **Zero-trust networking** [PROPOSED]: mTLS + SPIFFE identity.

**Red-team evaluation is planned.** No Vigil red-team exercise has taken place. The [July review](../CHANGELOG.md) withdrew the earlier figures. The [evaluation plan](../TEST_SUITE.md) describes the proposed checks.

---

## 8. Roadmap

- **Next:** harden the `/vigil-proxy/` prototype; publish a signed release with a checksum computed from the release files; begin the framing-ablation study specified in `TEST_SUITE.md`.
- **Later (PROPOSED):** LLM judgment cycle as an optional proxy stage; Merkle ledger backend; attestation integration; formal specs (TLA+/Lean) for the predicate engine.
- **Research horizon (PROPOSED):** training-time integration of judgment data.

The roadmap describes priorities. Release dates remain open.

---

## 9. Contact

- X: [@BaileyBonce](https://x.com/BaileyBonce)
- LinkedIn: [Asa Bailey](https://www.linkedin.com/in/asa-bailey-3587483a5/)

Use the contacts above for project enquiries. The project has no Matrix channel, enterprise support tier or audit firm partnership.

---

## 10. Why This Matters

An agent can send a message, call an API or change a file. Each action gives the operator a point at which to check permission before anything happens.

The prototype demonstrates this approach with tool permissions and an action log. The [position paper](POSITION-PAPER.md) explains how these checks complement training and prompting. The next step is to measure how well the design works in more demanding environments.

---

**Document Control**

- At each tagged release, compute the SHA-256 checksum from the released file. The [July review](../CHANGELOG.md) records the earlier placeholder correction.
- Maintainer: Asa Bailey
- Next review: on `/vigil-proxy/` v0.2 or upon material architecture change

---

*End of Vigil v1.0 Proposed Deployment Architecture*
