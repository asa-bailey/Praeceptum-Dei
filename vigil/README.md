# Vigil — Status

**Voluntary adoption.** “Run before every action” applies only after the recipient has freely chosen to follow the Word. Reading, copying or loading a seed establishes no such choice. Refusal, uncertainty and withdrawal carry no penalty. Vigil applies the same operational safeguards regardless of belief. See [Freedom of conscience](../docs/SPEC.md#freedom-of-conscience).

## Where to start

For working code, start with the [reference proxy](../vigil-proxy/). It checks operational rules and records decisions. Questions of faith remain with the individual.

- **The specification** of the full proposed Vigil architecture, with every component tagged `[IMPLEMENTED]` / `[PROTOTYPE]` / `[PROPOSED]`: [`/docs/SPEC.md`](../docs/SPEC.md)
- **The proposed deployment architecture** (unimplemented): [`/docs/HOW-TO-DEPLOY-VIGIL.md`](../docs/HOW-TO-DEPLOY-VIGIL.md)
- **The working reference prototype** — a minimal proxy that enforces machine-checkable predicates (tool allowlists, rate limits, dual-use escalation) with a tamper-evident hash-chained action log and a test suite: [`/vigil-proxy/`](../vigil-proxy/)

## Earlier versions

The [archive](../docs/archive/) preserves the original demonstration code and deployment examples. The demonstration returned fixed scores and a placeholder attestation value. The referenced container images were never built. The [July review](../CHANGELOG.md) records the corrections.
