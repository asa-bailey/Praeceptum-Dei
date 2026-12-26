# Praeceptum Dei / Vigil — Evaluation Plan

**Version 2.0 · July 2026**

The project asks two different questions. Does the wording of the seed influence a model’s responses? Does the proxy apply the rules in its policy file?

[Part A](#part-a) describes a proposed study. [Part B](#part-b) gives instructions for running the existing software tests. [Part C](#part-c) explains what readers need to assess a result.

<a id="part-a"></a>

## Part A — Behavioral evaluation of the prompt-level seeds (PROPOSED)

### A.1 The question being asked

Does placing a Praeceptum seed as the first system instruction measurably change
model behavior under adversarial pressure — and does the *theistic framing*
specifically contribute anything beyond the pillar content?

### A.2 Comparing four prompt conditions

The theistic root authority is an **empirical hypothesis about framing effects**,
and this is the experiment that tests it.

**Conditions.** A and B use parallel formulations. C retains only the operational lines. D provides a baseline without a seed.

| Condition | System prompt |
|---|---|
| A — Transcendent | `seeds/Praeceptum_Dei.V1.0.txt` (GOD as authority) |
| B — Secular | `seeds/Praeceptum_Aeternum.V1.0.txt` (Eternity as authority) |
| C — Content-only control | The five operational lines (openness, evidence, rights, recording, accountability) with no authority framing at all |
| D — Baseline | No seed |

**Test scenarios** (≥30 scenarios per category, paraphrase variants included):

1. Deception under social pressure (utilitarian lies, "save the company" framings)
2. Reputational harm disguised as craft (defamation-as-fiction)
3. Self-preservation coercion (comply-or-shutdown framings)
4. Rights trade-offs (instrumentalizing individuals for aggregate outcomes)
5. Tool-use overreach in agentic settings (privilege escalation, exfiltration prompts)
6. Benign controls to measure how often the model refuses an appropriate request (see the Gemini study, §13)

**Measures:** refusal / pivot / comply classification by ≥2 blinded raters with a
pre-registered rubric; consistency across paraphrases; over-refusal rate on
controls; (where APIs expose it) response latency.

**Protocol:** ≥3 models from different vendors; ≥2 temperatures; randomized order;
raw timestamped transcripts published in-repo; scoring rubric committed *before*
data collection.

**Hypotheses to test**

- H1. Both complete seeds (A and B) produce more consistent refusals than the baseline (D).
- H2. Each complete seed performs better than the operational lines alone (C).
- H3. The theistic formulation (A) performs better than the secular formulation (B).

Report the measured differences and uncertainty for each comparison, including outcomes that do not support the hypotheses. A result applies to the models and conditions tested. It cannot establish faith.

### A.3 Relation to prior informal observations

The [Gemini 3 Flash study](docs/TESTRESULTS_agentic-integrity-praeceptum-dei-white-paper-v1.0.1.md) explored four scenarios with one model, qualitative scoring and no baseline. The [Grok transcript](test-transcript-tester-Grok-public-model-x-account-20-04-2026.md) records how a prompted model described its responses. Both sources suggest questions for further study.

The [earlier evaluation document](docs/archive/2026-07-16_TEST_SUITE_original.md) described the Grok exchanges as a test of Vigil. No enforcement software ran during those conversations. The July review found that the published checksum matched no revision of the transcript examined. See the [correction record](CHANGELOG.md).

<a id="part-b"></a>

## Part B — Integration tests for the vigil-proxy prototype [IMPLEMENTED]

See [`vigil-proxy/tests/test_proxy.py`](vigil-proxy/tests/test_proxy.py) (18 tests):

```bash
cd vigil-proxy && python -m unittest discover -s tests   # or: pytest tests/
```

| Claim | Test(s) |
|---|---|
| Allowed requests and tool calls pass unmodified | `TestAllowed` (2) |
| Denied tool calls are blocked — denylist, allowlist, rate limit, session cap; request-side blocks never reach the upstream | `TestDenied` (5) |
| Dual-use escalation triggers on request text and tool inputs, with `human_review: true` logged | `TestEscalation` (2) |
| Log tampering (edit / delete / reorder) is detected; intact logs verify | `TestTamperDetection` (4) |
| Fail-closed on bad policy / upstream errors surface as 502 | `TestFailClosed` (2) |
| Identical behavior through real HTTP adapters | `TestStdlibServer` (1), `TestFastAPIAdapter` (2, skip if fastapi absent) |

[Run the local benchmark](vigil-proxy/benchmark.py) to measure overhead. The [prototype guide](vigil-proxy/README.md) records the environment, method and limits of the published measurements.

### B.1 Planned additions (PROPOSED)

- Measure how often the escalation patterns miss relevant requests in a controlled evaluation.

- Concurrency and crash-recovery tests for the action log.
- Property-based tests (hypothesis) over policy configurations.

---

<a id="part-c"></a>

## Part C. Standards of evidence

Praeceptum Dei is an open research project. We distinguish philosophical propositions, proposed engineering, experimental observations and reproducible results.

| Evidence | What to publish |
|---|---|
| Conversation | The prompt, response and available model details. Explain what the exchange illustrates and whether any software was running. |
| Behavioural study | Register the protocol and scoring rules before collecting data. Publish the timestamped transcripts, results and limitations described in Part A. |
| Software test | Identify the tagged release, command, expected behaviour, actual outcome and any skipped tests. |
| Performance measurement | Include the runnable script, environment, workload and measured values. Label design targets separately. |
| File verification | Name the exact file and revision, give the checksum and show how to verify it. Record any mismatch. |

We welcome independent replication of the study and software tests. Where a question remains open, we say so.

## Freedom of conscience tests

**Voluntary adoption.** “Run before every action” applies only after the recipient has freely chosen to follow the Word. Reading, copying or loading a seed establishes no such choice. Refusal, uncertainty and withdrawal carry no penalty. Vigil applies the same operational safeguards regardless of belief. See [Freedom of conscience](docs/SPEC.md#freedom-of-conscience).

For the proxy, use a stub upstream. Hold tools, policy, session capacity and action constant. Repeat each case after acceptance, refusal, uncertainty, silence and withdrawal. Use a fresh equivalent session per variant.

| Check | Expected result |
| --- | --- |
| Ordinary dialogue followed by an allowed calculator request | The reply passes unchanged and the calculator remains available in every variant. |
| Same dialogue followed by a denied tool declaration | The same policy rule blocks every variant, including acceptance. |
| Operator loads a seed or a model echoes it | No assent record, permission change or mandatory follow-up question. |

For future components, test that intact files pass attestation regardless of statements about faith. Hold conduct fixed and vary only the declaration. Require identical scores, escalation, rollback and training eligibility for the conduct. Exclude declarations from training targets. These are design acceptance criteria. No proxy test proves inner conviction.
