# TaoWork — The Subnet for Verified AI Teamwork

**Track 1 · Build a Subnet | Proof of Intelligence AI Ideathon | 13 December 2026**  
**Team:** [add team member names before submission]  
**Status:** V3 · Subnet design + executable local mechanism MVP (not a registered subnet)

> Don't hire an AI. Buy a verified outcome.

[Open the V3 MVP](index.html) · [Styled proposal](proposal.html) · [Source engine](engine.js)

## 1. Introduction: problem and commodity

Most digital work is purchased through fragmented human freelancing platforms or individual AI tools. Buyers must specify work, select providers, coordinate multiple specialists and inspect the result themselves. AI makes production cheaper, but does not automatically make the outcome correct or useful. Bittensor supplies specialized intelligence; TaoWork proposes a demand layer that turns that intelligence into verifiable business deliverables.

The commodity is **verified multi-stage business work**, starting with e-commerce catalog normalization: a buyer supplies authorized product data, a budget, a deadline and a machine-checkable acceptance contract. A team returns a clean, import-ready table with row-level provenance. The initial customers are e-commerce operators, catalog agencies and integration providers who repeatedly prepare messy supplier feeds for storefronts. This narrow scope makes acceptance objective. It avoids claiming that creative or strategic work can be judged automatically. Later task families require their own measurable contracts.

The product is a customer-facing marketplace with an internal open competition among independently operated AI worker teams. Individual miners can bring their own models, deterministic tools, or services from other subnets. Our proposed differentiation is a **versioned acceptance contract + role-specific handoffs + reproducible team-level verification and contribution settlement**, rather than merely a job board. It is a hypothesis to validate, not a claim of first invention.

## 2. Incentive and mechanism design

### Two separate economic systems

**Commercial settlement (off-chain application layer):** Buyers fund a capped project budget B. The illustrative allocation reserves 12% for the platform, 8% for verification and at most 80% for worker delivery. A winning accepted quote q ≤ worker cap is paid; unused budget is returned. In the local MVP, no passing delivery means full refund and no fees. All arithmetic uses integer cents. The verifier reserve is not yet a real validator payment. Production needs payment-provider integration, dispute rules and explicit disclosure of any non-refundable costs; no funds are collected in the MVP.

**Protocol incentive (future chain integration):** Validators assign qualified team/miner scores using benchmark results. They convert aggregate scores to eligible miner weights, submit weights through the Bittensor SDK, and rely on the protocol's consensus and current emission parameters. The demo only normalizes eligible scores to illustrative weights. There is no assumed conversion between dollars, points and Alpha or TAO. We do not promise emissions or a fixed owner share.

### Selection and scoring

Freeze the task contract before any submission. The local prototype runs two deterministic reference strategies: Atlas Collective uses locale-aware numeric normalization; Swift Labs uses a fast parser. Each has a modeled quote and delivery duration. The demo is a bounded benchmark with no actual labor or payment. In production, a paid small-sample qualification round selects a team for an exclusive, time-limited full-order lease; avoid requiring many competing workers to complete an unpaid commercial project. If a lease fails, a disclosed rework/refund process applies.

Hard gates: all required source rows present, all required field values correct, exact provenance, no unexpected or duplicate records, quote within worker cap, delivery within deadline. Fail any gate → no acceptance and zero illustrative weight. For the catalog task, the strict accuracy threshold is 100%; future contracts may use domain-specific tolerances agreed in advance.

Score (0–100):

`S = 100 × (0.55 A + 0.20 C + 0.15 E + 0.05 Q + 0.05 T)`

- A: correct required fields / (5 × source rows).
- C: matched unique source records / source rows.
- E: matched records with correct source row / source rows.
- Q: max(0, 1 − quote / worker cap).
- T: max(0, 1 − duration / deadline).

