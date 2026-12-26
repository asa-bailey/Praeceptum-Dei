# Archive

These files preserve the project’s earlier designs, examples and evaluation reports. The [July 2026 review](../../CHANGELOG.md) records the corrections. For current instructions, see the [reference proxy](../../vigil-proxy/) and [specification](../SPEC.md).

The [previous index](https://github.com/asa-bailey/Praeceptum-Dei/blob/e486a2f3bd429273a2019ff67f1880b9b5ea93e7/docs/archive/README.md) and all original files remain available.

| File / directory | What it was | Why it was archived |
|---|---|---|
| `2026-07-16_HOW-TO-DEPLOY-VIGIL_original.md` | Original "Production Deployment Guide" | Contained unmeasured benchmark figures presented as results, and references to infrastructure (Helm repo, container images, judge model, audit relationships) that does not exist. See the [current design](../HOW-TO-DEPLOY-VIGIL.md). |
| `2026-07-16_vigil-README_original.md` | Original `vigil/README.md` | Described the mock code as "production-ready" with performance claims that were never measured. |
| `2026-07-16_vigil-pyproject_original.toml` | Packaging metadata for the mock SDK | Pointed at a separate `asa-bailey/vigil` repository that does not exist. |
| `vigil-deploy-unimplemented/` | Docker Compose + Helm chart | Referenced container images (`vigil/proxy:1.0.1`, `vigil/ledger:1.0.1`, `vigil/judge:34b-instruct`) and a `vigil-judge-34b` model that were never built or published. |
| `vigil-mock-code/` | FastAPI proxy and Python SDK demonstration | The demonstration returned fixed scores and a placeholder hash. It did not perform enforcement or attestation. See the [current prototype](../../vigil-proxy/). |
| `2026-07-16_TEST_SUITE_original.md` | Original evaluation report | The exchanges on X recorded model responses while no Vigil software was running. The July review found no transcript revision matching the published checksum. See the [current evaluation plan](../../TEST_SUITE.md). |
