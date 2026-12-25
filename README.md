<div align="center">

# Edge Waiting Room

**A waiting room for flash sales: a gate at the CDN edge that closes by itself when the store slows down, built as a platform for many sites.**

[Read the engineering case study →](https://vvhuy298.github.io/waiting-room/)

![Probe every 5 s, design target](https://img.shields.io/badge/probe-every%205%20s%20%C2%B7%20design%20target-eb6c36?style=flat-square)
![Edge logic under 10 KB, measured locally](https://img.shields.io/badge/edge%20logic-%3C10%20KB%20%C2%B7%20measured%20local-2d3142?style=flat-square)
![Test count 466 on Node 22](https://img.shields.io/badge/test%20count-466%20%C2%B7%20Node%2022-2f6f4e?style=flat-square)
![Estimate: fixed cost about 23 USD per month](https://img.shields.io/badge/fixed%20cost-~%2423%2Fmonth%20%C2%B7%20estimate-4f5d75?style=flat-square)

</div>

---

**Status:** Staging-tested: load tests on a staging CloudFront stack with one site, plus a local simulator. Not yet released to production.

> I designed and built this system for an online store that sells in timed drops, tested it on a staging stack, and then made it a platform for more sites. This repository holds the public write-up: architecture, design decisions, staging results and cost. The source code and customer details are not published.

**My role:** I designed and built the edge gate, the controller, the seat cap inside the store, the infrastructure code, the console, the operator CLI and the load-test tools, and I ran the staging load tests. The full list is in [My role](https://vvhuy298.github.io/waiting-room/#role).

## Scope

The [case study](https://vvhuy298.github.io/waiting-room/) covers the whole platform: gate, controller, seats, console and CLI. The **Operator CLI** in my CV handles onboarding, deployment, cutover and rollback: it checks the AWS account, binds each apply to its dry-run plan and uses request IDs to track operations. Existing stacks keep their deployed resource names. Test counts are **466 unit/synth tests**, plus **5 DynamoDB integration tests** run and counted separately.

## Why the store needed it

When a drop opens, thousands of people arrive within seconds. In a staging load test one container of PHP workers saturated at about **16 requests per second**, CPU stayed at 100% for roughly two minutes, and p95 latency reached **5.2 s** (Baseline, staging load test) before the first version of the waiting room closed the door. That version decided from CloudWatch metrics, which arrive one to three minutes late.

## Request handling

A CloudFront Function checks every request except static files against a policy it reads from the edge key-value store. A Lambda controller probes the store through the CDN every five seconds and writes that policy. Operators change settings by appending commands to a log that the controller applies in order.

<p align="center"><img src="docs/diagrams/architecture.png" alt="Architecture: visitors pass an edge gate that reads an edge key-value store; a controller probes the origin, reads metrics, stores state in DynamoDB and publishes policy; operators send commands through an MFA-protected console." width="100%"></p>

| Part | What it does |
|---|---|
| **Edge gate** | CloudFront Function, under 10 KB after minification (Measured — local). Verifies HMAC-signed tickets, applies the policy and serves the waiting page itself, so visitors held at the gate never reach a server. |
| **Controller** | Lambda with reserved concurrency 1. Two slow probes in a row close the door; after 30 s of good probes it reopens at 5%, doubles up to 80%, then calls the rest of the line in batches. |
| **Seats** (optional) | A cap of K people per running task, checked in Redis before the store framework starts. A full store answers 429, and people waiting make the controller add tasks. |
| **State** | DynamoDB with a revision number checked on every write, plus a command log. |
| **Console** | Cognito with MFA, a WAF IP allowlist and one IAM role per site. Whitelist, ticket length, probe page, K, CPU limit and the waiting page design change without a deploy. |
| **Site file** | One validated file per app and environment. The code never checks which site it runs for. |

## Request path

<p align="center"><img src="docs/diagrams/request-path.png" alt="Request path: settings unreadable fails open; valid ticket, open door, whitelisted route or a visitor whose turn has come reach the origin, which answers 429 when the optional seat cap is full; non-page requests get a retry-later answer; everyone else waits at the edge." width="100%"></p>

## Control loop

<p align="center"><img src="docs/diagrams/control-loop.png" alt="Door state machine: two slow probes close the door; a healthy streak reopens it at 5%, doubling to 80% and then in batches; slowness closes it again." width="100%"></p>

## What changed during the staging runs

| Test | What happened | What I changed |
|---|---|---|
| Burst, 5 Oct | New tasks were answering, but lagging metrics held the door closed for **37 minutes** (Measured — staging) | Reopen on the 5-second probe, CloudWatch as fallback |
| B1, 7 Oct | CPU and latency alarms fired **3–5 min after** the door had closed (Measured — staging) | While the probe is live, only the probe closes |
| 7 Oct | 3 healthy tasks at ~2 s per page, above the 1 s limit, so **0 of 660** waiting visitors got in for 7 minutes (Measured — staging) | Let one batch in once the extra tasks are up |
| Simulation, 7 Oct | The queue window started too early, and one step **let 128 in at once** (Simulation) | Start the window 35 s after the close, when the edge has the new policy |
| B2, 7 Oct | 30 people waited while 74–81 shoppers saw p95 of 0.3–0.6 s (Measured — staging) | Pace reopening from the probe median: simulated median wait **474 s → 324 s** (Simulation, a different run) |
| 500 arrivals in 5 s, 8 Dec | Nearly everyone was in before the door closed: **700 timeouts**, page p95 **26.5 s** (Measured — staging) | Seats: a cap on people inside |
| Load tests, 9 Dec | The step from 80% to 100% let **80–92 people in within 45 s**, and extra tasks were given back at 88% CPU (Measured — staging) | Batches above 80%, and five quiet minutes before capacity goes back |

## Before and after seats

| Load test (Measured — staging) | Gate only, 8–9 Dec | Gate and seats, 21 Dec |
|---|---|---|
| 500 people in 5 s | 700 timeouts, p95 26.5 s | 0 failures, p95 483 ms, 80 in and 420 waiting |
| 800 people in 3 s | 589 server errors, 1,126 timeouts, p95 16.1 s | 0 failures, p95 354 ms, 369 in over 25 min |
| 45-minute peak, 500 people | 0 failures, p95 5.75 s for the first shoppers | 0 failures, p95 477 ms, 80 in and 420 waiting |

All eight tests on 21 Dec finished with **0 failed requests out of 460,924**. A failure is a server error or a timeout; being asked to wait does not count. Staging stops at 4 tasks × 20 people, so when nobody leaves, the rest keep waiting. The two columns are different releases: the controller changed in between as well.

## Decisions behind the design

| Decision | Alternative I dropped | Why |
|---|---|---|
| CloudFront Function + key-value store | Lambda@Edge or a check in the app | About a millisecond per request (Not verified), no cold starts, visitors held at the gate never reach a server |
| Probe every 5 s through the CDN | CloudWatch alarms alone | The 37-minute hold and the late alarms above |
| Slowness closes, application errors only alert | Closing on an error rate | In this store, 5xx bursts came mostly from deploys and dependencies |
| Arrival-time window | Lottery or a central queue | First come, first served by the second, with no write per visitor |
| Head count inside the store | Counting at the edge | The edge has no shared counter; the store already had Redis |
| One file per site | A copy of the stack per app | A fix reaches every site, and unsupported setups are refused before deploy |
| Fail open | Fail closed | If the gate cannot read its settings, traffic goes through |
| Command log with compare-and-set | Console writes the policy directly | Two operators can never overwrite each other silently |

## Fair order without a queue server

Each held visitor carries a signed cookie with the second they started waiting. While reopening, the controller publishes a `from..until` window and moves `until` forward by `min(10 s × p / 5%, p × (now − until))`. In the batches above 80% the second term is everyone still waiting. The gate lets in anyone whose start second is inside the window.

## What I tested

- **466 automated tests** (Test count) on Node 22, plus 5 against DynamoDB Local, covering ticket parsing, each gate branch, controller transitions, command validation, CloudFormation template assertions and the console API's refusal paths.
- **Local end-to-end run** with the gate, the controller on its normal cadence, DynamoDB Local transactions and the console API (51 checks in the last run).
- **Controller simulator** that runs the real controller and gate on a virtual clock (120 checks in the last run).
- **Load runner** of browser-like visitors that honour `Retry-After`, used for the staging tests.
- **Automated security and correctness reviews on each phase's diff**, which I ran myself with automated review tools and triaged finding by finding. Two bugs they caught: a malformed command could block every command queued behind it, and a forged final status could pass as applied. Both are fixed and covered by tests.

## Cost

| Estimate | USD / month |
|---|---:|
| Controller (Lambda Arm64, 256 MB, probing ~55 s of every minute) | ≈ 8.05 |
| CloudWatch alarms, metrics and reads | ≈ 5.60 |
| Ops console (shared by every site) | ≈ 6.50 |
| Secrets, DynamoDB, logs, KV store updates | ≈ 2.70 |
| **Fixed total, first site** | **≈ 23** |

Each additional site adds about $16.5 per month, and seats add up to about $5 per site. Usage costs about $0.20 per million gate decisions, and about $3–5 for 10,000 people waiting for an hour. All figures are an Estimate: AWS on-demand rates for Tokyo from the AWS Price List API, before tax and free tier. The breakdown is in the [case study](https://vvhuy298.github.io/waiting-room/#cost).

## Stack

`CloudFront Functions` · `CloudFront KeyValueStore` · `AWS Lambda (Node.js, Arm64)` · `DynamoDB` · `CloudWatch` · `ECS / Application Auto Scaling` · `Cognito` · `API Gateway HTTP API` · `AWS WAF` · `Secrets Manager` · `AWS CDK (TypeScript)` · `Redis (Lua)` · `Laravel / PHP`

## Contents

| Path | What |
|---|---|
| [`docs/index.html`](docs/index.html) | The full engineering case study, published with GitHub Pages |
| [`docs/diagrams/`](docs/diagrams) | Diagram images used above |

---

<sub>© 2026 Huy Văn. Text and diagrams are licensed under <a href="LICENSE">CC BY 4.0</a>.</sub>
