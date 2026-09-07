<div align="center">

# Hi, I'm Rashmi Shaw 👋

**AI / Backend Engineer · Agent Systems · RAG · Distributed Systems**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=20&amp;duration=2800&amp;pause=700&amp;color=58A6FF&amp;center=true&amp;vCenter=true&amp;repeat=false&amp;width=760&amp;height=45&amp;lines=Building+trustworthy+AI+agents;Engineering+scalable+backend+systems;Turning+research+into+production">
  <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=20&amp;duration=2800&amp;pause=700&amp;color=0969DA&amp;center=true&amp;vCenter=true&amp;repeat=false&amp;width=760&amp;height=45&amp;lines=Building+trustworthy+AI+agents;Engineering+scalable+backend+systems;Turning+research+into+production">
  <img alt="Animated highlights: Building trustworthy AI agents; engineering scalable backend systems; turning research into production." src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=20&amp;duration=2800&amp;pause=700&amp;color=0969DA&amp;center=true&amp;vCenter=true&amp;repeat=false&amp;width=760&amp;height=45&amp;lines=Building+trustworthy+AI+agents;Engineering+scalable+backend+systems;Turning+research+into+production">
</picture>

I build production-minded AI systems where models work with tools, policies, databases, and streaming infrastructure — with the safeguards and evidence needed to trust them.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rashmi%20Shaw-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rashmi-shaw-92b444230)
[![LeetCode](https://img.shields.io/badge/LeetCode-rinki__2005-FFA116?style=flat-square&logo=leetcode&logoColor=white)](https://leetcode.com/u/rinki_2005/)
[![GitHub](https://img.shields.io/badge/GitHub-musi22-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/musi22)

**Open to AI Software, Applied AI, Backend, GenAI / LLM, and Agent Systems roles.**

</div>

---

## 👩‍💻 What I bring

- **Agent engineering:** LangGraph workflows, tool calling, deterministic authorization, human approvals, retrieval verification, evaluation gates, and audit trails.
- **Backend and distributed systems:** FastAPI services backed by PostgreSQL, Redis, Kafka/Redpanda, WebSockets, vector databases, and search infrastructure.
- **End-to-end ownership:** Data model, API, orchestration, frontend, tests, observability, benchmarks, and deployment.
- **Foundation:** B.Tech in Computer Engineering, with a focus on systems that are measurable, secure, and useful in production.

## 📊 Proof at a glance

| Reliable agents | Real-time systems | Production scope |
|:---:|:---:|:---:|
| **100% task success** and **0% unauthorized actions** across 20 seeded scenarios | **10,000 events/sec**, **17.09 ms p95**, and zero dropped events in a repository load benchmark | Agents, APIs, databases, UI, evaluation, telemetry, tests, and deployment |

<sub>Benchmarks above are reproducible, repository-reported test results; the project links below include the implementation and evidence.</sub>

---

## 🚀 Featured systems

### 🛡️ [Enterprise Agent Trust Platform](https://github.com/musi22/enterprise-agent-trust-platform)

[Live console](https://enterprise-ai-web-production.up.railway.app) · [API docs](https://enterprise-ai-api-production.up.railway.app/docs) · [Source](https://github.com/musi22/enterprise-agent-trust-platform)

A production-style reliability and evaluation platform comparing an unprotected commerce agent with a governed architecture.

- Designed a **9-node LangGraph state machine** separating planning, authorization, execution, validation, recovery, evidence, and completion.
- Added RBAC and tenant boundaries, human approval for high-risk actions, idempotent writes, bounded retries, and a **SHA-256 hash-chain audit ledger**.
- Across 20 seeded repository scenarios, the guarded agent achieved **100% task success vs 60% for the baseline**, with **0% unauthorized actions**.

`Python` `LangGraph` `FastAPI` `Async SQLAlchemy` `PostgreSQL` `Redis` `Next.js` `Kafka/Redpanda` `Docker`

---

### ⚡ [StreamAlpha](https://github.com/musi22/StreamAlpha)

An event-driven market analytics platform and quantitative AI copilot built for high-frequency, browser-delivered updates.

- Built the full path: **market feed → Kafka/Redpanda → FastAPI → Redis/PostgreSQL → WebSockets → browser**.
- Moved FINOS Perspective WebAssembly processing off the main thread and added Prometheus/Grafana telemetry plus explicit backpressure handling.
- The repository load benchmark sustained **10,000 events/sec at 17.09 ms p95 with zero dropped events**.

`Python` `FastAPI` `Kafka` `WebSockets` `Redis` `PostgreSQL` `Next.js` `TypeScript` `WebAssembly`

---

### 💰 [RevenueGuard](https://github.com/musi22/RevenueGuard)

A policy-bounded recovery system for payment failures, abandoned carts, churn, and high-value refund disputes.

- Routes events through deterministic leakage detection, **Expected Recovery Value** scoring, a LangGraph recovery agent, and hard business-policy checks.
- Uses role-based access, idempotent tools, and human approval before risky concessions can execute.
- Measures incremental impact with deterministic control/treatment assignment instead of crediting the agent for organic recoveries.

`Python` `FastAPI` `LangGraph` `SQLAlchemy` `Pydantic` `PostgreSQL` `Next.js`

---

### 🧠 [NexusAgent](https://github.com/musi22/nexus_ai)

A multi-agent RAG platform that turns code, tickets, documents, chat, and PDFs into grounded answers with citations.

- Orchestrates **planner → hybrid retrieval → verification → synthesis** with LangGraph.
- Combines Qdrant semantic retrieval and Elasticsearch keyword search using Reciprocal Rank Fusion.
- Streams cited answers and includes connector workflows plus Admin/Manager/User access controls.

`Python` `LangGraph` `FastAPI` `Qdrant` `Elasticsearch` `PostgreSQL` `Redis` `Next.js` `TypeScript`

---

## 🧭 How I engineer reliable AI

```mermaid
flowchart LR
    A["LLM / Agent"] --> B["Plan and orchestrate"]
    B --> C{"Authorize"}
    C -->|Allowed| D["Typed tools and APIs"]
    C -->|High risk| E["Human approval"]
    E --> D
    D --> F[("Durable state")]
    D --> G["Evaluation, traces, and audit"]
```

## 🧰 Technical focus

| AI and agents | Backend and data | Systems and delivery |
|---|---|---|
| LangGraph, RAG, tool calling, evaluation, retrieval verification | Python, FastAPI, SQLAlchemy, PostgreSQL, Redis, Qdrant, Elasticsearch | Kafka/Redpanda, WebSockets, Docker, Prometheus, Grafana, GitHub Actions |

---

<div align="center">

### Building AI systems that work beyond the demo. ⚡

[Let's connect](https://www.linkedin.com/in/rashmi-shaw-92b444230) · [Explore my projects](https://github.com/musi22) · [LeetCode](https://leetcode.com/u/rinki_2005/)

</div>

