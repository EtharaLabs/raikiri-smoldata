<p align="center"><img src="images/hero.svg" alt="raikiri" width="720"></p>

# raikiri: smoldata

<p align="center"><b>The raikiri smoldata lane: 5 Harbor task bundles.</b></p>

<p align="center"><a href="#task-overview"><img src="https://img.shields.io/badge/bundles-5-845EF7" alt="bundles: 5"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/sealed-0-845EF7" alt="sealed: 0"></a> <a href="#task-overview"><img src="https://img.shields.io/badge/measured-0_of_5-845EF7" alt="measured: 0 of 5"></a></p>

<p align="center"><sub><a href="#research-paper">Research paper</a> | <a href="#research-problem-statement">Research problem statement</a> | <a href="#research-experimentation-design">Research experimentation design</a> | <a href="#task-overview">Task overview</a> | <a href="#harbor-format-walkthrough">Harbor format walkthrough</a> | <a href="#contact">Contact</a></sub></p>

## Research paper

_Not yet written._

## Research problem statement

_Not yet written._

## Research experimentation design

_Not yet written._

## Task overview

Harbor task bundles designated and placed for Smoldata delivery.

Each bundle is one Harbor task in a directory named by its content-derived uuid5, so the name doubles as an integrity check. This page is rendered from the resident bundles on every reconcile; a value a bundle does not carry reads `absent`, and the page never fills one in.

| Property | Value |
| --- | --- |
| Bundles | 5 |
| Sealed | 0 of 5 |
| Registrations | unregistered (5) |
| Audit verdicts | none (5) |
| Harbor schema | 1.4 (5) |

Pass rates are measured by the trials recorded in each bundle, not by a signed pilot, and no tier is claimed.

| Bundle | Model | Trials | Successes | pass@1 | pass@5 |
| --- | --- | --- | --- | --- | --- |
| 01a096f0-c303-5ccb-aefb-126ac0415889 | not yet measured | - | - | - | - |
| 200ea06b-394e-52f4-9117-ab76aed47caa | not yet measured | - | - | - | - |
| 59eebdee-339d-5ebf-ac48-d56584624e61 | not yet measured | - | - | - | - |
| 9817daf5-6a35-512f-a0fc-d1fb71fdb182 | not yet measured | - | - | - | - |
| fe22839e-5022-5dd9-9220-65b16c728a04 | not yet measured | - | - | - | - |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#131a33","primaryTextColor":"#e8ecff","primaryBorderColor":"#845EF7","lineColor":"#22d3ee","fontFamily":"monospace"}}}%%
xychart-beta
    x-axis ["security", "regression-test", "vulnerability-repair", "e2e", "go", "typescript-javascript", "cors", "cpp", "hugo", "ipv6"]
    y-axis 0 --> 5
    bar [5, 3, 3, 2, 2, 2, 1, 1, 1, 1]
```

The verdict is the audit outcome recorded at the sealed digest, and `none` means no verdict has landed for that digest yet. Only an authoring run removes a bundle from this lane, so removal waits for the next one.

| uuid | Verdict | Sealed digest | Stream |
| --- | --- | --- | --- |
| 01a096f0-c303-5ccb-aefb-126ac0415889 | none | absent | none |
| 200ea06b-394e-52f4-9117-ab76aed47caa | none | absent | none |
| 59eebdee-339d-5ebf-ac48-d56584624e61 | none | absent | none |
| 9817daf5-6a35-512f-a0fc-d1fb71fdb182 | none | absent | none |
| fe22839e-5022-5dd9-9220-65b16c728a04 | none | absent | none |

| Keyword | Bundles |
| --- | --- |
| security | 5 |
| regression-test | 3 |
| vulnerability-repair | 3 |
| e2e | 2 |
| go | 2 |
| typescript-javascript | 2 |
| cors | 1 |
| cpp | 1 |
| hugo | 1 |
| ipv6 | 1 |
| ssrf | 1 |

| Bundle | Task | Keywords | Registration | Sealed at |
| --- | --- | --- | --- | --- |
| [`01a096f0-c303-5ccb-aefb-126ac0415889`](01a096f0-c303-5ccb-aefb-126ac0415889/) | `ethara/01a096f0-c303-5ccb-aefb-126ac0415889` | e2e, go, hugo, security | unregistered | unsealed |
| [`200ea06b-394e-52f4-9117-ab76aed47caa`](200ea06b-394e-52f4-9117-ab76aed47caa/) | `ethara/200ea06b-394e-52f4-9117-ab76aed47caa` | regression-test, security, typescript-javascript, vulnerability-repair | unregistered | unsealed |
| [`59eebdee-339d-5ebf-ac48-d56584624e61`](59eebdee-339d-5ebf-ac48-d56584624e61/) | `ethara/59eebdee-339d-5ebf-ac48-d56584624e61` | cors, go, ipv6, regression-test, security, ssrf, vulnerability-repair | unregistered | unsealed |
| [`9817daf5-6a35-512f-a0fc-d1fb71fdb182`](9817daf5-6a35-512f-a0fc-d1fb71fdb182/) | `ethara/9817daf5-6a35-512f-a0fc-d1fb71fdb182` | cpp, e2e, security | unregistered | unsealed |
| [`fe22839e-5022-5dd9-9220-65b16c728a04`](fe22839e-5022-5dd9-9220-65b16c728a04/) | `ethara/fe22839e-5022-5dd9-9220-65b16c728a04` | regression-test, security, typescript-javascript, vulnerability-repair | unregistered | unsealed |

## Harbor format walkthrough

| Entry | Role |
| --- | --- |
| `task.toml` | runner manifest |
| `instruction.md` | objective the agent reads |
| `environment/` | agent sandbox image |
| `tests/` | verifier, hidden from the agent |
| `solution/` | private oracle |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#131a33","primaryTextColor":"#e8ecff","primaryBorderColor":"#845EF7","lineColor":"#22d3ee","fontFamily":"monospace"}}}%%
flowchart LR
    bundle["&lt;uuid&gt;/"]
    bundle --> n0["task.toml<br/>runner manifest"]
    bundle --> n1["instruction.md<br/>objective the agent reads"]
    bundle --> n2["environment/<br/>agent sandbox image"]
    bundle --> n3["tests/<br/>verifier, hidden from the agent"]
    bundle --> n4["solution/<br/>private oracle"]
```

1. `task.toml` declares the schema, the metadata, the agent, and the environment.
2. `instruction.md` is what the agent reads.
3. `environment/` builds the sandbox the agent works in.
4. `tests/` grades the result.
5. `solution/` is the private oracle.
6. Run one bundle with Harbor against its directory: `harbor run -p <bundle> -a <agent> -e docker`.

Each bundle directory is a complete Harbor task: `task.toml` is the runner manifest, `instruction.md` the objective, `environment/` the sandbox image, and `tests/` the verifier. Point a Harbor runner at one bundle directory to reproduce it; `solution/` stays private.

## Contact

[research@ethara.ai](mailto:research@ethara.ai)

Copyright (c) 2026 Green Rider Technology LLP (Ethara AI). All rights reserved.
