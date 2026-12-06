# 🏗️ Production AI Case Studies
### Real-World AI System Architectures on AWS and Beyond

A technical portfolio showcasing production AI systems from leading companies, with deep-dive analyses of architecture, implementation, and AWS-based solutions. Each case study includes system diagrams, design decisions, failure modes, evaluation strategies, and interview-ready Q&A.

**Maintained by:** [Hussain Sehorewala](https://www.linkedin.com/in/hussain-sehorewala/)

---

## 📚 Case Studies Overview

| Company | Use Case | Domain | AWS Services | Complexity | Scale |
|---------|----------|--------|--------------|------------|-------|
| [Enverus](#enverus-rag-knowledge-assistant) | RAG Knowledge Assistant | Energy Intelligence | Bedrock KB, Aurora, OpenSearch | ⭐⭐⭐ | 52K users, 25yrs data |
| [Coupa / Cox Auto](#agentic-customer-support) | Agentic Customer Support | B2B SaaS / Automotive | Bedrock Agents, AgentCore, Lambda | ⭐⭐⭐⭐ | 234 agents, 150+ workflows |
| [Acentra Health](#document-intelligence-idp) | Document Intelligence (IDP) | Healthcare | Textract, Bedrock, S3, Step Functions | ⭐⭐⭐ | 35M pages/year |
| [Capitec / Empower](#contact-center-analytics) | Contact Center Analytics | Banking / FinTech | Connect, Bedrock, Transcribe | ⭐⭐⭐ | 100% call analysis |
| [TymeX / DTCC](#code-productivity-agents) | Code Productivity Agents | FinTech / Financial Services | Q Developer (CodeWhisperer), Bedrock | ⭐⭐⭐ | 40% productivity gain |
| [Netmedias](#media-localization) | Media Localization/Subtitles | Streaming Media | Bedrock, MediaConvert, Lambda | ⭐⭐⭐ | 2.4K episodes, 9 languages |
| [AstraZeneca](#multi-agent-orchestration) | Multi-Agent Orchestration | Pharma R&D | Bedrock Agents, Supervisor Pattern | ⭐⭐⭐⭐ | 1K+ users, 6-month prod rollout |
| [Trust Bank / KONE](#llm-evals-guardrails) | LLM Evals & Guardrails | Banking / Industrial | Bedrock Guardrails, CloudWatch | ⭐⭐⭐⭐ | 52% AI resolution rate |
| [Netflix](#netflix-recommendations) | Recommendation System | Streaming Media | (AWS mapping provided) | ⭐⭐⭐⭐⭐ | 200M+ subscribers |
| [Uber](#uber-michelangelo) | ML Platform (Michelangelo) | Mobility / Delivery | (AWS mapping provided) | ⭐⭐⭐⭐⭐ | 1000s of models |
| [Airbnb](#airbnb-chronon) | Feature Platform (Chronon) | Travel / Marketplace | (AWS mapping provided) | ⭐⭐⭐⭐ | Online/offline consistency |
| [Shopify](#shopify-sidekick) | Production AI Agent (Sidekick) | E-commerce | (AWS mapping provided) | ⭐⭐⭐⭐ | 2K req/min, 96% cost reduction |

---

## 🗺️ Learning Paths

### Path 1: RAG Systems (Start → Intermediate)
1. **Enverus RAG Knowledge Assistant** – Basics of Knowledge Bases, hybrid search, metadata filtering
2. **Netflix Recommendations** – Offline/online/nearline computation patterns
3. **Shopify Sidekick** – Production-ready agentic RAG with tool calling

### Path 2: Agentic AI (Intermediate → Advanced)
1. **Coupa Sentinel** – Single-agent patterns with tool access
2. **AstraZeneca Development Assistant** – Multi-agent orchestration with supervisor pattern
3. **Cox Automotive FleetMate** – Scale: 17 production solutions from repeatable patterns

### Path 3: Document Processing & Vision
1. **Acentra Health IDP** – OCR + ML extraction pipeline
2. **Netmedias Dramaze** – Multimodal: frame selection + subtitle generation
3. **Rocket Close** – Document + LLM: 30min → 2min processing

### Path 4: Production MLOps & Platforms
1. **Uber Michelangelo** – Three-plane ML platform (control, offline, online)
2. **Airbnb Chronon** – Feature platform with online/offline consistency
3. **Trust Bank + KONE** – Evaluation, guardrails, and production safety

---

## 🧩 Cross-Cutting Patterns

### RAG Architectures
- **Hybrid search** (keyword + semantic): Enverus, Netflix
- **Metadata filtering**: Enverus, AstraZeneca
- **Reranking**: Trust Bank (LLM-as-a-judge)
- **Online/offline consistency**: Airbnb Chronon, Uber Michelangelo

### Agent Patterns
- **Supervisor + subagents**: AstraZeneca, Shopify
- **Tool orchestration**: Coupa (AgentCore), Cox Automotive
- **Just-in-time instructions**: Shopify Sidekick
- **Persistent memory**: Coupa Sentinel

### Evaluation & Safety
- **LLM-as-a-judge**: Trust Bank, KONE, Shopify
- **Ground truth sets (GTX)**: Shopify (production-derived)
- **Guardrails**: Trust Bank (Bedrock Guardrails), NarrateAI (composite evaluators)
- **Continuous monitoring**: Empower (5K transcriptions/day)

### Cost & Latency Optimization
- **Model distillation**: Shopify (frontier → open-source: 96% cost reduction)
- **Prompt compression (gisting)**: Shopify (6K → 1.5K tokens)
- **Caching strategies**: Netflix (EVCache), Uber (Cassandra precompute)
- **Parallel evaluation**: NarrateAI (86.8% latency reduction)

### Multi-Tenant & Security
- **Defense-in-depth**: Trust Bank (Guardrails + Responsible AI Council)
- **PII/PCI redaction**: Trust Bank, Empower (Contact Lens auto-redaction)
- **Access control**: AstraZeneca (cybersecurity + AI governance gates)
- **Audit trails**: Coupa (AgentCore managed layer)

---

## 🎯 For Interview Prep

This repository is designed for **Senior-to-Director AI/ML roles** at companies building production AI systems. Each case study includes:

- **5–8 system design questions** with strong answers
- **Architecture diagrams** (Mermaid) showing data flow and components
- **Design tradeoffs** (latency vs. cost, accuracy vs. throughput, build vs. buy)
- **Failure modes** (what can go wrong, and how they handle it)
- **Scale considerations** (throughput, storage, compute)
- **Build-it-yourself recipe** with minimal runnable code

### Sample Interview Questions Covered

> **"Design a multi-tenant RAG system where competitors cannot see each other's data."**  
> → See: Enverus (metadata filtering), Trust Bank (defense-in-depth)

> **"Your agent loops 15 times for a 3-step task. How do you debug it?"**  
> → See: Shopify Sidekick (just-in-time instructions), Coupa Sentinel (audit trails)

> **"How do you evaluate an LLM in production without ground truth?"**  
> → See: Trust Bank (LLM-as-a-judge), Shopify (GTX), KONE (relevance checks)

> **"Design a system that processes 10M documents/month with <1% error rate."**  
> → See: Acentra Health (Textract + ML), Rocket Close (Bedrock + Textract)

> **"You need 50ms p99 latency for personalized recommendations. How?"**  
> → See: Netflix (precompute + online), Uber (Cassandra nearline)

---

## 🔬 Technical Deep Dives

### AWS Service Mappings

Every case study includes:
- **What AWS services they used** (or would use, for non-AWS companies)
- **Why those services** (tradeoffs vs. alternatives)
- **How to build it** (architecture diagrams + minimal code)

**Example: Uber Michelangelo → AWS**
- Control plane: EKS + API Gateway + DynamoDB
- Offline: EMR (Spark) / Glue, S3, Athena
- Online: Lambda + API Gateway, DynamoDB + ElastiCache, Kinesis
- Feature store: DynamoDB (online), S3 + Glue (offline)

### Key Decision Frameworks

1. **Offline vs. Nearline vs. Online** (Netflix, Uber)
   - Offline: batch, complex algorithms, cost-effective
   - Nearline: event-triggered, incremental updates
   - Online: low-latency, fresh context, expensive

2. **Build vs. Buy (Managed Services)** (Enverus, Trust Bank)
   - Bedrock Knowledge Bases vs. self-hosted vector DB
   - Bedrock Agents vs. LangGraph / custom orchestration
   - AWS Textract vs. open-source OCR + fine-tuned models

3. **Model Selection** (Shopify, Netmedias)
   - Frontier model (Claude, GPT-4) for orchestration / planning
   - Open-source fine-tuned for specialized tasks
   - Language-pair-specific selection (Netmedias: 8 LLMs evaluated)

4. **Evaluation Strategy** (Trust Bank, Shopify, KONE)
   - Golden sets (10–20 samples) → Validation sets (100–1K samples) → Production AB tests
   - LLM-as-a-judge with human calibration
   - Continuous monitoring with alerting

---

## 🚀 Getting Started

### Quick Start
1. **Pick a learning path** above based on your focus area
2. **Read 1–2 case studies** to understand the patterns
3. **Study the system design questions** at the end of each
4. **Try the build-it-yourself recipe** to get hands-on

### For Interview Prep
1. Read all case studies in your target domain (e.g., all RAG systems)
2. Practice whiteboarding the architecture diagrams
3. Prepare to discuss tradeoffs (cost, latency, accuracy)
4. Use the interview questions to practice explaining your decisions

### For Implementation
1. Start with the simplest case study in your domain
2. Follow the AWS service mapping and build-it-yourself recipe
3. Adapt the architecture to your scale (the case studies note where things change at 10x, 100x scale)
4. Implement evaluation early (see Trust Bank, Shopify, KONE patterns)

---

## 📖 Case Study Structure

Each case study follows this structure:

```markdown
# [Company Name] – [Use Case]

## Overview
- Problem statement with business impact (cited)
- Scale and metrics (cited)
- Architecture summary

## Architecture
- System diagram (Mermaid)
- Data flow
- Key components

## AWS Services (What They Used / What You'd Use)
- Service-by-service breakdown
- Why each service (tradeoffs)

## Key Design Decisions
- Decision 1: tradeoff, why they chose X over Y
- Decision 2: ...

## Scale, Cost, and Latency
- Throughput achieved
- Cost breakdown (where available)
- Latency profile (p50, p99)

## Failure Modes and Guardrails
- What can go wrong
- How they handle it
- Monitoring and alerting

## Evaluation Strategy
- Offline evals (golden sets, benchmarks)
- Online evals (AB tests, guardrails)
- Continuous monitoring

## Build It Yourself
- Minimal architecture diagram
- Code sketch (Python + AWS SDK)
- Key dependencies

## References
- Official AWS case study / blog
- re:Invent talks
- Engineering blog posts
- Reference architectures
(In order: watch-and-read priority)

## Interview Questions (5–8)
1. Question → Strong answer with citations
2. ...
```

---

## 🤝 Contributing

This is a living document. If you have:
- **Updates** to existing case studies (new metrics, evolved architecture)
- **New case studies** from your company (with permission to publish)
- **Corrections** to technical details or citations
- **Additional interview questions** from real loops

Please open a PR! See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 📄 License

MIT License. See [LICENSE](LICENSE).

All case studies cite public sources (AWS blogs, company engineering blogs, conference talks). No proprietary information is included.

---

## 🔗 Connect

- **GitHub**: [@hussain-sehorewala](https://github.com/hussain-sehorewala)
- **LinkedIn**: [hussain-sehorewala](https://www.linkedin.com/in/hussain-sehorewala/)

Built as a portfolio and technical reference for Senior-to-Director AI/ML roles.

---

**⭐ Star this repo** if you find it useful for interview prep or production AI system design!
