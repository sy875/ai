# 🚀 AI Project Architect 

> **Transforming Project Management from Reactive Tracking to Predictive, AI-Orchestrated Execution**

---

## 1. The Problem

| Pain Point | Impact |
|:---|:---|
| **Missed Deadlines** | 70% of software projects miss their original deadline |
| **Resource Blindness** | Managers discover overallocation *after* burnout happens |
| **Manual Testing Bottleneck** | QA teams spend 40% of time on repetitive sanity checks |
| **No Feedback Loop** | Test results live in separate tools, disconnected from dev workflow |

> [!IMPORTANT]
> Today's project management tools are **dashboards, not decision-makers**. They show you what happened — not what *will* happen or what to *do about it*.

---

## 2. The Solution — AI Project Architect

An **autonomous AI agent** embedded directly into our Planner platform that:

1. **Predicts** project deadlines using historical velocity data
2. **Optimizes** resource utilization across all projects in real-time
3. **Automates** basic testing via MCP integration with Playwright
4. **Writes** test reports directly into task descriptions
5. **Notifies** developers and routes approvals for manual QA

---

## 3. AI Model Pricing & Infrastructure Costs

### 3.0 What Each Tool Does — Plain English Guide

Before diving into pricing, here's what every piece of the stack does and **why we need it**:

| Tool | Category | What It Does | Real-World Analogy |
|:---|:---|:---|:---|
| **Gemini 2.5 Pro** | 🧠 LLM (Brain) | The AI's brain — reads task data, reasons about deadlines, generates test plans, writes reports. Handles all complex thinking. | A senior project manager who reads everything, thinks deeply, and gives recommendations |
| **Gemini 2.5 Flash** | 🧠 LLM (Fast Brain) | A lighter, faster, cheaper version of the brain — used for simple tasks like formatting notifications, summarizing comments, quick classifications. | A junior assistant who handles routine paperwork quickly |
| **Gemini 2.5 Flash-Lite** | 🧠 LLM (Micro Brain) | The cheapest model — only used for tiny decisions like "is this a bug or a feature?" or "which team does this belong to?" | An intern sorting mail into the right folders |
| **Google text-embedding-004** | 🔢 Embedding Model | Converts text (task titles, descriptions, comments) into numerical vectors so the AI can search for "similar" past tasks. Without this, the AI has no memory of past work. | A librarian who tags every book so you can find related ones instantly |
| **pgvector** | 📦 Vector Database | Stores those numerical vectors inside your existing PostgreSQL database. When the AI asks "show me tasks similar to this one", pgvector finds them in milliseconds. | The library shelves where all tagged books are organized |
| **Neo4j** | 🕸️ Knowledge Graph | Maps **relationships** between people, tasks, projects, and skills as a connected graph. Answers questions like "if Alice is sick, which tasks across ALL projects are blocked?" — something SQL databases struggle with. | A giant whiteboard with strings connecting every person, task, and dependency |
| **LangGraph.js** | 🔄 Agent Orchestrator | Controls the AI agent's workflow as a state machine — "first fetch data, then analyze, then run tests, then write report, then notify developer." Without this, the AI is just a chatbot with no structured workflow. | A flowchart that the AI follows step-by-step, with loops and decision points |
| **Playwright** | 🧪 Testing Engine | A browser automation tool — the AI uses it to actually open your app in a real browser, click buttons, fill forms, and check if things work. This is how automated testing happens. | A robot that sits at a computer and clicks through your app like a real user |
| **MCP (Model Context Protocol)** | 🔌 Tool Connector | The universal "USB-C" standard that lets the AI agent talk to external tools (Playwright, your database, Git). Without MCP, you'd write custom integrations for every tool. | A universal adapter that lets the AI plug into any tool using one standard protocol |
| **Langfuse** | 📊 AI Observability | Tracks every AI decision — what the agent thought, which tools it called, how long it took, whether the output was good. Essential for debugging and improving the AI over time. | A black-box flight recorder for your AI — replay any decision to understand what happened |
| **Railway** | ☁️ Cloud Hosting | Runs your NestJS backend, Next.js frontend, and PostgreSQL database in the cloud. Pay-per-use, no server management needed. | Renting a server room that auto-scales and bills by the minute |
| **Cloudflare** | 🌐 Domain + CDN | Provides your custom domain (e.g., `app.planner.ai`), free SSL certificates, and a global CDN to make your app fast worldwide. | Your app's street address + a delivery network that serves it from the nearest location |