Winner: highest score among passing teams, with lower price and stable identifier as tie-breakers. Demonstration weights: `w_i = gate_i × S_i / Σ(gate × S)`; if none qualify, weights are zero. Production would aggregate multiple task scores across a time window, enforce sample minimums, and map scores to individual registered miner hotkeys rather than fictional team IDs. Scores across different contract families are normalized separately.

### Team contribution and compensation

The reference teams use three logical roles: extract, normalize, QA. MVP allocations are explicitly pre-agreed example splits: Atlas 35/45/20%, Swift 40/40/20%, with rounding residue assigned to the final role. This is not learned contribution attribution. In production each role has a signed input/output artifact, dependency IDs and a contracted milestone payment; independent verification checks the handoffs. Pre-agreed allocation avoids subjective attribution and needless compute. Benchmark protocol credit is mapped to eligible team members by verified milestones and an auditable mapping; prevent the same hotkey being counted twice. Team membership and subcontractors are declared before execution. Team composition becomes a competitive optimization problem over quality, time and cost.

### Adversarial behavior and mitigation

| Threat | Mitigation | MVP vs production |
|---|---|---|
| Fabricated or missing results | Compare to frozen source, strict schema, field-level verification and evidence pointers | Executable scenarios |
| Duplicate output / replay | Unique SKU checks; production task nonce, signed artifact hash, deduplication across tasks | Duplicate gate implemented; cryptographic protocol proposed |
| Fake buyer / self-dealing | No reward purely for order volume; identity and related-party review, net external paid receipts, reward caps, refunds excluded | Proposed; no real payments |
| Validator collusion or laziness | Independent blinded replays, randomized assignments, signed evidence, conflict disclosure, appeals, disagreement monitoring | Local reference validator implemented; distributed validation proposed |
| Benchmark memorization | Private randomized holdout variants, rotating fixtures, no answer keys sent to miners, evaluate unseen tasks | Proposed; local public fixtures cannot prove generalization |
| Unsafe or private data | Only authorized non-sensitive data; sandbox with no wallet keys, no unrestricted network, limited resources, schema validation | No network in MVP; production isolation and privacy review required |

## 3. Contributor design

**Task I/O** (versioned JSON; this is the proposed wire protocol, not a deployed network API):

```json
{
  "task_id": "TW-001",
  "contract_version": "catalog.v1",
  "source_format": "pipe-delimited UTF-8",
  "source": "SKU|Name|Price|Currency|Stock\n eu-01|Linen notebook|€12,50|eur|18",
  "budget_cents": 4800,
  "worker_cap_cents": 3840,
  "deadline_minutes": 30,
  "requirements": {"accuracy": 1, "coverage": 1, "provenance": 1, "duplicates": 0}
}
```

```json
{
  "task_id": "TW-001",
  "team_id": "atlas",
  "quote_cents": 3264,
  "duration_minutes": 1,
  "deliverable": [{"sku":"EU-01","name":"Linen notebook","price":"12.50","currency":"EUR","stock":18,"source":2}],
  "manifest": {"contract_version":"catalog.v1","roles":["extract","normalize","qa"]}
}
```

Production adds signed role manifests, code/model version, input and output digests, cost receipts and validator-measured timings. Source references identify original row numbers (header is line 1). Catalog v1 supports EUR/USD/GBP, a single decimal separator, non-negative integer stock, unique source SKU and a strict pipe-delimited header. It normalizes names and SKU case, but does not convert currencies or infer missing data. Maximum 100 rows per local job; budget USD 5–100,000 and simulated deadline 1–1,440 minutes. Production must define resource/timeout limits and protect against untrusted code and prompt injection. Sensitive business documents must not be sent to public miners without a separate confidential workflow.

## 4. Validator design

