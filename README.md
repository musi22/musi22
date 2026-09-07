<div align="center">

<img width="100%" alt="Rashmi Shaw — AI and backend engineer" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0D1117,50:1F6FEB,100:8250DF&amp;height=180&amp;section=header&amp;text=Rashmi%20Shaw&amp;fontSize=42&amp;fontColor=FFFFFF&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=AI%20%2F%20Backend%20Engineer%20%C2%B7%20Agent%20Systems&amp;descSize=18&amp;descAlignY=58">

# Hi, I'm Rashmi Shaw 👋

**AI / Backend Engineer · Agent Systems · RAG · Distributed Systems**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=20&amp;duration=2300&amp;pause=900&amp;color=58A6FF&amp;center=true&amp;vCenter=true&amp;repeat=true&amp;letterSpacing=1px&amp;width=760&amp;height=45&amp;lines=Building+trustworthy+agent+systems;Engineering+event-driven+backends;Grounding+RAG+with+verification;Shipping+AI+beyond+the+demo">
  <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=20&amp;duration=2300&amp;pause=900&amp;color=0969DA&amp;center=true&amp;vCenter=true&amp;repeat=true&amp;letterSpacing=1px&amp;width=760&amp;height=45&amp;lines=Building+trustworthy+agent+systems;Engineering+event-driven+backends;Grounding+RAG+with+verification;Shipping+AI+beyond+the+demo">
  <img alt="Animated highlights: Building trustworthy agent systems; engineering event-driven backends; grounding RAG with verification; shipping AI beyond the demo." src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=20&amp;duration=2300&amp;pause=900&amp;color=0969DA&amp;center=true&amp;vCenter=true&amp;repeat=true&amp;letterSpacing=1px&amp;width=760&amp;height=45&amp;lines=Building+trustworthy+agent+systems;Engineering+event-driven+backends;Grounding+RAG+with+verification;Shipping+AI+beyond+the+demo">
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
- **End-to-end ownership:** Data models, APIs, orchestration, frontend, testing, observability, and deployment.
- **Foundation:** B.Tech in Computer Engineering, with a focus on secure, dependable systems built for production.

## ✨ Engineering focus

| Trustworthy AI | Intelligent backends | Product delivery |
|:---:|:---:|:---:|
| Guardrails, approvals, evaluation, and auditability | Event-driven APIs, streaming pipelines, retrieval, and durable data | Architecture, implementation, testing, telemetry, and deployment |

---

## 🚀 Featured systems

### 🛡️ [Enterprise Agent Trust Platform](https://github.com/musi22/enterprise-agent-trust-platform)

[Live console](https://enterprise-ai-web-production.up.railway.app) · [API docs](https://enterprise-ai-api-production.up.railway.app/docs) · [Source](https://github.com/musi22/enterprise-agent-trust-platform)

A production-style trust and evaluation layer for commerce agents, with policy-enforced execution and traceable evidence.

- Designed a **9-node LangGraph state machine** separating planning, authorization, execution, validation, recovery, evidence, and completion.
- Added RBAC and tenant boundaries, human approval for high-risk actions, idempotent writes, bounded retries, and a **SHA-256 hash-chain audit ledger**.
- Engineered a governed execution path that validates permissions, requires approval for sensitive actions, and records tamper-evident evidence.

`Python` `LangGraph` `FastAPI` `Async SQLAlchemy` `PostgreSQL` `Redis` `Next.js` `Kafka/Redpanda` `Docker`

---

### ⚡ [StreamAlpha](https://github.com/musi22/StreamAlpha)

An event-driven market analytics platform and quantitative AI copilot delivering live insights to the browser.

- Built the full path: **market feed → Kafka/Redpanda → FastAPI → Redis/PostgreSQL → WebSockets → browser**.
- Built a resilient streaming pipeline with WebAssembly workers, explicit backpressure controls, and Prometheus/Grafana observability.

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

## 🧭 From prompt to proof

<p align="center">
  <img width="100%" alt="Animated agent workflow moving from a user request through planning, guardrails, tools, and verified evidence." src="https://raw.githubusercontent.com/musi22/musi22/main/assets/agent-system-flow.svg">
</p>

## 🧰 Technical focus

| AI and agents | Backend and data | Systems and delivery |
|---|---|---|
| LangGraph, RAG, tool calling, evaluation, retrieval verification | Python, FastAPI, SQLAlchemy, PostgreSQL, Redis, Qdrant, Elasticsearch | Kafka/Redpanda, WebSockets, Docker, Prometheus, Grafana, GitHub Actions |

---

<div align="center">

### Building AI systems that work beyond the demo. ⚡

[Let's connect](https://www.linkedin.com/in/rashmi-shaw-92b444230) · [Explore my projects](https://github.com/musi22) · [LeetCode](https://leetcode.com/u/rinki_2005/)

</div>

