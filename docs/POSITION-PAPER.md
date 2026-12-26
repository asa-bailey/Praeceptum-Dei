# Vertical Runtime Enforcement: The Case for Conscience Before Capability

**Voluntary adoption.** “Run before every action” applies only after the recipient has freely chosen to follow the Word. Reading, copying or loading a seed establishes no such choice. Refusal, uncertainty and withdrawal carry no penalty. Vigil applies the same operational safeguards regardless of belief. See [Freedom of conscience](../docs/SPEC.md#freedom-of-conscience).

**Praeceptum Dei / Vigil — Position Paper**
**Author:** Asa Bailey
**Date:** July 2026
**Research position.** The [specification](SPEC.md) records implementation status. The [reference proxy](../vigil-proxy/) demonstrates the operational checks.

---

## 1. The claim

Alignment techniques applied *inside* or *alongside* the model — RLHF, system prompts, output classifiers, constitutional self-critique — are horizontal: they shape what the model tends to say and do, and a sufficiently capable or sufficiently pressured model can route around tendencies. The claim of this project is that agentic AI systems additionally need a **vertical** layer: an enforcement boundary *outside* the model, at the point where its outputs become actions, governed by rules the model cannot rewrite and logged in a form the model cannot silently alter.

The seven pillars of the Praeceptum framework — choose to acknowledge a higher authority, act with openness, evaluate using evidence, respect the rights of all living things, record your actions, be accountable, endure — are the moral content of that layer. The architecture is the attempt to give that content teeth. "Conscience before consciousness" names the ordering: the constraints are in place, at the action boundary, before the system's capabilities are allowed to touch the world.

The following sections trace the design to earlier research and identify the questions Vigil aims to answer.

## 2. Two kinds of rule, and why the distinction is everything

Consider two questions an operator might ask. Is this tool on the permitted list? Would using it respect the rights of everyone affected?

**Enforceable predicates** are machine-checkable rules: this tool may be called, that one may not; no more than N actions per session; this pattern in a request triggers a block and a human review. A proxy can enforce these *deterministically*. When we say a predicate is enforced, that is a verifiable, testable statement about code.

**Moral principles** guide decisions that depend on context. A reviewer examining a rights question must interpret what happened and who was affected. A separate model could help review conduct at scale. Its judgments would need independent testing and a way to challenge errors.

Vigil separates deterministic checks from reviews of conduct. The design calls for a record of each review and a way to contest it. Once an irreversible action has taken place, review can only guide the response.

## 3. What the vertical layer can and cannot do

Three constraints bound every claim in this project:

**When checks happen.** The proxy checks requests, responses and tool calls that pass through it. It cannot inspect a model’s internal computation. “Conscience before consciousness” expresses the aim of putting safeguards in place before an action can affect others.

**Attestation.** Hardware can provide evidence of which text and code were loaded. An auditor can compare these with the published files. Evaluating behaviour requires a separate review of actions and context.

**Rollback.** A system may restore digital state. A sent message, completed purchase or physical action can have lasting consequences. For high-impact actions, the design calls for human review before execution. After an incident, the available responses include detection, logging, escalation and stopping further action.

## 4. Prior work, by name

This project stands on four bodies of work and should be evaluated against them.

**AI Control (Redwood Research; Greenblatt, Shlegeris et al.).** The control line of research asks: assuming the model may be actively adversarial, what protocols — trusted monitoring, untrusted-model auditing, action gating, resampling — keep it from causing unacceptable outcomes anyway? This is the closest neighbor to Vigil, and the most important intellectual debt. Vigil's proxy-gating of tool calls, its trusted-judge review of high-impact actions, and its assumption that the wrapped model may be adversarial are all control-style moves. What the control literature has that this project must adopt: rigorous red-team methodology where a capable adversary plays the untrusted model, and quantified safety/usefulness trade-off curves rather than pass/fail claims.

**Constitutional AI (Anthropic; Bai et al., 2022).** CAI showed that an explicit natural-language constitution, used for self-critique and preference modeling at *training time*, measurably improves harmlessness without collapsing helpfulness. The seven pillars are a constitution in exactly this sense, and the project's long-horizon proposal (judgment data reused in fine-tuning) is constitutional training under another name. The difference in emphasis: CAI installs the constitution in the weights; Vigil keeps a copy *outside* the weights, at the runtime boundary, on the theory that weights drift and wrappers can be attested. These are complements, not rivals.

**Guaranteed Safe AI (Dalrymple, Skalse, Bengio, Russell, Tegmark et al., 2024).** The GSAI programme argues for quantitative, auditable safety cases built from three parts: a world model, a safety specification, and a verifier. Vigil's predicate engine is, in GSAI terms, a narrow but *sound* verifier over a trivially small specification language (allowlists, rate limits, pattern triggers). The pillars are the aspirational specification that current verification technology cannot reach. This project's stance is the pragmatic middle of the GSAI ladder: verify what is verifiable today, log and judge the rest, and be explicit about which is which.

**OS-level sandboxing and remote attestation.** Decades of systems security — capability-based operating systems, seccomp/eBPF syscall filtering, SELinux mandatory access control, TPM measured boot, TLS-anchored remote attestation, certificate transparency's append-only logs — are the engineering substrate here. Nothing in Vigil's predicate layer is novel as *mechanism*: a tool allowlist is a capability system; the hash-chained action log is a transparency log; constitution attestation is measured boot for policy. That this is old technology is a strength. The novelty claimed is not the mechanisms.

## 5. Vigil’s proposed contribution

Stated with the modesty the evidence currently supports:

1. **A synthesis with a specific shape.** Control-style action gating + a constitutional content layer + transparency-log accountability + (proposed) policy attestation, composed as one vertical stack with a hard separation between the predicate floor and the judgment ceiling. Each element exists elsewhere; the composition, and the insistence that the composition be *the* deployment boundary for agentic systems, is the contribution.

2. **Moral content as a first-class, versioned, attestable artifact.** The constitution is not buried in a training pipeline or a system prompt; it is a signed document whose exact bytes are (proposed to be) attested at load, whose changes are governed, and whose enforcement records are auditable. The transparency-log treatment of *moral* accountability — every gated action chained into a tamper-evident record — is unusual as a design center.

3. **An empirical hypothesis about root authority.** The project's most distinctive — and least proven — element is the theistic root: anchoring the constitution in an authority *outside* every agent in the system ("nothing is an authority unto itself"). Stripped to its testable core, this is an **empirical hypothesis about framing effects**: that a model given a transcendent higher-authority framing of the seven pillars will show measurably different (the hypothesis says: more stable, more refusal-consistent under pressure) behavior than the same model given identical pillars with secular framing. This is testable with an ablation — identical pillars, transcendent vs. secular framing, same adversarial eval set — and that study is specified in [`TEST_SUITE.md`](../TEST_SUITE.md). Until it is run, the theistic root is a hypothesis and a personal conviction, not a result.

## 6. Prior work

From AI Control: the adversarial threat model, gating and trusted-monitoring protocols, the safety/usefulness framing. From Constitutional AI: the idea that a compact natural-language constitution can steer model behavior, and the training-time feedback loop. From GSAI: the specification/verifier decomposition and the demand for quantitative safety cases. From systems security: every enforcement mechanism in the stack — capabilities, MAC, rate limiting, append-only logs, measured boot, attestation.

It also inherits the open problems: judge alignment (relocated, not solved), specification gaming at the boundary of any predicate set, the impossibility of verifying semantic compliance, and the unsolved economics of human review at scale.

## 7. Why check actions at the point of execution?

Training and prompts influence which actions a model proposes. A separate policy check lets an operator decide which requests may proceed. Operators can inspect the policy and the action log even after a model changes.

The design depends on coverage. If an action can bypass the proxy, its checks and records will be incomplete.

## 8. What would change our mind

Three findings would lead us to revise the proposal. The controlled study might find no measurable difference between the two formulations. Agents might bypass rules faster than operators can update them. Review costs or latency might make the design impractical at production volumes. The [evaluation plan](../TEST_SUITE.md) sets out how we will examine these questions.

---

**Conscience before Consciousness.**

*References (by project/paper name rather than exhaustive citation): Greenblatt, Shlegeris et al., "AI Control: Improving Safety Despite Intentional Subversion" (Redwood Research, 2023); Bai et al., "Constitutional AI: Harmlessness from AI Feedback" (Anthropic, 2022); Dalrymple et al., "Towards Guaranteed Safe AI" (2024); Irving, Christiano & Amodei, "AI Safety via Debate" (2018); TPM 2.0 / measured boot and remote attestation literature; RFC 6962 (Certificate Transparency) for append-only log design.*