> [!NOTE]
> **Cost**: The key insight is that **most of these tools are open-source (₹0)**. The only recurring paid costs are: **(1)** the AI brain (Gemini API), **(2)** the hosting (Railway), and optionally **(3)** Neo4j for advanced graph queries at scale. Everything else — Playwright, LangGraph, pgvector, MCP — is MIT-licensed and free forever.

---

### 3.1 LLM API Pricing (Per 1 Million Tokens)

| Model | Input Cost | Output Cost | Context Window | Our Usage |
|:---|:---|:---|:---|:---|
| **Gemini 2.5 Pro** ⭐ | $1.25 | $10.00 | 1M tokens | Primary — reasoning, planning, test generation |
| **Gemini 2.5 Flash** | $0.30 | $2.50 | 1M tokens | Lightweight — summaries, notifications, embeddings routing |
| **Gemini 2.5 Flash-Lite** | $0.10 | $0.40 | — | Ultra-cheap — classification, intent detection |
| GPT-4o (comparison) | $5.00 | $15.00 | 128K tokens | ❌ 4x more expensive |
| Claude Sonnet 4 (comparison) | $3.00 | $15.00 | 200K tokens | ❌ 2.4x more expensive |

> [!TIP]
> **Cost Optimization Levers:**
> - **Context Caching**: Up to 90% savings on repeated project context (Gemini native feature)
> - **Batch API**: 50% discount for non-urgent operations (nightly reports, bulk analysis)
> - **Flash-Lite routing**: Use cheapest model for simple tasks (intent detection, label classification)

### 3.2 Embedding Model Pricing

| Model | Cost per 1M Tokens | Dimensions | Our Usage |
|:---|:---|:---|:---|
| **Google text-embedding-004** ⭐ | **FREE** (generous free tier) | 768 | All task/comment embeddings |
| OpenAI text-embedding-3-small | $0.02 | 1536 | ❌ Not needed |
| Cohere embed-v3 | $0.10 | 1024 | ❌ Not needed |

> [!NOTE]
> Google's free tier covers ~1,500 requests/minute — more than sufficient for a PM tool with thousands of tasks. Zero embedding cost in development AND early production.

### 3.3 Infrastructure Costs — Development Environment

| Service | Tier | Monthly Cost | Notes |
|:---|:---|:---|:---|
| **Railway** (NestJS + Next.js + PostgreSQL) | Hobby | **$5** | $5 included credits, sufficient for dev |
| **PostgreSQL + pgvector** | Included in Railway | **$0** | pgvector is a free PostgreSQL extension |
| **Neo4j Aura** | Free Tier | **$0** | 200K nodes, 400K relationships — enough for dev |
| **Gemini API** | Free Tier | **$0** | Google AI Studio free tier with rate limits |
| **Langfuse** (Observability) | Hobby | **$0** | 50K units/month, 30-day retention |
| **Playwright** | Open Source | **$0** | MIT licensed, no cost |
| **LangGraph.js** | Open Source | **$0** | MIT licensed, no cost |
| | | | |
| **💰 Total Dev Environment** | | **~$5/month** | |

### 3.4 Infrastructure Costs — Production Environment

#### 🎯 Tier 0: Starter Production (10–15 users, 1–3 teams) — All Paid, No Free Tiers

> [!IMPORTANT]
> **All services on paid plans.** No reliance on free tiers — guaranteed SLAs, no rate-limit surprises, production-grade reliability from day one.

| Service | Tier | Monthly Cost (USD) | Monthly Cost (₹) | Notes |
|:---|:---|:---|:---|:---|
| **Railway** (NestJS + Next.js + PostgreSQL) | **Pro** | **$20** + ~$15 usage | **~₹2,900** | Pro plan with $20 included credits |
| **PostgreSQL + pgvector** | Railway included | **$0** | **₹0** | pgvector is a free PostgreSQL extension (not a service) |
| **Neo4j Aura** | **Professional (1GB)** | **$65** | **~₹5,400** | Paid — unlimited DBs, daily backups, no auto-pause |
| **Gemini 2.5 Pro API** | **Pay-as-you-go** | **~$8–15** | **~₹670–1,250** | ~15–25 agent runs/day × 30 days, paid rate |
| **Gemini 2.5 Flash API** | **Pay-as-you-go** | **~$3–5** | **~₹250–420** | Summaries, notifications, lightweight tasks |
| **Google text-embedding-004** | **Pay-as-you-go** | **~$1–2** | **~₹85–170** | ~5K embeddings/month at this scale |
| **Langfuse Cloud** | **Core (Paid)** | **$29** | **~₹2,400** | 100K units, 90-day retention, unlimited users |
| **Playwright** | Open Source (MIT) | **$0** | **₹0** | No paid tier exists — open source only |
| **LangGraph.js** | Open Source (MIT) | **$0** | **₹0** | No paid tier exists — open source only |
| **Domain + SSL** | Cloudflare | **~$1/mo** | **~₹85** | Annual domain ÷ 12 |
| | | | | |
| **💰 Total Tier 0 (All Paid)** | | **~$142–152/month** | **~₹11,800–12,700/month** | |

