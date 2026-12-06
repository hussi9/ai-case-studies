# Production AI Case Studies
**Real-world AI system architectures from leading companies, with technical deep-dives and interview prep**

A curated collection of 15 production AI systems from companies like Netflix, Uber, Shopify, and AWS customers, analyzing their architecture decisions, AWS service mappings, failure modes, and evaluation strategies. Each case study includes system diagrams, implementation code, and interview questions with detailed answers.

**Maintained by:** [Hussain Sehorewala](https://www.linkedin.com/in/hussain-sehorewala/)

---

## 📚 Case Studies

| Company | Domain | Use Case | Key AWS Services | Difficulty | Scale |
|---------|--------|----------|------------------|------------|-------|
| **[Enverus](case-studies/aws-bedrock-knowledge-bases/)** | Energy Intelligence | RAG Knowledge Assistant | Bedrock KB, OpenSearch Serverless, Lambda | ⭐⭐⭐ | 52K users, 25yrs data |
| **[Coupa/Cox Auto](case-studies/aws-agentic-customer-support/)** | B2B SaaS / Automotive | Agentic Customer Support | Bedrock Agents, Lambda, DynamoDB | ⭐⭐⭐⭐ | 234 agents, 150+ tools |
| **[MoEngage](case-studies/moengage-agentcore-gateway/)** | Customer engagement | MCP gateway over private APIs | AgentCore Gateway, Cedar, VPC Lattice | ⭐⭐⭐⭐ | ~400 APIs, 10 agents, 7 Regions |
| **[Acentra Health](case-studies/aws-document-intelligence/)** | Healthcare | Document Intelligence (IDP) | Textract, Bedrock, Step Functions | ⭐⭐⭐ | 35M pages/year |
| **[Capitec/Empower](case-studies/aws-contact-center-analytics/)** | Banking / FinTech | Contact Center Analytics | Connect, Bedrock, Transcribe | ⭐⭐⭐ | 100% call analysis |
| **[Stretto](case-studies/stretto-nova-sonic/)** | Legal services | Real-time voice intake | Nova 2 Sonic, ECS on Fargate, Aurora | ⭐⭐⭐⭐ | ~8 min calls, 20% relative conversion |
| **[TymeX/DTCC](case-studies/aws-code-productivity/)** | FinTech / Financial Services | Code Productivity Agents | Q Developer, Bedrock | ⭐⭐⭐ | 40% productivity gain |
| **[monday.com](case-studies/monday-ai-teammates/)** | Work management | Production coding agents | Bedrock, EKS, EFS, SQS | ⭐⭐⭐⭐⭐ | 9/10 builders on AI tools monthly |
| **[Netmedias](case-studies/media-localization/)** | Streaming Media | Media Localization/Subtitles | Bedrock, MediaConvert, Lambda | ⭐⭐⭐ | 2.4K episodes, 9 languages |
| **[AstraZeneca](case-studies/multi-agent-orchestration/)** | Pharma R&D | Multi-Agent Orchestration | Bedrock Agents, Supervisor Pattern | ⭐⭐⭐⭐ | 1K+ users, 6-mo rollout |
| **[Trust Bank/KONE](case-studies/llm-evals-guardrails/)** | Banking / Industrial | LLM Evals & Guardrails | Bedrock Guardrails, CloudWatch | ⭐⭐⭐⭐ | 52% AI resolution, 98% accuracy |
| **[Netflix](case-studies/netflix-recommendations/)** | Streaming Media | Recommendation System | EMR, EKS, Cassandra, ElastiCache | ⭐⭐⭐⭐⭐ | 260M+ subscribers |
| **[Uber](case-studies/uber-michelangelo/)** | Mobility / Delivery | ML Platform (Michelangelo) | EMR, EKS, S3, EC2 (GPUs) | ⭐⭐⭐⭐⭐ | 100M+ predictions/sec |
| **[Airbnb](case-studies/airbnb-chronon/)** | Travel / Marketplace | Feature Platform (Chronon) | EMR, DynamoDB, ElastiCache | ⭐⭐⭐⭐ | Online/offline consistency |
| **[Shopify](case-studies/shopify-sidekick/)** | E-commerce | Production AI Agent (Sidekick) | Bedrock, SageMaker, Lambda | ⭐⭐⭐⭐ | 2K req/min, 96% cost reduction |

---

## 🎯 Learning Paths

### Path 1: RAG Systems (Beginner → Intermediate)
1. **[Enverus RAG Knowledge Assistant](case-studies/aws-bedrock-knowledge-bases/)** – Foundations of Knowledge Bases, hybrid search, metadata filtering
2. **[Trust Bank LLM Evals](case-studies/llm-evals-guardrails/)** – Evaluation strategies, LLM-as-a-judge, production guardrails
3. **[Netflix Recommendations](case-studies/netflix-recommendations/)** – Advanced ranking, two-stage pipelines, feature stores

**Key Skills**: Vector embeddings, retrieval strategies, eval frameworks, grounding & citations

---

### Path 2: Agentic AI (Intermediate → Advanced)
1. **[Coupa/Cox Agentic Support](case-studies/aws-agentic-customer-support/)** – Single-agent patterns with tool calling, ReAct loops
2. **[MoEngage MCP Gateway](case-studies/moengage-agentcore-gateway/)** – One AgentCore Gateway in front of a private API estate, Cedar before the tool catalog is sent
3. **[AstraZeneca Multi-Agent](case-studies/multi-agent-orchestration/)** – Supervisor pattern, agent coordination, complex workflows
4. **[Shopify Sidekick](case-studies/shopify-sidekick/)** – Production agents with self-healing, continual learning, cost optimization

**Key Skills**: Tool orchestration, MCP gateways, multi-agent patterns, self-healing, production deployment

---

### Path 3: Document AI & Vision
1. **[Acentra Health IDP](case-studies/aws-document-intelligence/)** – OCR + ML extraction, healthcare document processing
2. **[Netmedias Localization](case-studies/media-localization/)** – Multimodal: frame selection + subtitle generation across 9 languages
3. **[Capitec Contact Center](case-studies/aws-contact-center-analytics/)** – Speech-to-text, sentiment analysis, real-time transcription
4. **[Stretto Tara](case-studies/stretto-nova-sonic/)** – Live speech-to-speech intake on Nova 2 Sonic, with rules sorting the lead after the call

**Key Skills**: Textract, multimodal models, speech-to-speech, batch processing, quality assurance

---

### Path 4: ML Platforms & MLOps (Advanced)
1. **[Uber Michelangelo](case-studies/uber-michelangelo/)** – End-to-end ML platform, feature stores, model serving at scale
2. **[Airbnb Chronon](case-studies/airbnb-chronon/)** – Feature platform with online/offline consistency, streaming features
3. **[Netflix Recommendations](case-studies/netflix-recommendations/)** – Production ML at massive scale, A/B testing, continuous training

**Key Skills**: Feature engineering, model serving, MLOps, observability, cost optimization

---

### Path 5: Production Evals & Safety
1. **[Trust Bank/KONE Evals](case-studies/llm-evals-guardrails/)** – LLM-as-a-judge, golden sets, production monitoring
2. **[Shopify Sidekick](case-studies/shopify-sidekick/)** – GTX evaluation, self-healing, continual learning loops
3. **[Coupa/Cox Agents](case-studies/aws-agentic-customer-support/)** – Agent evaluation, failure modes, human-in-the-loop

**Key Skills**: Evaluation metrics, guardrails, monitoring, continuous improvement

---

### Path 6: Agents shipping work (2026)
1. **[MoEngage MCP Gateway](case-studies/moengage-agentcore-gateway/)** – Private APIs as permission-scoped tools, identity outside the model
2. **[Stretto Tara](case-studies/stretto-nova-sonic/)** – A voice agent that collects and does not decide, with session continuation
3. **[monday.com AI Teammates](case-studies/monday-ai-teammates/)** – Coding agents, sandbox before review, merge as a score

**Key Skills**: MCP and Cedar, speech-to-speech, evals held apart from model upgrades, confidence-gated action

---

## 🧩 Cross-Cutting Patterns

### RAG Architectures
- **Hybrid search** (semantic + keyword): [Enverus](case-studies/aws-bedrock-knowledge-bases/), [Netflix](case-studies/netflix-recommendations/)
- **Metadata filtering**: [Enverus](case-studies/aws-bedrock-knowledge-bases/), [AstraZeneca](case-studies/multi-agent-orchestration/)
- **Reranking**: [Trust Bank](case-studies/llm-evals-guardrails/) (LLM-as-a-judge), [Enverus](case-studies/aws-bedrock-knowledge-bases/)
- **Online/offline consistency**: [Airbnb Chronon](case-studies/airbnb-chronon/), [Uber Michelangelo](case-studies/uber-michelangelo/)

### Agent Patterns
- **Supervisor + subagents**: [AstraZeneca](case-studies/multi-agent-orchestration/), [Shopify](case-studies/shopify-sidekick/)
- **Tool orchestration**: [Coupa/Cox](case-studies/aws-agentic-customer-support/) (AgentCore, 150+ tools)
- **MCP gateway, Cedar before `tools/list`**: [MoEngage](case-studies/moengage-agentcore-gateway/) (~400 private operations, search-first tools)
- **MCP as the standard's source**: [monday.com](case-studies/monday-ai-teammates/) (Guardrails read internal docs through MCP)
- **Just-in-Time instructions**: [Shopify Sidekick](case-studies/shopify-sidekick/)
- **Persistent memory**: [Coupa](case-studies/aws-agentic-customer-support/), multi-turn conversations
- **File memory, not a vector store**: [monday.com](case-studies/monday-ai-teammates/) (`MEMORY.md` and a daily diary on EFS)

### Evaluation & Safety
- **LLM-as-a-judge**: [Trust Bank](case-studies/llm-evals-guardrails/) (Cohen's Kappa 0.61), [Shopify](case-studies/shopify-sidekick/) (GTX eval)
- **Ground truth sets**: [Shopify](case-studies/shopify-sidekick/) (61K self-healed examples), [Trust Bank](case-studies/llm-evals-guardrails/)
- **Guardrails**: [Trust Bank](case-studies/llm-evals-guardrails/) (Bedrock Guardrails), [KONE](case-studies/llm-evals-guardrails/)
- **Continuous monitoring**: [Capitec](case-studies/aws-contact-center-analytics/) (5K transcriptions/day), [Uber](case-studies/uber-michelangelo/)
- **Evals moved, model held still**: [monday.com](case-studies/monday-ai-teammates/) (five judged dimensions plus merge, revert, and zero-touch rates)
- **Decisions kept out of the model**: [Stretto](case-studies/stretto-nova-sonic/) (attorney-defined rules sort the lead; the voice model collects)

### Cost & Latency Optimization
- **Model distillation**: [Shopify](case-studies/shopify-sidekick/) (frontier → open-source: 96% cost reduction)
- **Prompt compression (gisting)**: [Shopify](case-studies/shopify-sidekick/) (6K → 1.5K tokens, 19% TTFT reduction)
- **Caching strategies**: [Netflix](case-studies/netflix-recommendations/) (EVCache), [Uber](case-studies/uber-michelangelo/) (Redis)
- **Multi-tenancy**: [Uber Michelangelo](case-studies/uber-michelangelo/) (8K+ models on shared infrastructure)
- **Don't send the tool catalog**: [MoEngage](case-studies/moengage-agentcore-gateway/) (a full `tools/list` is over 20,000 tokens before the task starts)
- **Speech-to-speech instead of a voice cascade**: [Stretto](case-studies/stretto-nova-sonic/) (per-minute cost versus the previous stack is theirs; the case labels its own bill as an estimate)
- **Cost attribution before cost cutting**: [monday.com](case-studies/monday-ai-teammates/) (application inference profiles on every model call)

### Production ML Infrastructure
- **Feature stores**: [Uber Michelangelo](case-studies/uber-michelangelo/), [Airbnb Chronon](case-studies/airbnb-chronon/), [Netflix](case-studies/netflix-recommendations/)
- **Model serving**: [Uber](case-studies/uber-michelangelo/) (100M predictions/sec), [Netflix](case-studies/netflix-recommendations/)
- **Shadow deployment**: [Uber](case-studies/uber-michelangelo/), [Netflix](case-studies/netflix-recommendations/)
- **A/B testing**: All ML platforms implement rigorous A/B testing for model deployment

---

## 💼 Interview Preparation

This repository is designed for **Senior to Principal AI/ML Engineer roles** at companies building production AI systems. Each case study includes interview questions with comprehensive answers covering architecture, tradeoffs, failure modes, and scale considerations.

### Question Types Covered

**System Design**:
> *"Design a multi-tenant RAG system where competitors cannot see each other's data."*  
> → See: [Enverus](case-studies/aws-bedrock-knowledge-bases/) (metadata filtering), [Trust Bank](case-studies/llm-evals-guardrails/) (defense-in-depth)

**Debugging & Operations**:
> *"Your agent loops 15 times for a 3-step task. How do you debug it?"*  
> → See: [Shopify Sidekick](case-studies/shopify-sidekick/) (just-in-time instructions), [Coupa](case-studies/aws-agentic-customer-support/) (audit trails)

**Evaluation Without Ground Truth**:
> *"How do you evaluate an LLM in production without ground truth?"*  
> → See: [Trust Bank](case-studies/llm-evals-guardrails/) (LLM-as-a-judge), [Shopify](case-studies/shopify-sidekick/) (GTX), [KONE](case-studies/llm-evals-guardrails/)

**Scale & Performance**:
> *"Design a system that processes 10M documents/month with <1% error rate."*  
> → See: [Acentra Health](case-studies/aws-document-intelligence/) (Textract + ML)

> *"You need 50ms p99 latency for personalized recommendations. How?"*  
> → See: [Netflix](case-studies/netflix-recommendations/) (precompute + online), [Uber](case-studies/uber-michelangelo/) (Cassandra)

**Cost Optimization**:
> *"Your AI agent's cost is $100K/month and needs to drop to $20K/month. What do you optimize first?"*  
> → See: [Shopify](case-studies/shopify-sidekick/) (96% cost reduction via post-training + gisting)

### How to Use for Interview Prep

1. **Read case studies in your target domain** (e.g., all RAG systems if interviewing for RAG-focused role)
2. **Practice whiteboarding** the architecture diagrams on paper/whiteboard
3. **Study the tradeoffs** discussed in each "Key Design Decisions" section
4. **Answer the interview questions** without looking at solutions first
5. **Compare your answers** to the provided solutions, noting gaps in your reasoning

---

## 🔬 Technical Content

### What Each Case Study Includes

**1. Overview**: Problem statement, solution approach, scale & impact (all metrics cited)

**2. Architecture**: System diagram (Mermaid), data flow, key components

**3. AWS Service Mappings**: What they used (or would use), why each service, tradeoffs considered

**4. Key Design Decisions**: 
- Decision made → Tradeoffs → Why they chose X over Y
- Each decision includes implementation details and results

**5. Scale, Cost, and Latency**:
- Throughput achieved (requests/sec, users, predictions)
- Cost breakdown (where available, or estimates with assumptions clearly labeled)
- Latency profile (p50, p99)

**6. Failure Modes and Guardrails**:
- What can go wrong
- How they handle it
- Monitoring and alerting strategies

**7. Evaluation Strategy**:
- Offline evals (golden sets, benchmarks)
- Online evals (A/B tests, guardrails)
- Continuous monitoring

**8. Build It Yourself**:
- Minimal architecture diagram
- Code sketch (Python + AWS SDK)
- Infrastructure as Code (Terraform)
- Key dependencies

**9. Interview Questions**:
- Real interview questions with detailed answers
- Architecture decisions, tradeoffs, debugging, scale

**10. References**: 
- Primary sources (AWS blogs, company engineering blogs, conference talks)
- Listed in watch-and-read priority order
- All metrics and claims are cited

---

## 🎨 Architecture Diagrams

Architecture diagrams for each case study were created using [Archify](https://github.com/tt-a1i/archify), an AI-powered architecture diagramming tool. Each case has an `architecture.html` file in its folder, for example [Netflix](case-studies/netflix-recommendations/architecture.html).

**Credits**: Diagram generation and styling by [Archify](https://github.com/tt-a1i/archify)

---

## 🤝 Contributing

Contributions welcome! If you have:
- **Updates** to existing case studies (new metrics, evolved architectures)
- **New case studies** from your company (with permission to publish)
- **Corrections** to technical details or citations
- **Additional interview questions** from real interview loops

Please open a PR. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 📄 License

MIT License. See [LICENSE](LICENSE).

All case studies cite public sources (AWS blogs, company engineering blogs, conference talks). No proprietary information is included.

---

## 🔗 Connect

- **GitHub**: [@hussi9](https://github.com/hussi9)
- **LinkedIn**: [hussain-sehorewala](https://www.linkedin.com/in/hussain-sehorewala/)

Built as a technical portfolio and reference for Senior-to-Principal AI/ML Engineering roles.

---

**⭐ Star this repo** if you find it useful for interview prep or production AI system design!
