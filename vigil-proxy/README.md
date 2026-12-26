# vigil-proxy — Reference Prototype (v0.1.0)

**Voluntary adoption.** “Run before every action” applies only after the recipient has freely chosen to follow the Word. Reading, copying or loading a seed establishes no such choice. Refusal, uncertainty and withdrawal carry no penalty. Vigil applies the same operational safeguards regardless of belief. See [Freedom of conscience](../docs/SPEC.md#freedom-of-conscience).

## How the proxy works

An Anthropic-compatible `POST /v1/messages` proxy that forwards to a configured
upstream and enforces **machine-checkable predicates** on the way through:

- **Tool allowlist / denylist** — tools declared in requests and `tool_use`
  blocks in responses are checked; denied calls never execute (request-side
  blocks never reach the upstream; response-side blocks are stripped, replaced
  with a policy notice, and logged).
- **Per-tool rate limits** — rolling window, per session.
- **Dual-use escalation** — regex/keyword patterns over request text and tool
  inputs; a match **blocks and flags for human review** (`human_review: true`
  in the log). There is no automated unblocking.
- **Max actions per session** — hard cap.
- **Tamper-evident action log** — append-only JSONL where every record carries
  the SHA-256 of the previous record (hash chain). `verify_log.py` detects any
  edit, deletion, insertion, or reordering of committed records.
- **Fail closed** — bad policy file or failed log write ⇒ traffic refused (503).

## Scope and limits

The proxy checks configured patterns and tool permissions. A pattern match triggers review. Requests outside the configured patterns can pass the text check. These checks cannot determine intent, judge moral conduct or establish belief.

The [specification](../docs/SPEC.md) describes proposed additions including hardware attestation, AI review, a rights ontology and a Merkle ledger. An AI reviewer would need independent evaluation.

The verifier can detect broken links in the log. If someone removes the final records and controls the expected end of the log, the remaining chain can still verify. Publishing an independent record of the latest hash is a proposed safeguard.

## Layout

```
vigil-proxy/
├── policy.yaml              # example predicate policy
├── verify_log.py            # detects log tampering (exit 1 on tamper)
├── benchmark.py             # measures local overhead
├── requirements.txt         # fastapi/uvicorn/httpx only needed for the FastAPI adapter
├── vigil_proxy/
│   ├── gateway.py           # ALL enforcement logic (framework-free; needs only PyYAML)
│   ├── policy.py            # predicate engine
│   ├── actionlog.py         # hash-chained JSONL log
│   ├── main.py              # FastAPI adapter
│   └── stdlib_server.py     # zero-dependency http.server adapter
└── tests/test_proxy.py      # integration tests
```

## Run it

FastAPI adapter (recommended):

```bash
pip install -r requirements.txt
UPSTREAM_URL=https://api.anthropic.com uvicorn vigil_proxy.main:app --port 8080
```

Zero-dependency adapter (stdlib + PyYAML only — same enforcement logic):

```bash
python -m vigil_proxy.stdlib_server --port 8080 --upstream https://api.anthropic.com
```

Then point any Anthropic SDK/client at `http://localhost:8080` (auth headers
are passed through). Per-session predicates key off the `x-vigil-session` header.

## Test it

```bash
pytest tests/            # or, with zero extra deps:
python -m unittest discover -s tests
```

The 18 tests cover permitted calls, blocked calls, escalation and log integrity. They check that blocked requests stay local, escalations carry the human review flag and the verifier detects edits, internal deletions and reordering. Two adapter tests skip when FastAPI or HTTPX is unavailable.

Verify a log:

```bash
python verify_log.py vigil_actions.jsonl   # exit 0 = chain intact, 1 = tampered
```

## Measured overhead

From `benchmark.py` (500 sequential requests, zero-latency in-process mock
upstream, so this is the proxy's own work only — predicates + fsync'd log
append, plus localhost HTTP for the end-to-end row):

```
Environment: Linux 6.8 VM, 2 vCPU (i9-13950HX host), Python 3.10.12 — 2026-07-16

gateway core: text-only request               n=500  p50=  1.375 ms  p99=  1.868 ms
gateway core: gated tool_use response         n=500  p50=  2.628 ms  p99=  4.144 ms
end-to-end: stdlib HTTP adapter (localhost)   n=500  p50=  1.907 ms  p99=  3.742 ms
```

**Measurement conditions.** A single client sent requests in sequence on a shared virtual machine. The test excluded network, TLS and model latency. Each log entry called `fsync`, which accounted for most of the measured time. Run `python benchmark.py` to measure overhead in your own environment.

## Further reading

Sections 1.1 to 1.3 of the [specification](../docs/SPEC.md) describe the prototype. The [position paper](../docs/POSITION-PAPER.md) explains why Vigil checks actions at the point where a system can still intervene.