> [!WARNING]
> **Cost Reality Check**: With ALL paid tiers for 10–15 users, the minimum viable monthly cost is **~₹12,000/month (~$145 USD)**. The biggest cost driver is **Neo4j Professional at ₹5,400/month** — this is the cheapest paid tier available.
>
> **To bring it closer to ₹3–4K/month**, the only option is to replace Neo4j with a **self-hosted graph solution** or use PostgreSQL recursive queries for relationship traversal instead:

#### 💡 Alternative: No Neo4j (₹3–4K Budget Target)

| Service | Tier | Monthly Cost (USD) | Monthly Cost (₹) | Notes |
|:---|:---|:---|:---|:---|
| **Railway** (Full Stack + PostgreSQL) | **Pro** | **$20** + ~$15 usage | **~₹2,900** | NestJS + Next.js + PostgreSQL with pgvector |
| **Gemini 2.5 Pro API** | **Pay-as-you-go** | **~$8–15** | **~₹670–1,250** | Paid, reliable, no rate limits |
| **Gemini 2.5 Flash API** | **Pay-as-you-go** | **~$3–5** | **~₹250–420** | Paid lightweight model |
| **Google text-embedding-004** | **Pay-as-you-go** | **~$1–2** | **~₹85–170** | Paid embeddings |
| **Graph queries** | **PostgreSQL (recursive CTEs)** | **$0** | **₹0** | Replace Neo4j with SQL-based graph traversal |
| **Langfuse** | **Self-hosted (Docker on Railway)** | **~$5** | **~₹420** | Open-source, runs on same Railway account |
| **Playwright + LangGraph** | Open Source | **$0** | **₹0** | MIT licensed |
| | | | | |
| **💰 Total (₹3–4K Target)** | | **~$37–42/month** | **~₹3,100–3,500/month** | ✅ Within ₹3–4K budget |

> [!TIP]
> **How to hit ₹3–4K with all paid LLM:**
> - **Drop Neo4j** → Use PostgreSQL recursive CTEs + materialized views for dependency graphs (your existing Prisma schema already supports `parentId` relations)
> - **Self-host Langfuse** → Docker container on Railway (~₹420/mo vs ₹2,400/mo for Cloud)
> - **LLM is fully paid** → Gemini Pay-as-you-go at ~₹1,000–1,700/mo for 15 users
> - **Trade-off**: You lose Neo4j's native graph queries, but PostgreSQL handles simple relationship traversal fine at this scale. Upgrade to Neo4j when you hit 50+ users

---

#### Tier 1: Early Production (50–500 users, ~10–50 teams)

| Service | Tier | Monthly Cost | Notes |
|:---|:---|:---|:---|
| **Railway** (NestJS API) | Pro | **$20** + ~$25 usage | 1 vCPU, 1GB RAM |
| **Railway** (Next.js Frontend) | Pro | included | Shares Pro plan credits |
| **Railway** (PostgreSQL + pgvector) | Persistent Volume | **~$20** | 2GB RAM, 10GB storage |
| **Neo4j Aura** | Professional (1GB) | **~$65** | 1GB RAM, unlimited DBs |
| **Gemini 2.5 Pro API** | Pay-as-you-go | **~$50–100** | ~50–100 agent runs/day |
| **Gemini 2.5 Flash API** | Pay-as-you-go | **~$15–30** | Summaries, notifications |
| **Langfuse Cloud** | Core | **$29** | 100K units, 90-day retention |
| **Domain + SSL** | — | **~$15** | Cloudflare / custom domain |
| | | | |
| **💰 Total Tier 1** | | **~$240–305/month (~₹20K–25K)** | |

---

#### Tier 2: Growth Production (500–5,000 users, ~500 teams)

