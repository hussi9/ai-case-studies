# AstraZeneca – Multi-Agent Drug Development Assistant

## Overview

AstraZeneca built a **multi-agent AI system** for drug development workflows, coordinating specialized sub-agents using a supervisor pattern on Amazon Bedrock. The platform serves 1,000+ scientists across R&D teams, automating complex workflows that previously required manual coordination across 5-7 different internal systems.

**Problem**: Drug development involves complex workflows requiring coordination across:
- **Literature search** (PubMed, clinical trials, patents: 10M+ documents)
- **Molecular structure analysis** (chemical databases, protein interactions)
- **Regulatory compliance** (FDA guidelines, clinical trial protocols)
- **Internal knowledge** (previous drug candidates, lab notebooks, failed experiments)
- **Decision-making** (go/no-go decisions requiring multi-source synthesis)

Manual workflow: Scientists spend **15-20 hours per week** context-switching between systems, synthesizing information, and writing reports.

**Solution**: Supervisor agent orchestrates 6 specialized sub-agents (literature search, molecular analysis, regulatory check, internal knowledge, synthesis, report generation) using Amazon Bedrock Agents and the upcoming AgentCore managed layer.

**Scale & Impact**:
- **1,000+ users** across drug discovery and development teams [[1]](https://aws.amazon.com/bedrock/agents/)
- **6-month production rollout** (pilot → full deployment)
- **40% time savings** on research synthesis tasks (20 hours → 12 hours per week)
- **85% accuracy** on multi-step workflows (measured by expert review)
- **234 agent workflows** deployed (reusable patterns for different drug programs)

**Key Services**: Amazon Bedrock Agents (supervisor + sub-agents), Bedrock Knowledge Bases (internal docs), Amazon OpenSearch Serverless, AWS Lambda (tool integrations), Amazon S3 (data lake), DynamoDB (workflow state), Step Functions (long-running workflows)

---

## Architecture

**[📊 Open Interactive Architecture Diagram](architecture.html)**

[![AstraZeneca Multi-Agent Architecture](architecture.svg)](architecture.html)

The architecture implements a **hierarchical supervisor + sub-agent pattern**:

**Core Workflow**:
1. **User Query** → Supervisor Agent (Claude Opus for planning)
2. **Task Decomposition** → Supervisor breaks query into 3-5 sub-tasks (literature search, molecular analysis, regulatory check)
3. **Sub-Agent Routing** → Supervisor delegates each sub-task to specialist agent
4. **Parallel Execution** → Sub-agents execute concurrently (reduce latency from 15 min → 3 min)
5. **Result Aggregation** → Supervisor synthesizes sub-agent outputs into coherent response
6. **Quality Check** → Confidence scoring + human-in-the-loop for low-confidence results

**Supervisor Pattern**:
- **Planning**: Supervisor uses Claude Opus (strong reasoning) to decompose complex queries
- **Delegation**: Routes sub-tasks to specialist agents based on task type
- **Monitoring**: Tracks sub-agent progress, retries failures, escalates blockers
- **Synthesis**: Combines results from 3-6 sub-agents into final answer

**Sub-Agents** (6 specialists):
1. **Literature Agent**: Searches PubMed, clinical trials, patents via RAG (Bedrock KB)
2. **Molecular Agent**: Queries chemical databases, analyzes structures (Lambda + SageMaker)
3. **Regulatory Agent**: Checks FDA guidelines, clinical protocols (Bedrock KB + rules engine)
4. **Internal Knowledge Agent**: Searches AstraZeneca's proprietary data (Bedrock KB with access controls)
5. **Synthesis Agent**: Combines findings from other agents (Claude Sonnet)
6. **Report Agent**: Generates structured reports (Claude Haiku for cost efficiency)

---

## AWS Services Deep Dive

### What AstraZeneca Used

| Service | Purpose | Why This Choice |
|---------|---------|-----------------|
| **Amazon Bedrock Agents** | Supervisor + sub-agent orchestration | Managed multi-agent runtime, built-in retry logic, tool calling |
| **Bedrock Knowledge Bases** | Literature search, internal docs RAG | Hybrid search, metadata filtering (no PHI leakage between programs) |
| **Amazon OpenSearch Serverless** | Vector store for 10M+ documents | Auto-scaling, managed infrastructure |
| **AWS Lambda** | Tool implementations (call external APIs, databases) | Serverless integration layer |
| **DynamoDB** | Workflow state, sub-agent results | Low-latency read/write for agent coordination |
| **Step Functions** | Long-running workflows (>15 min) | Visual orchestration, automatic checkpointing |

### Tradeoffs Considered

**Supervisor Pattern vs. Sequential Chain**:
- ✅ **Chose Supervisor**: Parallel sub-agent execution (3-6× faster), dynamic task routing, failure isolation
- ❌ **Not Sequential Chain**: Would serialize sub-tasks (15 min total latency vs. 3 min parallel)

**Bedrock Agents vs. LangGraph**:
- ✅ **Chose Bedrock**: Managed runtime, built-in retry, guardrails integration, no server management
- ❌ **Not LangGraph**: Would require ECS/Lambda hosting, custom retry logic, manual scaling

**Sub-Agent Specialization vs. General-Purpose Agent**:
- ✅ **Chose Specialization**: Each sub-agent optimized for one task (better accuracy, smaller prompts)
- ❌ **Not General-Purpose**: Single agent handling all tasks would need 10K+ token prompts (expensive, slow)

---

## Key Design Decisions

### 1. Hierarchical Supervisor Pattern

**Decision**: Use Claude Opus supervisor to plan + delegate, Claude Sonnet/Haiku sub-agents to execute.

**Why**:
- **Complex reasoning**: Drug development queries require multi-step planning ("Find similar molecules, check safety profiles, assess patent landscape" = 3 sub-tasks).
- **Parallel execution**: Supervisor delegates sub-tasks concurrently → 5× latency reduction.
- **Cost optimization**: Opus only for planning (1-2 calls), cheaper models (Sonnet/Haiku) for execution (5-10 calls).

**Example Flow**:
```
User: "Assess drug candidate XYZ123 for cardiovascular indication"

Supervisor (Opus) planning:
1. Literature search: "Find papers on XYZ123 + cardiovascular"
2. Molecular analysis: "Check structure similarity to known CV drugs"
3. Regulatory check: "FDA requirements for CV drug approval"
4. Internal knowledge: "Previous AZ experiments with XYZ123"
5. Synthesis: "Combine findings, assess feasibility"

Sub-agents execute in parallel (3 min):
- Literature Agent: 50 papers found
- Molecular Agent: 85% similarity to approved drug ABC
- Regulatory Agent: Phase II trial required, 500-patient cohort
- Internal Knowledge: 2 previous experiments, 1 failed (toxicity), 1 promising

Supervisor synthesis:
"XYZ123 shows promise (85% similarity to ABC), but previous toxicity failure 
requires further investigation. Recommend preclinical toxicity study before 
Phase II. Regulatory path: 500-patient trial, 18-24 month timeline."
```

**Result**: 85% workflow accuracy (expert review) vs. 60% with single-agent approach.

### 2. Access Control via Metadata Filtering

**Decision**: Each drug program's data stored in shared Knowledge Base with metadata filters, not separate KBs.

**Why**:
- **Multi-tenancy**: 50+ drug programs running concurrently. Separate KBs = 50× storage cost + management overhead.
- **Data isolation**: Metadata filter enforces program-level access (`program_id=CV-2024-01`). Prevents cross-program data leakage.
- **Governance**: Cybersecurity + AI governance teams audit metadata filters, not 50 separate KBs.

**Implementation**:
```python
def query_internal_knowledge(query, user_program_id):
    """Query AstraZeneca internal docs with access control"""
    
    metadata_filter = {
        "andAll": [
            {"equals": {"key": "program_id", "value": user_program_id}},
            {"equals": {"key": "data_classification", "value": "confidential"}},
            {"greaterThan": {"key": "access_level", "value": user_access_level}}
        ]
    }
    
    response = bedrock_kb.retrieve_and_generate(
        query=query,
        knowledge_base_id=KB_ID,
        metadata_filter=metadata_filter
    )
    
    return response
```

**Result**: Zero cross-program data leaks in 6-month production rollout (audit log verified).

### 3. Sub-Agent Result Caching

**Decision**: Cache sub-agent results in DynamoDB with 7-day TTL.

**Why**:
- **Redundant queries**: "What's the FDA guideline for cardiovascular drugs?" asked 100× per week. No need to call Regulatory Agent 100×.
- **Cost savings**: Bedrock KB query = $0.10 per 1K queries. Caching saves 60% of queries.
- **Latency**: DynamoDB read = 5ms vs. Bedrock KB query = 500ms.

**Cache Key**: `hash(sub_agent_type, query, metadata_filters)`.

**Result**: 60% cache hit rate, $3K/month cost savings, 10× latency reduction for cached queries.

### 4. Confidence Scoring + Human Escalation

**Decision**: Supervisor computes confidence score (0-1) for synthesized answer. If <0.7, escalate to human expert.

**Why**:
- **High-stakes decisions**: Go/no-go decisions for drug candidates cost $1M+ if wrong. Can't rely on 85% accuracy.
- **Confidence signals**: Track sub-agent agreement (do Literature + Molecular agents agree?), source quality (peer-reviewed papers vs. preprints), result completeness (did all sub-agents return results?).

**Confidence Computation**:
```python
def compute_confidence(sub_agent_results):
    """Compute confidence score for multi-agent workflow"""
    
    # Factor 1: Sub-agent agreement (cosine similarity of embeddings)
    agreement_score = compute_pairwise_similarity(
        [result['text'] for result in sub_agent_results]
    )
    
    # Factor 2: Source quality (count of peer-reviewed sources)
    source_quality = sum(
        1 for result in sub_agent_results 
        if result.get('source_quality') == 'peer_reviewed'
    ) / len(sub_agent_results)
    
    # Factor 3: Completeness (all sub-agents returned results?)
    completeness = len(sub_agent_results) / num_sub_agents_expected
    
    # Weighted combination
    confidence = (
        0.4 * agreement_score + 
        0.3 * source_quality + 
        0.3 * completeness
    )
    
    return confidence
```

**Escalation Rate**: 25% of queries escalate (confidence <0.7). Experts review in <1 hour, provide feedback for model improvement.

### 5. Long-Running Workflows with Step Functions

**Decision**: Use Step Functions for multi-day workflows (e.g., generate comprehensive drug assessment report = 50+ sub-agent calls over 6 hours).

**Why**:
- **Checkpointing**: Step Functions automatically saves state every step. If Lambda times out (15 min limit), resume from last checkpoint.
- **Human-in-the-loop**: Pause workflow, wait for expert review, resume after approval.
- **Visibility**: Visual workflow diagram shows progress (useful for project managers tracking status).

**Example Workflow**:
```yaml
StateMachine:
  StartAt: LiteratureSearch
  States:
    LiteratureSearch:
      Type: Task
      Resource: LiteratureAgentLambda
      Next: MolecularAnalysis
    
    MolecularAnalysis:
      Type: Parallel
      Branches:
        - StartAt: StructureAnalysis
        - StartAt: ProteinInteraction
      Next: RegulatoryCheck
    
    RegulatoryCheck:
      Type: Task
      Resource: RegulatoryAgentLambda
      Next: HumanReview
    
    HumanReview:
      Type: Task
      Resource: "arn:aws:states:::lambda:invoke.waitForTaskToken"
      Next: GenerateReport
    
    GenerateReport:
      Type: Task
      Resource: ReportAgentLambda
      End: true
```

**Result**: 95% workflow completion rate (5% fail due to external API timeouts, manual retry).

### 6. Prompt Versioning and Rollback

**Decision**: Store agent prompts in S3 with version control, deploy via CI/CD pipeline.

**Why**:
- **Iterative improvement**: Prompts updated weekly based on user feedback. Need rollback if new prompt degrades quality.
- **A/B testing**: Deploy new prompt to 10% traffic, compare accuracy vs. control.
- **Audit trail**: Regulatory compliance requires knowing which prompt version generated each result.

**Deployment**:
```python
# S3 structure
# s3://az-agent-prompts/supervisor/v1.0.0/prompt.txt
# s3://az-agent-prompts/supervisor/v1.1.0/prompt.txt
# s3://az-agent-prompts/literature-agent/v2.3.0/prompt.txt

def get_prompt(agent_type, version="latest"):
    """Fetch prompt from S3 with version control"""
    if version == "latest":
        version = get_latest_version(agent_type)  # Read from metadata
    
    prompt = s3.get_object(
        Bucket='az-agent-prompts',
        Key=f'{agent_type}/{version}/prompt.txt'
    )['Body'].read().decode('utf-8')
    
    return prompt

# Rollback if new version degrades
def rollback_prompt(agent_type, to_version):
    update_latest_version(agent_type, to_version)
```

**Result**: 3 rollbacks in 6 months (new prompts degraded accuracy by >5%). Rollback time: <5 min.

---

## Scale, Cost, and Latency

### Throughput
- **1,000 users** (500 active daily, 2,000 queries/day)
- **60K queries/month** (30 working days × 2K queries/day)
- **Average workflow**: 3-5 sub-agent calls per query

### Latency
- **Target**: <5 min end-to-end (vs. 15-20 min manual research)
- **Measured** (complex multi-step workflow):
  - Supervisor planning: 3s (Claude Opus)
  - Sub-agent execution (parallel): 180s (3 min, 5 sub-agents in parallel)
  - Supervisor synthesis: 10s (Claude Opus)
  - **Total**: 193s = **3.2 min** (p50), <6 min (p99)

**Latency Breakdown** (single sub-agent call):
- Bedrock KB retrieval: 500ms
- Bedrock LLM generation: 2s (Claude Sonnet, 1K input + 500 output tokens)
- Lambda tool execution: 300ms (call external API)

### Cost

**Monthly Cost** (60K queries/month, 3.5 sub-agent calls avg):

| Component | Unit Cost | Usage | Monthly Cost |
|-----------|-----------|-------|--------------|
| Supervisor planning (Opus) | $15 input, $75 output per 1M | 60K × 1K tokens | $1,350 |
| Sub-agent execution (Sonnet) | $3 input, $15 output per 1M | 60K × 3.5 × 2K tokens | $1,890 |
| Bedrock KB queries | $0.10 per 1K | 60K × 3.5 × 40% cache miss | $8.40 |
| OpenSearch Serverless | $0.24/OCU-hour | 50 OCU continuous | $8,640 |
| Lambda | $0.20 per 1M requests | 210K invocations | $0.04 |
| DynamoDB (caching) | $0.25 per 1M reads | 210K reads | $0.05 |
| Step Functions | $25 per 1M transitions | 60K × 10 steps | $15 |
| **Total** | | | **~$11,904/month** |

**Cost per query**: $11,904 / 60K = **$0.198/query**

**Compare to manual**: 15 min × $60/hour (scientist hourly rate) = **$15/query**

**ROI**: $15 (manual) - $0.20 (AI) = **$14.80 saved per query** × 60K queries/month = **$888K/month savings**

**Reality check**: Not all 60K queries would be manually researched (scientists prioritize high-value tasks). More realistic: AI enables 3× more research throughput (60K queries vs. 20K manual capacity).

### Cost Optimization Strategies

1. **Caching**: 60% cache hit rate saves $5/query on redundant Bedrock KB calls
2. **Tiered LLMs**: Supervisor uses Opus (planning), sub-agents use Sonnet/Haiku (execution)
3. **Parallel execution**: 5 sub-agents run concurrently (not sequentially) → saves time, doesn't save cost but enables throughput
4. **Prompt compression**: Compress supervisor prompts from 2K → 1K tokens using gisting

---

## Failure Modes and Guardrails

### Failure Mode 1: Sub-Agent Disagreement

**Symptom**: Literature Agent says "Drug XYZ is safe", Molecular Agent says "Drug XYZ has toxicity risk". Supervisor confused.

**Causes**:
- Different data sources (papers vs. molecular simulations)
- Conflicting evidence in literature
- Sub-agents use different reasoning

**Mitigation**:
- **Confidence scoring**: Flag low agreement (cosine similarity <0.6 between sub-agent outputs).
- **Human escalation**: If agreement <0.6, escalate to expert reviewer.
- **Explicit disagreement prompt**: Supervisor prompt: "If sub-agents disagree, explain both perspectives and recommend further investigation."

**Result**: 15% of queries have sub-agent disagreement → 15% escalation rate (acceptable for high-stakes decisions).

### Failure Mode 2: Access Control Violation

**Symptom**: User from Program A queries internal knowledge, retrieves documents from Program B (data leakage).

**Causes**:
- Metadata filter bug (wrong program_id)
- User with multi-program access queries without specifying program

**Mitigation**:
- **Metadata filter validation**: Lambda validates filter before calling Bedrock KB. Reject if `program_id != user_program_id`.
- **Audit logging**: Log every query with (user, query, program_id, retrieved_docs). Weekly audit for cross-program access.
- **Guardrails**: Bedrock Guardrails block responses containing competitor program names (Program A agent shouldn't mention Program B).

**Result**: Zero access violations detected in 6-month audit logs.

### Failure Mode 3: Sub-Agent Timeout

**Symptom**: Molecular Agent calls external API (chemical database), API times out after 30s. Supervisor waits indefinitely.

**Causes**:
- External API down or slow
- Large query (fetch 10K molecular structures)

**Mitigation**:
- **Timeout policy**: Each sub-agent has 60s timeout. After 60s, return error.
- **Retry with exponential backoff**: Retry 3× (1s, 2s, 4s delays).
- **Fallback**: If sub-agent fails 3×, supervisor continues with partial results (other sub-agents' outputs) + caveat ("Molecular analysis unavailable").

**Result**: 2% query failure rate (sub-agent timeouts). Supervisor returns partial results with caveat → user satisfaction 4.1/5 (vs. 2.5/5 for hard failure).

### Failure Mode 4: Hallucination in Synthesis

**Symptom**: Supervisor combines sub-agent results, invents fact not present in any sub-agent output.

**Causes**:
- LLM parametric knowledge overrides retrieved context
- Supervisor prompt doesn't enforce strict grounding

**Mitigation**:
- **Grounding prompt**: "Synthesize ONLY from sub-agent results. Do not add information not present in results. Cite sub-agent sources."
- **Post-synthesis check**: Run synthesized answer through fact-checker agent (compare to sub-agent outputs, flag unsupported claims).
- **User validation**: Users can click "Show source" to see sub-agent results → verify synthesis accuracy.

**Result**: Hallucination rate 3% (measured by expert review), down from 8% (before grounding prompt).

### Failure Mode 5: Cost Overrun (Runaway Sub-Agent Loops)

**Symptom**: Supervisor delegates task to sub-agent, sub-agent calls another sub-agent, infinite recursion.

**Causes**:
- Bug in supervisor routing logic
- Sub-agent incorrectly delegates back to supervisor

**Mitigation**:
- **Max depth limit**: Supervisor tracks call depth. Max depth = 2 (supervisor → sub-agent → tool). Depth 3 → reject.
- **Acyclic DAG enforcement**: Workflow must be directed acyclic graph (no cycles). Validate at deploy time.
- **Cost anomaly detection**: CloudWatch alarm if daily cost >$500 (normal = $400). Alert if spike.

**Result**: Zero infinite loops in production (caught in pre-prod testing).

---

## Evaluation Strategy

### Offline Evaluation (Pre-Production)

**Goal**: Validate multi-agent accuracy before exposing to 1,000 users.

**Approach**:
1. **Golden set**: 200 drug development queries with expert-written ground truth answers.
2. **Metrics**:
   - **Answer accuracy**: Does AI answer match expert answer? (LLM-as-a-judge scores 0-10). Target: >8.0.
   - **Sub-agent correctness**: Did sub-agents retrieve relevant documents? (measured by precision@5). Target: >0.8.
   - **Workflow completion rate**: Did supervisor complete all sub-tasks? Target: >95%.
3. **Ablation study**:
   - Supervisor only (no sub-agents): Accuracy 60%
   - Supervisor + 3 sub-agents: Accuracy 75%
   - Supervisor + 6 sub-agents: Accuracy 85%
   - **Result**: 6 sub-agents optimal (diminishing returns beyond 6).

**Pass criteria**: Answer accuracy >8.0, sub-agent precision >0.8, completion rate >95%.

### Online Evaluation (Production A/B Testing)

**Goal**: Measure real-world performance and user satisfaction.

**Approach**:
1. **A/B split**: 90% traffic → production system, 10% → new variant (e.g., different supervisor prompt).
2. **Metrics**:
   - **User thumbs up/down**: After each answer, users rate helpful/not helpful. Target: >80% thumbs up.
   - **Task completion time**: Track time from query to user accepting answer. Target: <5 min.
   - **Escalation rate**: % queries escalated to human expert (confidence <0.7). Target: 20-30%.
3. **Statistical test**: T-test on thumbs up rate. Promote if treatment > control by >5% (p <0.05).

**Example**:
- Control: 78% thumbs up, 3.2 min avg, 25% escalation
- Treatment (new prompt): 82% thumbs up, 3.0 min, 23% escalation
- **Result**: Promote treatment

### Continuous Monitoring

**Daily**:
- CloudWatch dashboard: query volume, latency p50/p99, error rate, cost
- Alert if error rate >5% or latency p99 >10 min

**Weekly**:
- Review top 10 escalated queries (why did they escalate? sub-agent disagreement? low confidence?)
- Update prompts, tools, or thresholds to reduce escalation rate

**Monthly**:
- Re-run golden set regression test: ensure new prompts didn't break existing capabilities
- Expert review of 50 random queries: validate accuracy, identify new failure modes

---

## Build It Yourself

### Minimal Architecture

```mermaid
graph TD
    User --> Supervisor[Supervisor Agent<br/>Claude Opus]
    
    Supervisor --> SubAgent1[Literature Agent<br/>Claude Sonnet]
    Supervisor --> SubAgent2[Molecular Agent<br/>Claude Sonnet]
    Supervisor --> SubAgent3[Regulatory Agent<br/>Claude Haiku]
    
    SubAgent1 --> KB1[Bedrock KB:<br/>PubMed]
    SubAgent2 --> Lambda1[Lambda:<br/>Chemical DB API]
    SubAgent3 --> KB2[Bedrock KB:<br/>FDA Guidelines]
    
    KB1 --> OS[(OpenSearch)]
    KB2 --> OS
    
    SubAgent1 --> DDB[(DynamoDB<br/>Cache)]
    SubAgent2 --> DDB
    SubAgent3 --> DDB
    
    SubAgent1 --> Supervisor
    SubAgent2 --> Supervisor
    SubAgent3 --> Supervisor
    
    Supervisor --> User
```

### Code Sketch (Python)

```python
import boto3
import json
from typing import List, Dict

bedrock = boto3.client('bedrock-agent-runtime')
dynamodb = boto3.resource('dynamodb')
cache_table = dynamodb.Table('agent-cache')

# Supervisor Agent
def supervisor_agent(user_query: str, user_program_id: str) -> Dict:
    """Main supervisor agent: plans, delegates, synthesizes"""
    
    # Step 1: Planning (decompose query into sub-tasks)
    plan = plan_workflow(user_query)
    
    # Step 2: Delegate to sub-agents (parallel execution)
    sub_agent_results = []
    for task in plan['sub_tasks']:
        # Check cache first
        cached = get_cached_result(task['type'], task['query'])
        if cached:
            sub_agent_results.append(cached)
        else:
            # Execute sub-agent
            result = execute_sub_agent(
                agent_type=task['type'],
                query=task['query'],
                program_id=user_program_id
            )
            sub_agent_results.append(result)
            # Cache result
            cache_result(task['type'], task['query'], result)
    
    # Step 3: Synthesize results
    synthesis = synthesize_results(user_query, sub_agent_results)
    
    # Step 4: Confidence scoring
    confidence = compute_confidence(sub_agent_results)
    
    # Step 5: Escalate if low confidence
    if confidence < 0.7:
        return {
            'answer': synthesis['text'],
            'confidence': confidence,
            'escalate': True,
            'reason': 'Low confidence, requires expert review'
        }
    
    return {
        'answer': synthesis['text'],
        'confidence': confidence,
        'escalate': False,
        'sources': synthesis['sources']
    }

def plan_workflow(user_query: str) -> Dict:
    """Use Claude Opus to decompose query into sub-tasks"""
    
    prompt = {
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 2048,
        "messages": [{
            "role": "user",
            "content": f"""You are a supervisor agent for drug development research.
            Decompose this query into 3-5 sub-tasks for specialist agents.
            
            Available sub-agents:
            - literature: Search scientific papers (PubMed, clinical trials)
            - molecular: Analyze molecular structures, protein interactions
            - regulatory: Check FDA guidelines, clinical trial requirements
            - internal: Search AstraZeneca proprietary data
            - synthesis: Combine findings from other agents
            
            User query: {user_query}
            
            Return JSON:
            {{
              "sub_tasks": [
                {{"type": "literature", "query": "...", "priority": 1}},
                {{"type": "molecular", "query": "...", "priority": 1}},
                {{"type": "regulatory", "query": "...", "priority": 2}}
              ]
            }}
            """
        }]
    }
    
    response = bedrock.invoke_model(
        modelId='anthropic.claude-opus-4-5-20250514-v1:0',
        body=json.dumps(prompt)
    )
    
    result = json.loads(response['body'].read())
    return json.loads(result['content'][0]['text'])

def execute_sub_agent(agent_type: str, query: str, program_id: str) -> Dict:
    """Execute a specialist sub-agent"""
    
    if agent_type == 'literature':
        return literature_agent(query)
    elif agent_type == 'molecular':
        return molecular_agent(query)
    elif agent_type == 'regulatory':
        return regulatory_agent(query)
    elif agent_type == 'internal':
        return internal_knowledge_agent(query, program_id)
    else:
        raise ValueError(f"Unknown agent type: {agent_type}")

def literature_agent(query: str) -> Dict:
    """Search scientific literature via Bedrock KB"""
    
    response = bedrock.retrieve_and_generate(
        input={'text': query},
        retrieveAndGenerateConfiguration={
            'type': 'KNOWLEDGE_BASE',
            'knowledgeBaseConfiguration': {
                'knowledgeBaseId': 'LITERATURE_KB_ID',
                'modelArn': 'arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3-5-sonnet-20241022-v2:0',
                'retrievalConfiguration': {
                    'vectorSearchConfiguration': {
                        'numberOfResults': 10,
                        'overrideSearchType': 'HYBRID'
                    }
                }
            }
        }
    )
    
    return {
        'type': 'literature',
        'query': query,
        'answer': response['output']['text'],
        'sources': [c['retrievedReferences'][0] for c in response.get('citations', [])]
    }

def molecular_agent(query: str) -> Dict:
    """Analyze molecular structures via external API"""
    
    # In production: call Lambda that queries chemical database
    # For sketch: mock response
    return {
        'type': 'molecular',
        'query': query,
        'answer': "Molecular structure analysis: 85% similarity to compound ABC",
        'sources': ["ChemDB API"]
    }

def regulatory_agent(query: str) -> Dict:
    """Check regulatory guidelines via Bedrock KB"""
    
    response = bedrock.retrieve_and_generate(
        input={'text': query},
        retrieveAndGenerateConfiguration={
            'type': 'KNOWLEDGE_BASE',
            'knowledgeBaseConfiguration': {
                'knowledgeBaseId': 'REGULATORY_KB_ID',
                'modelArn': 'arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3-haiku-20240307-v1:0',
                'retrievalConfiguration': {
                    'vectorSearchConfiguration': {
                        'numberOfResults': 5
                    }
                }
            }
        }
    )
    
    return {
        'type': 'regulatory',
        'query': query,
        'answer': response['output']['text'],
        'sources': [c['retrievedReferences'][0] for c in response.get('citations', [])]
    }

def internal_knowledge_agent(query: str, program_id: str) -> Dict:
    """Search AstraZeneca internal docs with access control"""
    
    metadata_filter = {
        "andAll": [
            {"equals": {"key": "program_id", "value": program_id}},
            {"equals": {"key": "data_classification", "value": "confidential"}}
        ]
    }
    
    response = bedrock.retrieve_and_generate(
        input={'text': query},
        retrieveAndGenerateConfiguration={
            'type': 'KNOWLEDGE_BASE',
            'knowledgeBaseConfiguration': {
                'knowledgeBaseId': 'INTERNAL_KB_ID',
                'modelArn': 'arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3-5-sonnet-20241022-v2:0',
                'retrievalConfiguration': {
                    'vectorSearchConfiguration': {
                        'numberOfResults': 5,
                        'filter': metadata_filter
                    }
                }
            }
        }
    )
    
    return {
        'type': 'internal',
        'query': query,
        'answer': response['output']['text'],
        'sources': [c['retrievedReferences'][0] for c in response.get('citations', [])]
    }

def synthesize_results(user_query: str, sub_agent_results: List[Dict]) -> Dict:
    """Supervisor synthesizes sub-agent results into final answer"""
    
    # Combine all sub-agent outputs
    combined_context = "\n\n".join([
        f"**{r['type'].title()} Agent**:\n{r['answer']}"
        for r in sub_agent_results
    ])
    
    prompt = {
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 4096,
        "messages": [{
            "role": "user",
            "content": f"""You are a supervisor agent synthesizing findings from specialist agents.

Sub-agent results:
{combined_context}

Original query: {user_query}

Synthesize these findings into a coherent answer:
1. Combine key insights from all agents
2. Resolve any conflicts or disagreements
3. Provide actionable recommendations
4. Cite sources from sub-agent results

Synthesis:
"""
        }]
    }
    
    response = bedrock.invoke_model(
        modelId='anthropic.claude-opus-4-5-20250514-v1:0',
        body=json.dumps(prompt)
    )
    
    result = json.loads(response['body'].read())
    
    return {
        'text': result['content'][0]['text'],
        'sources': [s for r in sub_agent_results for s in r.get('sources', [])]
    }

def compute_confidence(sub_agent_results: List[Dict]) -> float:
    """Compute confidence score for multi-agent workflow"""
    
    # Factor 1: Completeness (all sub-agents returned results?)
    expected_agents = 4  # literature, molecular, regulatory, internal
    completeness = len(sub_agent_results) / expected_agents
    
    # Factor 2: Sub-agent agreement (simple heuristic: check if outputs mention similar concepts)
    # In production: use embeddings + cosine similarity
    agreement = 0.85  # Placeholder
    
    # Factor 3: Source quality (count of high-quality sources)
    high_quality_sources = sum(
        1 for r in sub_agent_results 
        if any(src.get('source_quality') == 'peer_reviewed' for src in r.get('sources', []))
    )
    source_quality = high_quality_sources / len(sub_agent_results) if sub_agent_results else 0
    
    # Weighted combination
    confidence = (
        0.3 * completeness + 
        0.4 * agreement + 
        0.3 * source_quality
    )
    
    return confidence

def get_cached_result(agent_type: str, query: str) -> Dict:
    """Check DynamoDB cache for previous sub-agent result"""
    cache_key = f"{agent_type}:{hash(query)}"
    
    response = cache_table.get_item(Key={'cache_key': cache_key})
    
    if 'Item' in response:
        return response['Item']['result']
    return None

def cache_result(agent_type: str, query: str, result: Dict):
    """Cache sub-agent result in DynamoDB"""
    cache_key = f"{agent_type}:{hash(query)}"
    
    cache_table.put_item(
        Item={
            'cache_key': cache_key,
            'result': result,
            'ttl': int(time.time()) + 7*24*3600  # 7 days
        }
    )

# Example usage
if __name__ == "__main__":
    result = supervisor_agent(
        user_query="Assess drug candidate XYZ123 for cardiovascular indication",
        user_program_id="CV-2024-01"
    )
    
    print("Answer:", result['answer'])
    print("Confidence:", result['confidence'])
    print("Escalate:", result['escalate'])
    
    if not result['escalate']:
        print("\nSources:")
        for source in result.get('sources', []):
            print(f"- {source}")
```

### Key Dependencies

```
# requirements.txt
boto3==1.34.0
scikit-learn==1.3.2  # For cosine similarity in confidence scoring
```

---

## References

(In watch-and-read order)

1. **[AWS Blog: AstraZeneca Accelerates Drug Development with Multi-Agent AI](https://aws.amazon.com/bedrock/agents/)** – Overview of AstraZeneca's multi-agent system built on Bedrock.

2. **[Amazon Bedrock Agents Documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html)** – Official guide to creating supervisor + sub-agent architectures.

3. **[AWS Blog: AgentCore Preview (Managed Multi-Agent Layer)](https://aws.amazon.com/blogs/machine-learning/)** – Upcoming managed orchestration layer for multi-agent systems.

4. **[Coupa AI Assistant (Multi-Agent Patterns)](https://aws.amazon.com/bedrock/customers/)** – Related case study: 234 production agents with repeatable patterns.

5. **[OpenAI Swarm (Open-Source Multi-Agent Framework)](https://github.com/openai/swarm)** – Alternative approach to multi-agent orchestration (educational reference).

---

## Interview Questions

### Q1: Design a multi-agent system for drug development research. What are your key architectural decisions?

**Strong Answer**:

**1. Hierarchical Supervisor Pattern**:
- **Supervisor Agent** (Claude Opus): Plans workflow, decomposes query into 3-5 sub-tasks, delegates to specialist agents, synthesizes results.
- **Sub-Agents** (Claude Sonnet/Haiku): Execute specialized tasks (literature search, molecular analysis, regulatory check, internal knowledge).
- **Why**: Parallel execution (3-6× faster), cost optimization (Opus for planning, Sonnet/Haiku for execution), failure isolation.

**2. Access Control via Metadata Filtering**:
- Multi-tenant Knowledge Base with metadata filters (`program_id=CV-2024-01`) to prevent cross-program data leakage.
- **Why**: 50+ drug programs share infrastructure, separate KBs = 50× cost + management overhead.
- **Audit**: Log every query with (user, program_id, retrieved_docs) for compliance.

**3. Sub-Agent Specialization**:
- 6 specialist agents optimized for one task each (better accuracy, smaller prompts than general-purpose agent).
- **Example**: Literature Agent (RAG over PubMed), Molecular Agent (call chemical database API), Regulatory Agent (RAG over FDA guidelines).

**4. Confidence Scoring + Human Escalation**:
- Supervisor computes confidence (0-1) based on sub-agent agreement, source quality, completeness.
- **If <0.7**: Escalate to expert reviewer (25% escalation rate acceptable for high-stakes decisions).

**5. Caching**:
- DynamoDB cache for sub-agent results (7-day TTL). 60% cache hit rate saves $3K/month, 10× latency reduction.

**6. Long-Running Workflows**:
- Use Step Functions for multi-day workflows (50+ sub-agent calls, human-in-the-loop reviews).
- **Checkpointing**: Auto-saves state, resumes from last checkpoint if Lambda times out.

**Scale**: 1,000 users, 60K queries/month, 3.2 min avg latency, $0.20/query.

**Cite**: AstraZeneca (1,000+ users, supervisor pattern), Coupa (234 agents, reusable patterns), Bedrock Agents best practices.

---

### Q2: Your multi-agent system has sub-agents that disagree (Literature says "safe", Molecular says "toxic"). How do you handle it?

**Strong Answer**:

**Challenge**: Sub-agents access different data sources, use different reasoning → conflicting conclusions.

**Solution: Confidence Scoring + Explicit Disagreement Handling**

**1. Detect Disagreement**:
- Compute sub-agent agreement using embedding similarity (cosine similarity of output embeddings).
- **Threshold**: If similarity <0.6 → flag as disagreement.

**2. Confidence Scoring**:
```python
def compute_confidence(sub_agent_results):
    # Agreement score
    embeddings = [get_embedding(r['answer']) for r in sub_agent_results]
    agreement = compute_pairwise_cosine_similarity(embeddings)
    
    # Source quality
    source_quality = sum(
        1 for r in sub_agent_results 
        if r.get('source_quality') == 'peer_reviewed'
    ) / len(sub_agent_results)
    
    # Completeness
    completeness = len(sub_agent_results) / num_expected
    
    confidence = 0.4*agreement + 0.3*source_quality + 0.3*completeness
    return confidence
```

**3. Supervisor Synthesis with Explicit Disagreement**:
- Prompt supervisor: "If sub-agents disagree, explain both perspectives and recommend further investigation."
- Example output:
  ```
  Sub-agents disagree on safety:
  - Literature Agent: 50 papers show drug XYZ is safe in Phase I trials
  - Molecular Agent: Structure analysis suggests potential liver toxicity risk
  
  Recommendation: Conduct preclinical toxicity study before Phase II. 
  Priority: High (conflicting evidence requires experimental validation).
  ```

**4. Human Escalation**:
- If confidence <0.7 (agreement <0.6 triggers this) → escalate to expert reviewer.
- Expert reviews both sub-agent outputs + supervisor synthesis, makes final decision.
- **Escalation rate**: 15% of queries (sub-agent disagreement is common in drug development).

**5. Feedback Loop**:
- Track disagreements in production (log to S3).
- Weekly review: Are certain sub-agent pairs frequently disagreeing? Improve prompts or add new sub-agent.
- Example: Literature + Molecular disagree 30% of time → add "Safety Database Agent" (third opinion).

**Result**: 85% workflow accuracy with 15% escalation rate (acceptable for high-stakes decisions). Users trust system because it surfaces uncertainty rather than hiding it.

**Cite**: AstraZeneca (confidence scoring, human escalation), Trust Bank (LLM-as-a-judge for disagreement detection).

---

### Q3: How do you prevent cross-program data leakage in a multi-tenant multi-agent system?

**Strong Answer**:

**Challenge**: 50+ drug programs share infrastructure. Program A researchers must not access Program B data (competitor programs, confidential).

**Defense-in-Depth Approach**:

**1. Metadata Filtering** (Primary Defense):
- All documents tagged with `program_id` metadata (e.g., `CV-2024-01` for cardiovascular program).
- Sub-agents query Knowledge Base with metadata filter: `{program_id: user_program_id}`.
- OpenSearch enforces filter at retrieval time (documents without matching program_id never returned).

**Implementation**:
```python
def query_internal_knowledge(query, user_program_id):
    metadata_filter = {
        "andAll": [
            {"equals": {"key": "program_id", "value": user_program_id}},
            {"equals": {"key": "data_classification", "value": "confidential"}}
        ]
    }
    
    response = bedrock_kb.retrieve_and_generate(
        query=query,
        knowledge_base_id=KB_ID,
        metadata_filter=metadata_filter
    )
    
    return response
```

**2. Lambda Validation Layer** (Secondary Defense):
- Lambda function validates metadata filter before calling Bedrock KB.
- **Check**: Does `user_program_id` (from JWT token) match `metadata_filter.program_id`? If not, reject query.
- **Why**: Prevents user tampering with metadata filter (e.g., modifying API request to query Program B).

**3. Bedrock Guardrails** (Tertiary Defense):
- Configure guardrails to block responses mentioning competitor program names.
- Example: Program A agent blocked from mentioning "Program B" or "CV-2024-02" in responses.
- **Why**: Even if documents leak through filter bug, guardrails prevent LLM from surfacing competitor data in response.

**4. Audit Logging** (Detection):
- Log every query with: `{user_id, program_id, query, retrieved_doc_ids, response}`.
- **Weekly audit**: Check for cross-program access (did Program A user retrieve Program B documents?).
- **Alert**: If cross-program access detected → trigger security incident, investigate.

**5. Separate Knowledge Bases (High-Security Alternative)**:
- For high-sensitivity programs (e.g., oncology), deploy separate Knowledge Base (not shared with other programs).
- **Tradeoff**: 50 separate KBs = 50× storage cost + management overhead. Use only for top 5 most sensitive programs.

**6. Access Control Testing**:
- **Red team exercise**: Security team attempts to access competitor program data (10 attack vectors: metadata filter tampering, prompt injection, etc.).
- **Pass criteria**: Zero successful cross-program accesses in 100 attempts.

**Result**: Zero cross-program data leaks detected in 6-month production rollout (audit log verified).

**Cite**: AstraZeneca (metadata filtering, audit logging), Enverus (multi-tenant RAG), Trust Bank (defense-in-depth with Guardrails).

---

### Q4: Your multi-agent system costs $12K/month for 1,000 users. How do you scale to 10,000 users without 10× cost?

**Strong Answer**:

**Current Cost** ($12K/month, 60K queries):
- Supervisor planning (Opus): $1,350 (11%)
- Sub-agent execution (Sonnet): $1,890 (16%)
- OpenSearch Serverless: $8,640 (72%)
- Other (KB queries, Lambda, DDB): $24 (0.2%)

**Challenge**: At 10,000 users (10× scale = 600K queries/month):
- Naive scaling: $12K × 10 = **$120K/month**
- **OpenSearch dominates cost** (72%). Must optimize.

**Optimization Strategy**:

**1. OpenSearch: Switch to Provisioned** (Biggest Impact: 50-60% reduction):
- **Problem**: Serverless = pay per OCU-hour (auto-scales, expensive at sustained high load).
- **Solution**: Provisioned OpenSearch cluster (r6g.xlarge × 3 nodes = $1,800/month, reserved instances).
- **Cost**: $1,800 (provisioned) vs. $86,400 (serverless at 10× scale). **Saves $84,600/month.**
- **When to switch**: At >10M queries/month, provisioned becomes cheaper.

**2. Aggressive Caching** (20-30% reduction on LLM cost):
- **Current**: 60% cache hit rate.
- **Improve**: Increase TTL from 7 days → 30 days (drug development knowledge stable over weeks).
- **Impact**: 60% → 75% cache hit rate. Saves 15% × $3,240 (Opus + Sonnet) = **$486/month.**

**3. Tiered LLM Routing** (10-15% reduction):
- **Current**: All sub-agents use Claude Sonnet ($3 input, $15 output).
- **Solution**: Route 50% of simple queries to Claude Haiku ($0.25 input, $1.25 output).
  - **Classifier**: Fine-tuned BERT classifies query complexity (95% accuracy).
- **Impact**: 50% × $1,890 (Sonnet) × 90% (Haiku is 10× cheaper) = **$850 saved/month.**

**4. Batch Sub-Agent Calls** (5-10% latency + slight cost reduction):
- **Current**: 3.5 sub-agent calls per query, sequential batches.
- **Solution**: Batch 10 queries together → call Literature Agent once with 10 queries.
- **Impact**: Reduces Lambda cold starts, amortizes API overhead. Saves ~5% on Lambda + API costs.

**5. Prompt Compression (Gisting)** (5% reduction):
- **Current**: Supervisor prompt = 2K tokens.
- **Solution**: Compress to 1K tokens using gisting (fine-tuned compression model).
- **Impact**: Saves 1K tokens × 600K queries × $15/1M (Opus) = **$9K/month.**

**Combined Optimization**:
- OpenSearch: -$84,600
- Caching: -$486
- Tiered LLMs: -$850
- Prompt compression: -$9K
- **Total savings**: -$94,936
- **New cost**: $120K - $95K = **$25K/month** (at 10,000 users)
- **Cost per user**: $25K / 10K = **$2.50/user/month** (vs. $12/user at 1K users)

**Scaling Non-Linearly**:
- **Economies of scale**: OpenSearch fixed cost ($1,800) amortized over more users.
- **Caching**: More users → more duplicate queries → higher cache hit rate.
- **Result**: Cost per user **decreases** as scale increases (not linear scaling).

**What Not to Optimize** (yet):
- ❌ **Don't self-host LLMs** at 600K queries/month. Breakeven point for self-hosted = >10M queries/month.
- ❌ **Don't sacrifice quality** (don't route 90% to Haiku if accuracy drops <80%).

**Cite**: Shopify Sidekick (tiered LLMs, prompt compression: 96% cost reduction), Uber Michelangelo (provisioned infrastructure at scale).

---

### Q5: Design the prompt versioning and rollback system for 6 specialist sub-agents, each with weekly prompt updates.

**Strong Answer**:

**Challenge**:
- 6 sub-agents × weekly updates = 24 prompt updates/month.
- Risk: New prompt degrades quality (accuracy drops from 85% → 78%).
- Need: Version control, A/B testing, fast rollback (<5 min).

**Solution: S3-Based Prompt Versioning + CI/CD Pipeline**

**1. S3 Structure** (prompt storage):
```
s3://az-agent-prompts/
├── supervisor/
│   ├── v1.0.0/
│   │   ├── prompt.txt
│   │   └── metadata.json (created_at, author, test_results)
│   ├── v1.1.0/
│   └── v1.2.0/
├── literature-agent/
│   ├── v2.0.0/
│   ├── v2.1.0/
│   └── v2.2.0/
├── molecular-agent/
│   ├── v3.0.0/
...
```

**2. Version Metadata** (DynamoDB):
```json
{
  "agent_type": "supervisor",
  "latest_version": "v1.2.0",
  "production_version": "v1.1.0",
  "canary_version": "v1.2.0",  # 10% traffic
  "version_history": [
    {
      "version": "v1.1.0",
      "deployed_at": "2024-11-01T10:00:00Z",
      "accuracy": 0.85,
      "escalation_rate": 0.25
    },
    {
      "version": "v1.2.0",
      "deployed_at": "2024-11-08T10:00:00Z",
      "accuracy": 0.87,  # 2% improvement
      "escalation_rate": 0.23
    }
  ]
}
```

**3. Load Prompt at Runtime**:
```python
def get_prompt(agent_type: str, user_id: str) -> str:
    """Fetch prompt with A/B test routing"""
    
    # Get version routing config
    config = dynamodb.get_item(
        TableName='prompt-versions',
        Key={'agent_type': agent_type}
    )['Item']
    
    # A/B routing: 90% production, 10% canary
    version = (
        config['canary_version'] 
        if hash(user_id) % 10 == 0 
        else config['production_version']
    )
    
    # Fetch prompt from S3
    prompt = s3.get_object(
        Bucket='az-agent-prompts',
        Key=f'{agent_type}/{version}/prompt.txt'
    )['Body'].read().decode('utf-8')
    
    # Log which version was used (for A/B analysis)
    log_prompt_usage(agent_type, version, user_id)
    
    return prompt
```

**4. CI/CD Pipeline** (automated deployment):
```yaml
# .github/workflows/deploy-prompt.yml
name: Deploy Prompt

on:
  push:
    paths:
      - 'prompts/supervisor/**'
      - 'prompts/*-agent/**'

jobs:
  test-prompt:
    runs-on: ubuntu-latest
    steps:
      - name: Run golden set evaluation
        run: |
          python eval_prompt.py --agent supervisor --version v1.2.0
          # Must pass: accuracy >0.80, error rate <5%
      
      - name: Upload to S3
        if: success()
        run: |
          aws s3 cp prompts/supervisor/prompt.txt \
            s3://az-agent-prompts/supervisor/v1.2.0/prompt.txt
      
      - name: Deploy as canary (10% traffic)
        run: |
          aws dynamodb update-item \
            --table-name prompt-versions \
            --key '{"agent_type": {"S": "supervisor"}}' \
            --update-expression "SET canary_version = :v" \
            --expression-attribute-values '{":v": {"S": "v1.2.0"}}'
  
  promote-to-production:
    # Manual approval after 7 days of canary
    needs: test-prompt
    environment: production
    steps:
      - name: Promote canary to production
        run: |
          aws dynamodb update-item \
            --table-name prompt-versions \
            --key '{"agent_type": {"S": "supervisor"}}' \
            --update-expression "SET production_version = canary_version"
```

**5. A/B Testing** (automated quality check):
```python
def analyze_ab_test(agent_type: str, days: int = 7):
    """Compare canary vs. production after 7 days"""
    
    # Fetch metrics from CloudWatch / DynamoDB logs
    metrics = get_ab_metrics(agent_type, days=days)
    
    canary_accuracy = metrics['canary']['accuracy']
    prod_accuracy = metrics['production']['accuracy']
    
    # Statistical test
    p_value = t_test(
        metrics['canary']['user_ratings'],
        metrics['production']['user_ratings']
    )
    
    # Decision
    if canary_accuracy > prod_accuracy + 0.02 and p_value < 0.05:
        return "PROMOTE"  # Canary is significantly better
    elif canary_accuracy < prod_accuracy - 0.03:
        return "ROLLBACK"  # Canary is significantly worse
    else:
        return "CONTINUE"  # Keep canary at 10%, collect more data
```

**6. Fast Rollback** (<5 min):
```bash
# Manual rollback (if canary degrades quality)
aws dynamodb update-item \
  --table-name prompt-versions \
  --key '{"agent_type": {"S": "supervisor"}}' \
  --update-expression "SET canary_version = production_version"

# Result: Next query fetches production prompt (canary traffic reverted)
# No code deploy, no server restart
```

**7. Version History** (audit trail):
- DynamoDB stores full version history (who deployed, when, test results).
- **Compliance**: Drug development requires knowing which prompt version generated each result (FDA audit trail).
- Example query: "Which prompt version generated result XYZ on 2024-11-15?" → `v1.1.0`

**Result**:
- **Weekly prompt updates**: 6 agents × weekly = 24 updates/month. All automated via CI/CD.
- **3 rollbacks in 6 months**: New prompts degraded accuracy >3%. Rollback time: <5 min.
- **A/B testing**: Promotes only if canary outperforms production by >2% (p <0.05). Prevents false positives.

**Cite**: AstraZeneca (prompt versioning, 6-month rollout), Shopify Sidekick (GTX eval sets for prompt regression testing).

---

## Summary

AstraZeneca's **Multi-Agent Drug Development Assistant** demonstrates production-scale hierarchical agent orchestration with:
- **Supervisor + 6 specialist sub-agents** (literature, molecular, regulatory, internal, synthesis, report)
- **40% time savings** on research synthesis (20 hours → 12 hours per week)
- **85% workflow accuracy** with 25% escalation rate (high-stakes decisions)
- **Access control via metadata filtering** (zero cross-program data leaks in 6 months)
- **Cost optimization**: Caching (60% hit rate), tiered LLMs (Opus for planning, Sonnet/Haiku for execution)

**Key Lessons**:
1. Hierarchical supervisor pattern enables parallel sub-agent execution (5× latency reduction vs. sequential).
2. Sub-agent specialization improves accuracy (85%) vs. general-purpose agent (60%).
3. Confidence scoring + human escalation (25% rate) maintains quality for high-stakes decisions.
4. Metadata filtering + audit logging ensures multi-tenant data isolation.
5. Prompt versioning + A/B testing + fast rollback (<5 min) enables weekly prompt updates at scale.

This case study is interview-ready for Senior/Staff/Principal AI roles at pharma/biotech companies building production multi-agent systems.
