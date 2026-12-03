# Exchange8 - Securities Exchange Platform

**Autonomous, Quantum-Safe, Ultra-Low-Latency Securities Exchange.**

**Built on [Sentin8](https://sentin8.dev), which is [OpenID Certified](https://sentin8.dev/certification)** - the platform underneath this vertical is certified by the OpenID Foundation.

Exchange8 is the securities exchange vertical of the Sentin8 platform - a complete trading venue: from market data ingestion and order matching through clearing, margining, settlement, and regulatory surveillance. Built as independent services composed on top of the Sentin8 platform for identity, events, workflows, scheduling, and storage.

## Infrastructure independence

**Sentin8** and Exchange8 redefine infrastructure independence by
delivering massive scale directly onto bare-metal, private cloud, and all
major public cloud environments - including **AWS, GCP, and Azure**.
Engineered to bypass the complexity and overhead of Kubernetes or heavy
service meshes, Sentin8 features native auto-scaling and self-healing
capabilities built directly into its core with **minimal to no external
dependencies**. It is purpose-built for ultra-low latency and maximum
efficiency, proven in testing to power real-time services with a blistering
throughput of 5,000,000 transactions per second (TPS). With Sentin8, you
get cloud-native resilience and elite performance, stripped of the
operational tax.

Architected for ultimate versatility, Sentin8 is being designed and tested
to power infrastructure across the entire business spectrum, from
**Tier 1 global enterprises to fast-growing startups**. Whether you are
managing massive legacy workloads at the highest enterprise scale or
launching a lean, high-velocity application from a garage, Sentin8
provides the exact same battle-tested reliability and performance to
match your operational needs.

> **A note on our history.** If you found your way here looking for
> **PRIME** - `authPrime`, `exchangePRIME`, and family - you're in the
> right place. Those projects are this one: our open-source
> work is now rebranded to **Sentin8** (this vertical is **Exchange8**) to
> avoid confusion with other brand names and products. At the same
> time we left our self-hosted **Apache SVN** behind and moved
> everything to GitHub. The lineage goes back further than you might
> expect - here's a fun LinkedIn read from 2017, when the platform was
> still called PRIME and still lived on SVN:
> [Advanced Hybrid Securities Exchange](https://www.linkedin.com/pulse/advanced-hybrid-securities-exchange-hamid-jahanzad/).

## Services

| Service | Domain | What it does |
|---|---|---|
| **[Exchange8:Gateway](https://github.com/Exchange8-dev/exchange8-gateway)** | Market Access | Order routing, session management, market data distribution to participants |
| **[Exchange8:ME](https://github.com/Exchange8-dev/exchange8-me)** | Member Management | Member onboarding, permissions, role assignment, session controls |
| **[Exchange8:OMS](https://github.com/Exchange8-dev/exchange8-oms)** | Order Management System | Order lifecycle (create/cancel/replace), order books, matching engine interface |
| **[Exchange8:MD](https://github.com/Exchange8-dev/exchange8-md)** | Market Data | Consolidated quotes, ladders, depth of book, SSE streaming to subscribers |
| **[Exchange8:VFeeds](https://github.com/Exchange8-dev/exchange8-vfeeds)** | External Feeds | Market data vendor adapters (Bloomberg, Refinitiv, etc.), normalization |
| **[Exchange8:SOR](https://github.com/Exchange8-dev/exchange8-sor)** | Smart Order Router | Order routing logic, smart order execution, venue distribution |
| **[Exchange8:Clearing](https://github.com/Exchange8-dev/exchange8-clearing)** | Clearing | Trade confirmation, netting, clearinghouse interfaces, trade validation |
| **[Exchange8:Margin](https://github.com/Exchange8-dev/exchange8-margin)** | Margin Management | Initial/variation margin calculation, margin calls, collateral management |
| **[Exchange8:Settlement](https://github.com/Exchange8-dev/exchange8-settlement)** | Settlement | Delivery vs. payment (DVP), cash settlement, reconciliations, corporate actions |
| **[Exchange8:RefData](https://github.com/Exchange8-dev/exchange8-refdata)** | Reference Data | Instruments, markets, symbols, fee schedules, holiday calendars |
| **[Exchange8:RFQ](https://github.com/Exchange8-dev/exchange8-rfq)** | Request for Quote | RFQ workflow, quote negotiation, block trading, voice/chat integration |
| **[Exchange8:Risk](https://github.com/Exchange8-dev/exchange8-risk)** | Pre-Trade Risk | Real-time risk checks, exposure limits, position limits, credit limits |
| **[Exchange8:Regulatory](https://github.com/Exchange8-dev/exchange8-regulatory)** | Regulatory Reporting | Trade reporting, regulatory filings, compliance workflows |
| **[Exchange8:Surveillance](https://github.com/Exchange8-dev/exchange8-surveillance)** | Market Surveillance | Trade surveillance, pattern detection, anomaly monitoring, alert management |

## Flutter Apps

| Repository | Description |
|---|---|
| [`exchange8-eexchange`](https://github.com/Exchange8-dev/exchange8-eexchange) | Member/trader-facing exchange portal |
| `exchange8-admin` | Vertical admin console (SDUI) |

## SDK & Tooling

| Repository | Contents |
|---|---|
| [`exchange8-sdk`](https://github.com/Exchange8-dev/exchange8-sdk) | The `exchange8` facade crate: typed clients and wire contracts for every exchange8 service |
| [`exchange8-site`](https://github.com/Exchange8-dev/exchange8-site) | The public website at [exchange8.dev](https://exchange8.dev) |

## Platform Dependencies

Exchange8 depends on these Sentin8 platform services for cross-cutting concerns:

| Platform Service | What Exchange8 gets from it | Dependency direction |
|---|---|---|
| **[Sentin8:Auth](https://github.com/Sentin8/sentin8-auth)** | Identity, sign-in, token issuance (user + M2M), JWKS, RBAC authorization | exchange8 → Auth (verification + M2M identity) |
| **[Sentin8:BFF](https://github.com/Sentin8/sentin8-bff)** | Proxy, delegation gateway, client session custody, token attach | exchange8 ← BFF (user tokens proxied to services) |
| **[Sentin8:Bus](https://github.com/Sentin8/sentin8-bus)** | Durable event transport, producer outbox relay, consumer DLQ, SSE push | exchange8 → Bus (produce + consume domain events) |
| **[Sentin8:Flow](https://github.com/Sentin8/sentin8-flow)** | Multi-step workflow orchestration with retries and wait states | exchange8 → Flow (workflow execution) |
| **[Sentin8:Cron](https://github.com/Sentin8/sentin8-cron)** | Recurring job scheduling (EOD processing, margin calls) | exchange8 → Cron (schedule registration) |
| **[Sentin8:Func](https://github.com/Sentin8/sentin8-func)** | Tenant-authored executable hooks | exchange8 ← Func (proxy-back handlers for hooks) |
| **[Sentin8:Storage](https://github.com/Sentin8/sentin8-storage)** | Object/file storage (trade confirmations, settlement documents) | exchange8 → Storage (document PUT/GET) |
| **[Sentin8:Stat](https://github.com/Sentin8/sentin8-stat)** | Business metrics aggregation and telemetry | exchange8 → Stat (event ingestion) |
| **[Sentin8:Sys](https://github.com/Sentin8/sentin8-sys)** | Organization/environment lifecycle, service enablement | exchange8 → Sys (env-init events) |

## Key Invariants

- **Complete regulatory traceability** - who acted on which order, when, why it was denied (itemized traces), every wire message, every fill with preserved broker tags
- **Capital protection** - exposure limits enforced before acceptance; market data access bought exactly as consumed
- **One source of truth** - all trading state lives in the exchange8 database with hard tenant isolation
- **Zero infrastructure operation** - the vertical never operates infrastructure; the platform group does
- **Composable enrollment** - any subset of services enrolls independently via `vertical enroll`

---

**Architecture & Design:** exchange8 and its underlying concepts were designed by [Hamid Jahanzad](https://www.linkedin.com/in/hamidjahanzad/).