| Service | Tier | Monthly Cost | Notes |
|:---|:---|:---|:---|
| **Railway / AWS** (Backend cluster) | Scaled | **~$150** | 2+ vCPUs, 4GB RAM, load balancing |
| **Railway / Vercel** (Frontend) | Pro | **~$40** | Edge CDN, serverless |
| **PostgreSQL + pgvector** (Managed) | Supabase / RDS | **~$75** | 4GB RAM, 50GB storage, backups |
| **Neo4j Aura** | Business Critical (2GB) | **~$290** | HA, 99.95% SLA, multi-zone |
| **Gemini 2.5 Pro API** | Pay-as-you-go | **~$300–500** | ~500–1000 agent runs/day |
| **Gemini 2.5 Flash API** | Pay-as-you-go | **~$80–150** | High-volume lightweight tasks |
| **Langfuse Cloud** | Pro | **$199** | SOC2 compliance, 3yr retention |
| **Monitoring / Misc** | — | **~$50** | Sentry, uptime monitoring |
| | | | |
| **💰 Total Tier 2** | | **~$1,200–1,450/month (~₹1–1.2L)** | |

### 3.5 Estimated AI Cost Per Agent Action

| Agent Action | Models Used | Estimated Tokens | Cost Per Action |
|:---|:---|:---|:---|
| **Deadline Prediction** | Pro (reasoning) + Flash (summary) | ~8K in / ~2K out | ~$0.03 (~₹2.5) |
| **Resource Utilization Analysis** | Pro (analysis) | ~12K in / ~3K out | ~$0.05 (~₹4.2) |
| **Test Plan Generation** | Pro (planning) | ~6K in / ~4K out | ~$0.05 (~₹4.2) |
| **Test Report Formatting** | Flash (formatting) | ~3K in / ~2K out | ~$0.006 (~₹0.5) |
| **Notification Summary** | Flash-Lite (simple) | ~500 in / ~200 out | ~$0.0001 (~₹0.01) |
| | | | |
| **Full Pipeline (end-to-end)** | Pro + Flash + Lite | ~30K in / ~12K out | **~$0.15 (~₹12.5)** |

> [!NOTE]
> **Tier 0 (10-15 users): AI costs are ₹0/month** because Gemini Free Tier covers all usage at this scale. You only start paying for API calls when you exceed 25 requests/minute — which a 15-person team will never hit.

> [!IMPORTANT]
> **Unit Economics at Scale (Tier 1+)**: At ₹12.5 per full agent run and 20 runs/team/day, the AI cost per team is **~₹7,500/month**. With a Business plan at ₹2,000/user/mo (avg 5 users/team = ₹10,000/team/mo), **we maintain ~25% gross margin on AI costs alone** — before infrastructure optimizations like caching.

### 3.6 Cost Trajectory & Optimization Roadmap

```mermaid
graph LR
    subgraph "Month 1-3 (Dev)"
        D["~₹420/mo ($5)"]
    end
    subgraph "Month 4-6 (Tier 0)"
        T0["~₹1,500/mo ($18)"]
    end
    subgraph "Month 7-12 (Tier 1)"
        T1["~₹20K/mo ($240)"]
    end
    subgraph "Year 2 (Tier 2)"
        T2["~₹1.2L/mo ($1,400)"]
    end

    D -->|Launch with 10-15 users| T0
    T0 -->|Scale to 50+ teams| T1
    T1 -->|Scale to 500 teams| T2

    style D fill:#22c55e,color:#fff
    style T0 fill:#06b6d4,color:#fff
    style T1 fill:#f59e0b,color:#fff
    style T2 fill:#ef4444,color:#fff
```

| Optimization | Savings | When to Apply |
|:---|:---|:---|
| **Gemini Free Tier** (Tier 0) | 100% — zero AI cost | Day 1 (10-15 users) |
| **Neo4j Free Tier** (Tier 0) | 100% — zero graph DB cost | Day 1 (10-15 users) |
| **Context Caching** (Gemini) | Up to 90% on repeated context | Tier 1+ |
| **Batch API** for nightly reports | 50% on batch operations | Tier 1+ |
| **Flash-Lite routing** for simple tasks | 12x cheaper than Pro | Day 1 |
| **pgvector** (no separate vector DB) | ₹0 vs ₹6K+/mo for Pinecone | Day 1 |
| **Self-host Langfuse** at scale | Save ₹17K/mo at 1000+ teams | Year 2+ |
| **Migrate Neo4j to self-hosted** | Save ₹17K+/mo at scale | Year 2+ |

