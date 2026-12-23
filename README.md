<div align="center">

# Hi, I'm Rashmi Shaw 👋

**AI Agent Infrastructure & Backend Security Engineer · Python & TypeScript**

*Durable Runtimes · MCP Interoperability · Guardrails & Evals · PostgreSQL / Redis / BullMQ*

<img width="100%" alt="Animated agent command center showing planning, retrieval, authorization, tool execution, verification, and auditing." src="https://raw.githubusercontent.com/musi22/musi22/main/assets/agent-command-center.svg">

I engineer production AI agent backends and safety infrastructure — durable state recovery, credential/SSRF hardening, MCP & OpenTelemetry protocol plumbing, and deterministic agent evaluation systems.

[![Portfolio](https://img.shields.io/badge/Portfolio-rashmishaw.vercel.app-0F172A?style=flat-square&logo=vercel&logoColor=white)](https://rashmishaw.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rashmi%20Shaw-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rashmi-shaw-92b444230)
[![LeetCode](https://img.shields.io/badge/LeetCode-rinki__2005-FFA116?style=flat-square&logo=leetcode&logoColor=white)](https://leetcode.com/u/rinki_2005/)
[![GitHub](https://img.shields.io/badge/GitHub-musi22-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/musi22)

**Open to Founding Engineer, Applied AI Infrastructure, and Backend Engineering roles / paid trials (Remote / India).**

</div>

---

## 🛠️ Verified Open-Source Contributions

### Merged Upstream

| Project | Contribution | Scope & Impact |
|---|---|---|
| [**comet-ml/opik**](https://github.com/comet-ml/opik/pull/10331) | Async & sync generator span cancellation (`#10331`) | Finalized tracked OTel/Opik generator spans on `BaseException` / `asyncio.CancelledError` without leaking partial traces or popping caller spans |
| [**temporalio/samples-python**](https://github.com/temporalio/samples-python/pull/368) | Durable LangGraph HITL sample (`#368`) | Added human-in-the-loop feedback pause/resume workflow to Temporal's LangGraph Functional API sample |
| [**srpadmanabhuni/agentest**](https://github.com/srpadmanabhuni/agentest/pulls?q=is%3Apr+author%3Amusi22+is%3Amerged) | 5 merged evaluation & standards PRs (`#851`, `#852`, `#931`, `#932`, `#1058`) | Fixed `X-001` `N of M` claim parsing, `X-003` missing-reason gating, `T1-005` recovery target equivalence, and Spanish/Portuguese claim detectors |
| [**hashgraph-online/hol-guard**](https://github.com/hashgraph-online/hol-guard/pull/10578) | `MCPShield` trust profile & tests (`#10578`) | Added verified MCP server trust contract and deny/approval policy tests (approved by `@kantorcodes`) |
| [**Ergynta/ergynta**](https://github.com/Ergynta/ergynta/pulls?q=is%3Apr+author%3Amusi22+is%3Amerged) | Core CI & worker lifecycle v2 (`#48`, `#49`) | Fixed Core image CI publishing and implemented Core/Reference worker distribution |

### Selected Active Infrastructure PRs (Under Review)

- **Security & Auth Isolation:** [`BerriAI/litellm#42210`](https://github.com/BerriAI/litellm/pull/42210) (scope Anthropic OAuth tokens strictly to official API hosts & explicit loopback opt-ins) · [`Abilityai/trinity#5328`](https://github.com/Abilityai/trinity/pull/5328) & [`#5347`](https://github.com/Abilityai/trinity/pull/5347) (prevent visitor-turn privilege escalation & schedule bypass)
- **Evaluations & Benchmarks:** [`confident-ai/deepeval#4167`](https://github.com/confident-ai/deepeval/pull/4167) (OASIS SARIF v2.1.0 LLM red-team security export with CVSS severity mapping) · [`#4130`](https://github.com/confident-ai/deepeval/pull/4130) (`FaithfulnessMetric` full retrieval context verdicts) · [`openbenchmarks-labs/OB-Company-Search-Multi-Turn#31`](https://github.com/openbenchmarks-labs/OB-Company-Search-Multi-Turn/pull/31) · [`OB-Company-News#35`](https://github.com/openbenchmarks-labs/OB-Company-News/pull/35)
- **MCP, Observability & Cross-Provider Tooling:** [`crewAIInc/crewAI#10639`](https://github.com/crewAIInc/crewAI/pull/10639) (MCP resources & RFC 6570 URI-template filtering) · [`traceloop/openllmetry#4894`](https://github.com/traceloop/openllmetry/pull/4894) (OTel MCP/GenAI semantic conventions & URI credential stripping) · [`pipecat-ai/pipecat#7332`](https://github.com/pipecat-ai/pipecat/pull/7332) (MCP session cleanup on post-ready cancellation) · [`supermemoryai/llm-bridge#17`](https://github.com/supermemoryai/llm-bridge/pull/17) (bidirectional OpenAI / Anthropic / Gemini tool translation)

---

## 🚀 Featured Systems

### 🛡️ [WhatsApp Site Ingest Guard](https://github.com/musi22/whatsapp-site-ingest-guard)

An idempotent, causally ordered WhatsApp ingestion pipeline and inventory/revenue-leakage ledger verified end-to-end against PostgreSQL 16 + Redis 7 + BullMQ.

- Enforces `(tenant_id, provider_message_id)` deduplication, `pg_advisory_xact_lock` + `SELECT ... FOR UPDATE`, fenced session epochs, and `SAVEPOINT`-isolated causal reorder buffering (`REORDER_WINDOW_MS`).
- Verifies strict hex HMAC-SHA256 webhook signatures, `timingSafeEqual` tenant Bearer auth, and SSRF-safe URL validation.

`TypeScript` `PostgreSQL` `Redis` `BullMQ` `Zod` `Docker` `Vitest`

---

### 🔄 [Gravity Job Scout Durable Runtime](https://github.com/musi22/gravity-job-scout-durable-runtime)

A crash-recoverable LangGraph agent runtime with cryptographic human-in-the-loop (HITL) approval binding and an idempotent PostgreSQL outbox.

- Built a custom `PostgresCheckpointSaver(BaseCheckpointSaver)` persisting LangGraph `interrupt()` checkpoints across worker crashes and restarts (`SKIPPED_DUPLICATE` on replay).
- Hardened against SSRF (blocking localhost, RFC1918, `169.254.169.254`, IPv4-mapped IPv6) and approval TOCTOU tampering via SHA-256 payload digests and `hmac.compare_digest`.

`Python` `LangGraph` `FastAPI` `PostgreSQL` `Pydantic` `Docker` `Pytest`

---

### 🔐 [Enterprise Agent Trust Platform](https://github.com/musi22/enterprise-agent-trust-platform)

[Live console](https://enterprise-ai-web-production.up.railway.app) · [API docs](https://enterprise-ai-api-production.up.railway.app/docs) · [Source](https://github.com/musi22/enterprise-agent-trust-platform)

A policy-enforced execution and evaluation layer for commerce agents with traceable audit evidence.

- Designed a **9-node LangGraph state machine** separating planning, authorization, execution, validation, recovery, evidence, and completion.
- Added RBAC and tenant boundaries, human approval gates, idempotent writes, bounded retries, and a **SHA-256 hash-chain audit ledger**.

`Python` `LangGraph` `FastAPI` `Async SQLAlchemy` `PostgreSQL` `Redis` `Next.js` `Kafka/Redpanda` `Docker`

---

### ⚡ [StreamAlpha](https://github.com/musi22/StreamAlpha) & 💰 [RevenueGuard](https://github.com/musi22/RevenueGuard) & 🧠 [NexusAgent](https://github.com/musi22/nexus_ai)

- **[StreamAlpha](https://github.com/musi22/StreamAlpha):** Event-driven streaming analytics & AI copilot (**market feed → Kafka/Redpanda → FastAPI → Redis/PostgreSQL → WebSockets → browser**) with WebAssembly workers, backpressure controls, and Prometheus/Grafana metrics.
- **[RevenueGuard](https://github.com/musi22/RevenueGuard):** Policy-bounded recovery system with deterministic leakage detection, Expected Recovery Value scoring, HITL approvals, and control/treatment attribution.
- **[NexusAgent](https://github.com/musi22/nexus_ai):** Multi-agent hybrid RAG platform (**planner → Qdrant + Elasticsearch RRF → verification → cited synthesis**) with RBAC.

---

## 🧭 From Prompt to Proof

<p align="center">
  <img width="100%" alt="Animated agent workflow moving from a user request through planning, guardrails, tools, and verified evidence." src="https://raw.githubusercontent.com/musi22/musi22/main/assets/agent-system-flow.svg">
</p>

## 🧰 Technical Stack

| AI Infrastructure & Protocols | Backend, Data & Security | Testing, Ops & Delivery |
|---|---|---|
| LangGraph, MCP (Resources/Tools/Auth), OpenTelemetry GenAI Semconv, RAG (Qdrant + Elasticsearch), DeepEval | Python, TypeScript, FastAPI, PostgreSQL (`FOR UPDATE` / advisory locks / outbox), Redis, BullMQ, Kafka/Redpanda | Pytest, Vitest, Ruff, Mypy/Pyright, Docker, GitHub Actions, Prometheus, Grafana |

**Foundation:** B.Tech in Computer Engineering — focused on building AI infrastructure that holds up under failure, concurrency, and adversarial inputs.

---

<div align="center">

### Building AI systems that work beyond the demo. ⚡

[Portfolio](https://rashmishaw.vercel.app) · [LinkedIn](https://www.linkedin.com/in/rashmi-shaw-92b444230) · [GitHub](https://github.com/musi22) · [LeetCode](https://leetcode.com/u/rinki_2005/)

</div>