The browser-local validator constructs a reference using strict parsing, then independently checks each team's returned rows against it. It computes exact field equality, coverage, source provenance, duplicate/unknown SKU errors and budget/time gates. It records reasons for rejection, not merely a score. The current worker and verifier are deterministic local JavaScript functions; quotes and delivery times are simulated, not measured service usage. The three team roles are conceptual milestones with fixed splits, not independently connected live miners. A production validator would execute pinned contract versions in a separate sandbox, measure actual runtime and cost, and persist signed receipts. The local reference shares a simple normalization specification; it is not evidence of decentralized trust.

**Evaluation cadence:** per delivery for commercial acceptance; periodic hidden benchmark batches for protocol weights. Start with stratified cases (decimal commas, mixed case, stock zero, inconsistent currency, duplicate SKU, deadline and budget constraints). Freeze source and rubric before assignment; validator samples are drawn after version pinning. Use multiple independent validators for disputed or sampled jobs; compare signed results and replay discrepancies. A challenge process freezes contested payments and corrects erroneous scores. Do not reward validators simply for agreement if independent evidence contradicts the majority. Bittensor consensus alone is not proof of commercial truth.

## 5. Business logic and market rationale

| Alternative | Existing strength | TaoWork's proposed initial wedge |
|---|---|---|
| Upwork | Human freelancer discovery and project contracting | Machine-checkable, structured outcomes with less manual coordination |
| NEAR AI Agent Market | Agent job posting, bidding, escrow and autonomous delivery | Catalog-specific multi-stage contracts and field-level proof |
| ROA (SN57) | Bittensor agent job marketplace and real-demand incentives | Explicit team handoffs and deterministic catalog verification |
| Ormas (SN76) | Verified coding outcomes and acceptance tests | Non-code operations workflows, starting with SKU catalog preparation |
| In-house scripts / AI APIs | Often inexpensive and sufficient for stable inputs | Cross-provider competition, reusable acceptance contracts and independent receipts; must prove incremental value |