---

## 4. High-Level System Architecture

```mermaid
graph TB
    subgraph "🖥️ Planner Platform (Existing)"
        FE["Next.js Frontend"]
        BE["NestJS Backend"]
        DB[(PostgreSQL + Prisma)]
        NOTIF["Notification Service (SSE)"]
    end

    subgraph "🧠 AI Agent Layer (New)"
        ORCH["LangGraph Orchestrator"]
        LLM["Gemini 2.5 Pro"]
        RAG["RAG Pipeline"]
        KG["Knowledge Graph (Neo4j)"]
        VDB[(pgvector - Embeddings)]
    end

    subgraph "🔧 MCP Tool Layer"
        MCP_PM["Planner MCP Server"]
        MCP_TEST["Playwright MCP Server"]
        MCP_GIT["Git MCP Server"]
    end

    subgraph "🧪 Testing Infrastructure"
        PW["Playwright Engine"]
        TR["Test Report Generator"]
    end

    FE <-->|REST API| BE
    BE <-->|Prisma ORM| DB
    BE -->|SSE| NOTIF

    BE <-->|Agent API| ORCH
    ORCH <-->|Inference| LLM
    ORCH <-->|Context Retrieval| RAG
    RAG <-->|Semantic Search| VDB
    RAG <-->|Graph Queries| KG

    ORCH <-->|MCP Protocol| MCP_PM
    ORCH <-->|MCP Protocol| MCP_TEST
    ORCH <-->|MCP Protocol| MCP_GIT

    MCP_PM <-->|CRUD| DB
    MCP_TEST <-->|Commands| PW
    PW --> TR
    TR -->|Report| MCP_TEST
```

---

## 5. AI Agent Workflow — End-to-End

```mermaid
stateDiagram-v2
    [*] --> TaskCreated: Developer creates task

    TaskCreated --> AIAnalysis: AI Agent triggered

    state AIAnalysis {
        [*] --> FetchContext: Pull task + project data
        FetchContext --> RAGQuery: Query historical patterns
        RAGQuery --> PredictDeadline: Estimate completion date
        PredictDeadline --> CheckResources: Analyze team workload
        CheckResources --> GenerateInsights: Build recommendations
        GenerateInsights --> [*]
    }

    AIAnalysis --> UpdateTask: Write predictions to task

    UpdateTask --> StatusInReview: Task moves to IN_REVIEW

    StatusInReview --> TriggerTesting: AI triggers Playwright MCP

    state TriggerTesting {
        [*] --> GenerateTests: AI creates test plan
        GenerateTests --> ExecuteTests: Run via Playwright
        ExecuteTests --> CollectResults: Gather pass/fail data
        CollectResults --> FormatReport: Build markdown report
        FormatReport --> [*]
    }

    TriggerTesting --> SaveReport: Report saved to task description

    SaveReport --> NotifyDev: SSE notification sent

    NotifyDev --> DevReview: Developer reviews report

    DevReview --> DevApproves: Developer marks OK
    DevReview --> DevRejects: Developer requests fixes

    DevRejects --> TaskCreated: Back to development

    DevApproves --> ManualQAQueue: Sent for final approval

    ManualQAQueue --> QATester: Manual QA assigned

    QATester --> QAPass: Tests pass
    QATester --> QAFail: Tests fail

    QAFail --> TaskCreated: Back to development
    QAPass --> Done: Task marked DONE

    Done --> [*]
```

---

## 6. Technical Deep-Dive

### 6.1 Model Selection — Why Gemini 2.5 Pro

| Criteria | Gemini 2.5 Pro | GPT-4o | Claude Sonnet |
|:---|:---|:---|:---|
| **Context Window** | 1M tokens | 128K | 200K |
| **Native Function Calling** | ✅ Excellent | ✅ Good | ✅ Good |
| **Cost per 1M tokens** | ~$1.25 input | ~$5 input | ~$3 input |
| **Reasoning (Thinking)** | ✅ Built-in | ❌ Separate model | ✅ Built-in |
| **Multimodal** | ✅ Native | ✅ Native | ✅ Limited |

> [!TIP]
> **Recommendation**: Use **Gemini 2.5 Pro** as the primary model for its superior context window (entire project history fits in one prompt), native thinking capability, and cost efficiency. Use **Gemini 2.5 Flash** for lightweight tasks (notifications, summaries) at 10x lower cost.

### 6.2 RAG Pipeline Architecture

