<div align="center">

# Edge Waiting Room

**A self-driving virtual waiting room for flash sales, decided at the CDN edge and steered by a 5-second feedback loop.**

[Read the full technical proposal →](https://vvhuy298.github.io/waiting-room/)

![Detection 5 s](https://img.shields.io/badge/detection-5%20s-eb6c36?style=flat-square)
![Edge logic under 10 KB](https://img.shields.io/badge/edge%20logic-%3C10%20KB-2d3142?style=flat-square)
![Tests 264 passing](https://img.shields.io/badge/tests-264%20passing-2f6f4e?style=flat-square)
![Fixed cost about 23 USD per month](https://img.shields.io/badge/fixed%20cost-~%2423%2Fmonth-4f5d75?style=flat-square)

</div>

---

> This repository is the public write-up of a system I designed and built for an e-commerce platform, validated in a staging environment. It contains the architecture, the design reasoning and the cost model. Source code and customer details are not published.

## The problem

When a sale opens, thousands of visitors arrive within seconds and the origin has a hard throughput ceiling. In a staging load test, a single container saturated at about **16 requests/s**. CPU stayed at 100% for roughly two minutes and p95 latency reached **5.2 s** before any metric-based rule could react, because cloud metrics arrive one to three minutes late. Autoscaling cannot help either: new capacity takes minutes to arrive, while the spike takes seconds.

## The approach

A tiny gate runs at the CDN edge on every request and only *reads* a policy. A single-writer controller *measures* the real site every five seconds and *publishes* the policy. Operators *steer* it through an audited command log.

<p align="center"><img src="docs/diagrams/architecture.png" alt="Architecture: visitors pass an edge gate that reads an edge key-value store; a controller probes the origin, reads metrics, stores state in DynamoDB and publishes policy; operators send commands through an MFA-protected console." width="100%"></p>

| | |
|---|---|
| **Edge gate** | CloudFront Function, under 10 KB. Verifies HMAC-signed tickets, applies the policy and serves the waiting page itself. Held visitors cost the origin nothing. |
| **Controller** | Lambda with concurrency 1. Probes the site every 5 s through the CDN, as a visitor would. Closes on slowness, reopens geometrically from 5%. |
| **State** | DynamoDB with compare-and-set on a revision number and an append-only command log. No lost updates, full audit trail. |
| **Console** | Cognito MFA, WAF allowlist, per-site IAM roles. Whitelist, ticket length and probe page can all be changed without a deploy. |

## Request path

<p align="center"><img src="docs/diagrams/request-path.png" alt="Request path: settings unreadable fails open; valid ticket, open door, whitelisted route or a visitor whose turn has come reach the origin; non-page requests get a retry-later answer; everyone else waits at the edge." width="100%"></p>

## Control loop

<p align="center"><img src="docs/diagrams/control-loop.png" alt="Door state machine: two slow probes close the door; a healthy streak reopens it at 5% and doubles each step; slowness closes it again." width="100%"></p>

## Design decisions

| Decision | Instead of | Why |
|---|---|---|
| Edge function + replicated KV store | Lambda@Edge or origin middleware | Sub-millisecond, no cold starts. Waiting traffic never reaches a server. |
| Active probe every 5 s | Metric alarms only | Metrics lag 1–3 min, long enough to saturate the origin. |
| Slowness closes, 5xx only alerts | Closing on error rate | Errors usually come from bugs, not load. Closing would turn away healthy traffic. |
| Arrival-time window | Lottery or central queue | Strict first come, first served with no per-visitor state or writes. |
| Fail open | Fail closed | A waiting room outage must never become a store outage. |
| Command log with CAS | Direct writes from the console | One writer, ordered changes, a reason for every rejection. |

## Engineering highlights

- **Fair order without a queue server.** Each held visitor carries a signed timestamp of when they started waiting. The controller moves a `from..until` window forward, sized by both the step size and the remaining line.
- **Three-way probe classification.** Each probe answer is good, slow or neutral. Gateway errors and timeouts count as slow; any other unexpected answer freezes the door instead of guessing.
- **Scale on close.** The controller raises the service's minimum capacity at the same moment it stops admissions. It releases the floor only once the door is fully open again, and steps aside if a human changes capacity by hand.
- **Security by construction.** Constant-time HMAC comparison, separate MAC domains for tickets and queue cookies, key rotation that logs nobody out, path canonicalisation before whitelist matching, and a secret header between the CDN and the origin.
- **Measured tuning.** Pacing the reopen from probe medians cut the simulated median wait in a burst from **474 s to 324 s**, while keeping the origin within its limits.

## Verification

- **264 automated tests**, all passing: token parsing, every gate branch, controller transitions, command validation, assertions on the synthesized infrastructure templates, and the console API's refusal paths.
- **Local end-to-end run** with the real gate, the real controller cadence, DynamoDB Local transactions and the real console API.
- **Burst simulator** of browser-like visitors that honour `Retry-After`, plus security and correctness reviews on every change.

## Cost

| | USD / month |
|---|---:|
| Controller (Lambda Arm64, 256 MB, always probing) | ≈ 8.05 |
| CloudWatch alarms, metrics and reads | ≈ 5.70 |
| Ops console (shared by every site) | ≈ 6.50 |
| Secrets, DynamoDB, logs, KV store updates | ≈ 2.70 |
| **Fixed total, first site** | **≈ 23** |

Each additional site adds about $16.5 per month. Usage-based costs are about $0.20 per million gate decisions and about $3–5 for 10,000 people waiting for an hour. Prices are AWS on-demand rates for Tokyo from the AWS Price List API, before tax and free tier. The full breakdown is in the [proposal](https://vvhuy298.github.io/waiting-room/#cost).

## Stack

`CloudFront Functions` · `CloudFront KeyValueStore` · `AWS Lambda (Node.js, Arm64)` · `DynamoDB` · `CloudWatch` · `ECS / Application Auto Scaling` · `Cognito` · `API Gateway HTTP API` · `AWS WAF` · `Secrets Manager` · `AWS CDK (TypeScript)` · `Laravel middleware`

## Contents

| Path | What |
|---|---|
| [`docs/index.html`](docs/index.html) | The full technical proposal, published with GitHub Pages |
| [`docs/diagrams/`](docs/diagrams) | Diagram images used above |

---

<sub>© 2026 Huy Văn. Text and diagrams are licensed under <a href="LICENSE">CC BY 4.0</a>.</sub>