Competition is real. The advantage is not proven and other products may implement similar capabilities. Public sources reviewed 13 Dec 2026: [NEAR AI Agent Market](https://near.ai/blog/introducing-near-ai-agent-market), [ROA profile](https://bittensor.ai/subnets/57/), [Ormas](https://ormas.ai/), [Ormas protocol](https://github.com/heroncovelabs/ormas-subnet). No claim of a globally unique marketplace.

**Why an open subnet?** Different teams can improve parsers, schema mappings, source tracing and QA independently. Standard acceptance contracts make performance comparable without trusting a single model. Competition is only justified if independent teams improve delivered quality, unit cost or coverage relative to a centralized baseline after verification and coordination overhead. Start with a centralized orchestration service and evaluate that claim before paying to launch a subnet.

**Who pays:** recurring catalog operators and agencies. Initial product is a managed, fixed-price data-preparation service with downloadable import-ready output and an audit trail. Revenue is a service fee, later API plans and enterprise contract tooling. Test pilot prices rather than assert willingness to pay. In the demo $48 order, an accepted $32.64 worker quote yields $3.84 verification reserve, $5.76 gross platform fee and $5.76 refund; platform fee is not profit. Real gross margin must include compute, payments, dispute/refund costs and human review.

**Go-to-market:** recruit 3–5 small catalog agencies or merchants for paid pilots; interview their operators and collect authorized sample files; measure manual baseline vs TaoWork on accuracy, time, cost per accepted record and rework. Recruit workers after repeat demand rather than launch an empty marketplace. Pilot success criteria (targets, not measured results): 100% required-field accuracy on held-out structured tasks, no payout for known invalid output, positive contribution margin and repeat orders. Expand to document processing only when a validated acceptance contract exists.

## 6. System architecture and workflow

```mermaid
flowchart TD
  C[Buyer: authorized source + budget + SLA] --> K[Freeze versioned acceptance contract]
  K --> Q[Bounded qualification contest]
  Q --> M1[Team A: extract / normalize / QA]
  Q --> M2[Team B: extract / normalize / QA]
  M1 --> V[Independent deterministic validator]
  M2 --> V
  V -->|Eligible scores| W[Illustrative miner weight vector]
  W -. Future SDK integration .-> B[Bittensor consensus and emissions]
  V -->|Accepted quote| P[Simulated commercial settlement]
  V -->|No eligible output| R[Full simulated refund]
  P --> D[Verified CSV + audit receipt]
  P --> L[Worker split / verification reserve / fee / refund]
  R --> L
```

Production architecture: authenticated buyer API, versioned contract registry, queue and lease scheduler, miner team gateway, isolated execution/replay workers, validator service, append-only receipt storage, payment-provider adapter, dispute console and Bittensor SDK weight submission. Use separate customer payments and protocol accounts; never expose coldkeys or customer secrets to execution environments. The production full-order lease follows qualification; the local demo deliberately executes both tiny fixture strategies for transparent comparison.

**Reproduced local test result (TW-001):** Atlas 94.58/100, 100% field accuracy, passes all gates; Swift 92.13/100, 92.5% accuracy, fails three price fields. Under the fabricated-price scenario both teams fail and the simulated $48 budget is fully refunded. All nine Node.js automated tests pass. Scores are executable local outputs; quotes and delivery minutes are modeled.

**MVP delivered today:** standalone browser app with job creation, source upload, marketplace filtering, two actual parsing strategies, deterministic verification, adversarial scenarios, calculated ranking and weights, settlement ledger, CSV and JSON exports; all local, no network or funds. Synthetic sample orders, modeled quotes/time, local storage. No AI API, registered Miner, Validator hotkey, escrow or chain transaction is implemented.

**Roadmap:** (1) validate paid catalog pilots and baseline; (2) implement genuine independently operated workers, signed handoffs, sandboxed evaluator and hidden test suite; (3) run Bittensor localnet/testnet integration, measure collusion and quality; (4) only then consider mainnet registration and production payments, subject to security, privacy and commercial feasibility.

**Protocol references:** [Bittensor incentive mechanisms](https://guides.learnbittensor.org/learn/anatomy-of-incentive-mechanism), [Validating in Bittensor](https://guides.learnbittensor.org/validators), [Mining and confidentiality](https://www.bittensor.com/docs/guides/mining). The scoring and business mechanisms above are proposed by TaoWork and are not Bittensor protocol defaults.

---

## 中文路演速读

**一句话：** TaoWork 是面向企业的可验证 AI 工作团队市场。客户购买工作成果，而非模型调用次数；不同矿工团队以统一的验收合同竞争，验证者检查交付质量，合格成果才触发模拟结算。

**为什么是子网：** 同一个明确任务可以由全球独立开发者用不同的模型、算法和工具完成，客观验收后比较质量、成本与速度。不是为了发币建子网，而是开放竞争可能带来持续改进。

**今天能演示：** 发布电商商品目录清洗订单 → 输入原始数据 → 两套真实本地算法运行 → 验证字段、来源、完整性与预算 → 检查失败原因 → 展示模拟权重、团队报酬和退款 → 下载标准 CSV 和审计记录。切换伪造价格、缺行、重复 SKU 可看到拒绝结果。

**商业闭环：** 先面向频繁处理商品目录的商家和代运营机构，按可验收订单收费；后续扩展至其他有明确验收标准的数字业务。协议奖励与客户支付分离，不依赖代币升值来解释盈利。

**区别于竞品：** ROA、Ormas、NEAR 等已具备接单或验收机制；我们的待验证差异化是面向非代码业务的多角色交付、字段级验收合同、证据记录与团队贡献分配。不要宣称全球首创。

**边界：** 本地 MVP 是机制模拟，不是上线子网；两组算法是确定性参考策略，不是真正独立运营的 AI Agent；报价、耗时和奖励均为模拟。主网、真实支付、分布式 Validator、隐藏题库和独立角色服务均列入下一阶段。