```mermaid
graph LR
    subgraph "Data Ingestion"
        A["Task History"] --> EMB["Embedding Model (text-embedding-004)"]
        B["Sprint Velocity"] --> EMB
        C["Bug Reports"] --> EMB
        D["Test Results"] --> EMB
        E["Comments & Decisions"] --> EMB
    end

    EMB --> VDB[(pgvector in PostgreSQL)]

    subgraph "Query Time"
        Q["User Query / Agent Prompt"] --> QEMB["Query Embedding"]
        QEMB --> SIM["Similarity Search (cosine)"]
        VDB --> SIM
        SIM --> TOP["Top-K Results"]
        TOP --> CTX["Context Assembly"]
        CTX --> LLM["Gemini 2.5 Pro"]
        LLM --> RESP["Grounded Response"]
    end
```

**Why pgvector over Pinecone/Qdrant?**
- We already use **PostgreSQL** — zero additional infrastructure
- Handles up to ~10M vectors efficiently (more than enough for PM data)
- No vendor lock-in, no egress fees, no separate billing
- Can upgrade to Qdrant later if we hit scale limits

### 6.3 Knowledge Graph (Neo4j)

The Knowledge Graph captures **relationships** that flat databases and vector search cannot:

```mermaid
graph TB
    DEV1["👤 Developer: Alice"] -->|ASSIGNED_TO| T1["📋 Task: Login Page"]
    DEV1 -->|SKILLED_IN| SK1["🏷️ Skill: React"]
    DEV1 -->|MEMBER_OF| P1["📁 Project: Vibes"]

    T1 -->|BELONGS_TO| M1["📦 Module: Auth"]
    T1 -->|DEPENDS_ON| T2["📋 Task: API Auth"]
    T1 -->|HAS_LABEL| L1["🔖 Label: Frontend"]
    T1 -->|BLOCKED_BY| T3["📋 Task: DB Schema"]

    T2 -->|ASSIGNED_TO| DEV2["👤 Developer: Bob"]
    DEV2 -->|SKILLED_IN| SK2["🏷️ Skill: NestJS"]

    M1 -->|PART_OF| A1["📱 App: Frontend"]
    A1 -->|PART_OF| P1

    P1 -->|HAS_DEADLINE| DL["📅 May 30, 2026"]
    P1 -->|RISK_SCORE| RS["⚠️ 0.73 (High)"]
```

**What the Knowledge Graph enables:**
- **Dependency-aware scheduling**: "Task X can't start until Task Y is done"
- **Skill-based assignment**: "Alice knows React, assign her the frontend task"
- **Impact analysis**: "If Bob is sick, which tasks and deadlines are affected?"
- **Cross-project resource conflicts**: "Bob is overallocated across 3 projects"

### 6.4 AI Agent Training & Learning

The AI agent does **NOT** require traditional model fine-tuning. Instead it uses a **3-layer intelligence architecture**:

| Layer | Technology | Purpose |
|:---|:---|:---|
| **Layer 1: Foundation** | Gemini 2.5 Pro (pre-trained) | General reasoning, code understanding, language |
| **Layer 2: Domain Context** | RAG (pgvector + embeddings) | Company-specific task history, velocity data, past decisions |
| **Layer 3: Structural Knowledge** | Knowledge Graph (Neo4j) | Team relationships, dependencies, skill mappings, resource allocation |

```mermaid
graph TB
    subgraph "How the AI Learns (No Fine-Tuning Required)"
        INPUT["New Project Data"] --> SYNC["Sync Pipeline (Cron)"]
        SYNC --> EMB_PIPE["Embedding Pipeline"]
        SYNC --> KG_PIPE["Graph Sync Pipeline"]

        EMB_PIPE --> VDB[(pgvector)]
        KG_PIPE --> KG[(Neo4j)]

        QUERY["Agent Query"] --> ROUTER["Query Router"]
        ROUTER -->|Semantic similarity| VDB
        ROUTER -->|Relationship query| KG
        ROUTER -->|Direct lookup| DB[(PostgreSQL)]

        VDB --> MERGE["Context Merger"]
        KG --> MERGE
        DB --> MERGE
        MERGE --> PROMPT["Assembled Prompt"]
        PROMPT --> LLM["Gemini 2.5 Pro"]
        LLM --> ACTION["Agent Action"]
    end
```

---

