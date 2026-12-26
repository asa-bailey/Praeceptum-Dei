# Changelog

## 26 December 2026 · Standards of evidence

The [evaluation plan](TEST_SUITE.md#part-c) now explains what to publish for conversations, studies, software tests, benchmarks and file verification. The project guides distinguish what readers can run from what remains under study. This editorial revision preserves the July findings and references. The [previous changelog](https://github.com/asa-bailey/Praeceptum-Dei/blob/e486a2f3bd429273a2019ff67f1880b9b5ea93e7/CHANGELOG.md) remains available in full.

## 16 July 2026 · Technical review and corrections

The review checked performance figures, test records, deployment instructions and verification data against the available evidence. It also checked references to infrastructure and institutional relationships. The findings below explain what changed and where to find the earlier material.

The review distinguished three categories. Implemented features can be checked in the repository. Design targets describe performance awaiting measurement. Proposals describe work awaiting implementation.

### Phase 1. Corrections to technical claims (commit `c995d70`)

- `docs/HOW-TO-DEPLOY-VIGIL.md` retitled **"Vigil v1.0 — Proposed Deployment
  Architecture (Specification, Unimplemented)"**. Removed or relabeled as design
  targets: P50 87 ms / P99 172 ms latency figures, 18–24% token overhead,
  9–14 GB GPU memory, the 47 ms kill-switch claim, and the "14,872 adversarial
  prompts / Q1 2026 red team" results (no such exercise took place).
- Removed references to infrastructure that does not exist: the
  `charts.praeceptumdei.com` Helm repo, `vigil/proxy:1.0.1` / `vigil/ledger` /
  `vigil/judge` container images, the separate `asa-bailey/vigil` repository,
  the Matrix channel, the `vigil-judge-34b` model, "Big Four" audit
  relationships, and the `training/` directory.
- Replaced the empty-string SHA-256 placeholder with a checksum-at-release note.
- Archived the demonstration code and deployment configurations in
  [the archive](docs/archive/). The code returned fixed pillar scores and a
  placeholder hash without performing attestation.
- Corrected `docs/Post-Colossus-Test-Architecture-Evolution.md` and
  `docs/TESTRESULTS_...md`: the Grok X-thread exchanges exercised no running
  enforcement layer; the "Vatican Ethics Committee / NVIDIA" distribution line
  named relationships that did not exist.

### Phase 2 — Vision split from specification (commit `aa020ff`)

- Added `docs/POSITION-PAPER.md`: the argument for vertical runtime enforcement,
  situated against AI Control (Greenblatt et al., Redwood Research),
  Constitutional AI (Bai et al., Anthropic), Guaranteed Safe AI (Dalrymple et
  al.), and OS-level sandboxing / remote-attestation literature — stating what
  Vigil adds and what it inherits. No implementation claims.
- Added `docs/SPEC.md`: every component tagged [IMPLEMENTED] / [PROTOTYPE] /
  [PROPOSED], with normative vocabulary.
- Updated the README to show implementation status and link to the [Governed Seeds License](LICENSE.md).

### Phase 3 — Conceptual language corrected (commit `5e4d750`)

- The seven pillars are no longer called "invariants." **Moral principles**
  (natural language, judged by an LLM evaluator — which relocates rather than
  solves alignment) are now distinguished everywhere from **enforceable
  predicates** (machine-checkable rules the proxy can enforce).
- Attestation language corrected: hardware attestation proves which constitution
  text and code were loaded (bytes), not that behavior complies with their
  meaning (semantics).
- "Executed before consciousness" reworded wherever it described the proxy: a
  wrapper gates actions (inputs, outputs, tool calls); it cannot precede or
  inspect the model's internal computation. The design places safeguards before external action.
- Rollback claims constrained to digital state; irreversible real-world actions
  are handled post-hoc (detect, log, escalate, halt).
- The theistic root authority reframed as an empirical hypothesis about framing
  effects, with a proposed ablation design added to `TEST_SUITE.md`.
- Verbatim artifacts (Grok's open letter, the X transcript) preserved untouched,
  with editorial prefaces stating what they are and are not.

### Phase 4 — Reference implementation (commit `9cabb78`)

- Added `/vigil-proxy/`: Anthropic-compatible proxy enforcing predicate policy
  from `policy.yaml` (tool allow/denylist, per-tool rate limits, regex dual-use
  escalation with human-review flagging, session action caps), with a
  hash-chained append-only action log, `verify_log.py` tamper detection, a
  suite of 18 tests that passed during the review, and a benchmark script. The [prototype guide](vigil-proxy/README.md) records the measured results, environment and limits.
- Defined the scope of the proxy. It checks operational rules without evaluating meaning, faith or moral conduct.

### Phase 5 — Evaluation plan and this changelog

- Documented a proposed comparison of four prompt conditions and the existing proxy integration tests. The study calls for registration before data collection.
- The July review compared the SHA-256 value attributed to @grok with every revision of the transcript then in Git. None matched. The earlier verification claim was withdrawn.
- Preserved the original documents in the [archive](docs/archive/) with an index.

### Material preserved in July

- The seven pillars, the three seed prompts, the project's voice and mission.
- The whitepaper PDF (binary, as circulated) — the companion
  `docs/WHITEPAPER.V2.0.md` carries the corrections and a terminology note.
- Git history: nothing was rewritten; the record of what was claimed stands.
