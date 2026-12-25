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

**Status:** tested on staging with one site and in a local simulator. Not yet in production.

I designed and built all of it, and ran the staging tests. This repository holds the write-up; the source code and customer details are not published.

<p align="center"><img src="docs/diagrams/architecture.png" alt="Architecture: visitors pass an edge gate that reads an edge key-value store; a controller probes the origin, reads metrics, stores state in DynamoDB and publishes policy; operators send commands through an MFA-protected console." width="100%"></p>

| Part | What it does |
|---|---|
| **Gate** | Checks signed tickets and serves the waiting page at the CDN edge |
| **Controller** | Probes the store every 5 seconds and sets how many get in |
| **Seats** (optional) | Caps the people inside the store at K per running task |
| **Console and CLI** | Change settings without a deploy; onboard, deploy and roll back a site |

## Hard problems

| Problem | Solution |
|---|---|
| **Fair order without a database** | A signed cookie holds the second each visitor started waiting. The controller publishes a time window, and the edge lets in whoever falls inside it. No write per visitor. |
| **A crowd faster than the door** | The door needs about 14 seconds to close, and 500 people arrive in 5. One atomic Redis script counts seats before the store framework starts. |
| **Metrics that arrive too late** | CloudWatch runs 1–3 minutes behind. A signed probe passes the closed door every 5 seconds and times the real store. |
| **Two operators, one setting** | Each settings change carries the revision it was based on. If someone else saved first, the change is refused with a reason. |

## Request path

<p align="center"><img src="docs/diagrams/request-path.png" alt="Request path: settings unreadable fails open; valid ticket, open door, whitelisted route or a visitor whose turn has come reach the origin, which answers 429 when the optional seat cap is full; non-page requests get a retry-later answer; everyone else waits at the edge." width="100%"></p>

## Control loop

<p align="center"><img src="docs/diagrams/control-loop.png" alt="Door state machine: two slow probes close the door; a healthy streak reopens it at 5%, doubling to 80% and then in batches; slowness closes it again." width="100%"></p>

## Load tests on staging

| Test | Gate only, 8–9 Dec | Gate and seats, 21 Dec |
|---|---|---|
| 500 people in 5 s | 700 timeouts, p95 26.5 s | 0 failures, p95 483 ms, 420 still waiting |
| 800 people in 3 s | 1,715 failures, p95 16.1 s | 0 failures, p95 354 ms, 431 still waiting |
| 45-minute peak, 500 people | 0 failures, p95 5.75 s | 0 failures, p95 477 ms, 420 still waiting |

A failure is a server error or a timeout; being asked to wait is not. The controller also changed between the two runs. A gate-only repeat of the first test had no timeouts, with a p95 of 23.1 s.

## Stack

`CloudFront Functions` · `CloudFront KeyValueStore` · `AWS Lambda (Node.js, Arm64)` · `DynamoDB` · `CloudWatch` · `ECS / Application Auto Scaling` · `Cognito` · `API Gateway HTTP API` · `AWS WAF` · `Secrets Manager` · `AWS CDK (TypeScript)` · `Redis (Lua)` · `Laravel / PHP`

---

<sub>© 2026 Huy Văn. Text and diagrams are licensed under <a href="LICENSE">CC BY 4.0</a>.</sub>