## 7. MCP Testing Integration — Detailed Flow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant BE as NestJS Backend
    participant Agent as AI Agent (LangGraph)
    participant MCP_T as Playwright MCP Server
    participant PW as Playwright Browser
    participant DB as PostgreSQL
    participant SSE as Notification SSE

    Dev->>BE: Moves task to IN_REVIEW
    BE->>DB: Update task status
    BE->>Agent: Trigger AI review pipeline

    Agent->>DB: Fetch task details + acceptance criteria
    Agent->>Agent: Generate test plan from requirements

    Agent->>MCP_T: Execute test plan via MCP
    MCP_T->>PW: Launch browser session
    PW->>PW: Navigate to app URL
    PW->>PW: Run smoke tests (page loads, buttons, forms)
    PW->>PW: Run accessibility checks
    PW->>PW: Capture screenshots on failure
    PW-->>MCP_T: Return test results + artifacts

    MCP_T-->>Agent: Test execution complete

    Agent->>Agent: Format results as markdown report

    Note over Agent: Report includes:<br/>✅ Passed tests<br/>❌ Failed tests<br/>📸 Screenshots<br/>⏱️ Performance metrics

    Agent->>DB: Save report to task.description
    Agent->>DB: Add AI_TESTED label to task

    Agent->>SSE: Push notification to developer
    SSE-->>Dev: "AI Testing Complete - 8/10 tests passed"

    alt Developer Approves
        Dev->>BE: Marks task as "OK for Manual QA"
        BE->>DB: Update status to MANUAL_QA
        BE->>SSE: Notify QA team
    else Developer Rejects
        Dev->>BE: Moves task back to IN_PROGRESS
        BE->>SSE: Notify assigned developer
    end
```

### MCP Server Specifications

| MCP Server | Purpose | Tools Exposed |
|:---|:---|:---|
| **Planner MCP** | Read/write project data | `get_tasks`, `update_task`, `get_project_stats`, `get_resource_utilization` |
| **Playwright MCP** | Browser-based testing | `navigate`, `click`, `fill`, `screenshot`, `get_accessibility_tree`, `assert_visible` |
| **Git MCP** (Future) | Code analysis | `get_diff`, `get_pr`, `get_blame` |

---

## 8. Data Pipeline & Embedding Strategy

### What Gets Embedded (for RAG)

| Data Source | Embedding Frequency | Chunk Strategy |
|:---|:---|:---|
| Task titles + descriptions | On create/update | Per-task document |
| Comments & discussions | On create | Per-comment with task context |
| Sprint velocity metrics | Daily cron | Weekly aggregation |
| Bug reports & resolutions | On status change to DONE | Bug + resolution pair |
| Test reports (AI-generated) | On generation | Full report as single doc |

### Embedding Model

**Google `text-embedding-004`** — 768 dimensions, optimized for retrieval tasks, free tier available.

### Schema Extension (pgvector)

```sql
-- Add to existing PostgreSQL database
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE task_embeddings (
    id          TEXT PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id     TEXT REFERENCES "Task"(id) ON DELETE CASCADE,
    content     TEXT NOT NULL,
    embedding   vector(768) NOT NULL,
    metadata    JSONB,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX ON task_embeddings
    USING ivfflat (embedding vector_cosine_ops)
    WITH (lists = 100);
```

---

## 9. Resource Utilization Intelligence

### How AI Calculates Resource Load

```mermaid
graph LR
    subgraph "Per Developer"
        TASKS["Active Tasks (IN_PROGRESS)"]
        PRI["Task Priorities (weighted)"]
        DATES["Start/End Dates"]
        HIST["Historical Velocity"]
    end

    TASKS --> CALC["Workload Calculator"]
    PRI --> CALC
    DATES --> CALC
    HIST --> CALC

    CALC --> SCORE["Utilization Score (0-100%)"]

    SCORE -->|Over 85%| RED["🔴 Overallocated"]
    SCORE -->|60-85%| YELLOW["🟡 Optimal"]
    SCORE -->|Under 60%| GREEN["🟢 Available"]

    RED --> REC["AI Recommendation: Redistribute tasks"]
    GREEN --> REC2["AI Recommendation: Assign new work"]
```

### Cross-Project View

The Knowledge Graph enables queries like:
- *"Show me all developers working on 3+ projects simultaneously"*
- *"Which project will miss its deadline if Alice takes PTO next week?"*
- *"Redistribute Bob's tasks optimally across available team members"*

---

## 10. Technology Stack Summary

| Component | Technology | Rationale |
|:---|:---|:---|
| **Frontend** | Next.js (existing) | Already built, SSR + real-time |
| **Backend** | NestJS (existing) | Modular, TypeScript, production-ready |
| **Database** | PostgreSQL + Prisma (existing) | Battle-tested, extend with pgvector |
| **AI Orchestration** | LangGraph.js | State-machine workflows, human-in-loop |
| **LLM** | Gemini 2.5 Pro / Flash | Best context window + cost ratio |
| **Embeddings** | Google text-embedding-004 | Free tier, high quality |
| **Vector Store** | pgvector (PostgreSQL extension) | Zero new infra, same DB |
| **Knowledge Graph** | Neo4j Aura (managed) | Relationship queries, free tier |
| **Testing MCP** | Playwright MCP Server | Industry standard, accessibility-first |
| **Notifications** | SSE (existing) | Real-time, already implemented |
| **Observability** | Langfuse (open-source) | Agent tracing, eval metrics |
| **Deployment** | Railway / Docker | Already deployed, scalable |

---

## 11. Implementation Roadmap

### Phase 1 — Foundation (Weeks 1–4)
- [ ] Add pgvector extension to existing PostgreSQL
- [ ] Build embedding pipeline for task data
- [ ] Create Planner MCP Server (expose task/project CRUD)
- [ ] Set up LangGraph.js agent skeleton in NestJS
- [ ] Implement basic deadline prediction (velocity-based)

### Phase 2 — Intelligence (Weeks 5–8)
- [ ] Deploy Neo4j Aura and build Knowledge Graph sync
- [ ] Implement resource utilization scoring engine
- [ ] Build RAG pipeline with context assembly
- [ ] Add cross-project dependency analysis
- [ ] Dashboard UI for AI insights

### Phase 3 — Testing Automation (Weeks 9–12)
- [ ] Integrate Playwright MCP Server
- [ ] Build AI test plan generation from task requirements
- [ ] Implement test execution and report formatting
- [ ] Save reports to task descriptions automatically
- [ ] Developer notification + approval workflow

### Phase 4 — Polish & Scale (Weeks 13–16)
- [ ] Human-in-the-loop approval gates
- [ ] Langfuse observability integration
- [ ] Performance optimization and caching
- [ ] Multi-project portfolio view
- [ ] Beta launch with 5 pilot agencies

---

## 12. Competitive Advantage

| Feature | Planner AI | Jira + Atlassian Intelligence | Linear | Monday.com AI |
|:---|:---|:---|:---|:---|
| Deadline prediction | ✅ AI-driven | ❌ Manual only | ❌ No | ⚠️ Basic |
| Resource optimization | ✅ Cross-project | ❌ No | ❌ No | ⚠️ Single project |
| Automated testing via MCP | ✅ Built-in | ❌ No | ❌ No | ❌ No |
| Test reports in tasks | ✅ Automatic | ❌ No | ❌ No | ❌ No |
| Knowledge Graph | ✅ Neo4j | ❌ No | ❌ No | ❌ No |
| Developer approval flow | ✅ Native | ⚠️ Plugin | ❌ No | ❌ No |
| Open MCP ecosystem | ✅ Extensible | ❌ Closed | ❌ No | ❌ No |

**Our moat**: We are the **first PM tool with native MCP-based testing orchestration** — turning the project manager into an AI that not only tracks work but *validates* it.

---

## 13. Business Model

| Tier | Price | Features |
|:---|:---|:---|
| **Free** | $0/mo | Basic PM, up to 3 projects |
| **Pro** | $12/user/mo | AI predictions, resource dashboard |
| **Business** | $25/user/mo | MCP testing, Knowledge Graph, cross-project AI |
| **Enterprise** | Custom | Self-hosted, custom MCP servers, SLA |

---

## 14. The Ask

| Item | Amount |
|:---|:---|
| **Raising** | $500K Pre-Seed |
| **Use of Funds** | 60% Engineering, 20% AI Infrastructure, 20% GTM |
| **Timeline to MVP** | 16 weeks |
| **Target** | 50 paying teams within 6 months of launch |
| **Key Milestone** | $100K ARR within 12 months |

---

## 15. Why Now?

1. **MCP just became the standard** — Anthropic's protocol is now supported by every major AI tool, making tool integration plug-and-play
2. **Gemini 2.5 Pro's 1M context window** — For the first time, an entire project's history fits in a single prompt
3. **pgvector maturity** — Vector search without new infrastructure finally production-ready
4. **We already have the platform** — Planner is live with real users, real data, and a real backend. This isn't a concept — it's an upgrade



> 
