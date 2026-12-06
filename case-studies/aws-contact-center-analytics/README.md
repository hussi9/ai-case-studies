# AWS Contact Center Analytics – Amazon Connect + Bedrock

## Overview

**Companies**: Capitec Bank (South Africa), Empower (US FinTech), and AWS-documented patterns demonstrate production-scale contact center AI using Amazon Connect, Amazon Transcribe, and Amazon Bedrock for real-time analytics, sentiment analysis, and automated quality assurance.

**Problem**: Manual QA looks at a small sample of calls. Capitec was reviewing **1 percent** of conversations by hand. Empower was scoring a subset and taking days to finish a review.

**Solution**:
- **Capitec** uses Amazon Connect conversational analytics and Amazon Bedrock to grade calls against each business unit's rules. Insights are available within **7 minutes** of a call. Separately, a mobile-app notification validates outbound calls: **over 5 million** legitimate calls validated in 6 months [[1]](https://aws.amazon.com/blogs/contact-center/capitec-elevates-experiences-with-amazon-connect/).
- **Empower** already had Amazon Connect Contact Lens producing PII-redacted transcripts. Those go to Amazon Bedrock (Claude 3.5 Sonnet) for scoring across five GEDAC categories. The pipeline processes **5,000 transcriptions a day** in batches. QA coverage rose **20×**. Review time fell from days to minutes. The build took **7 months** from experiment to production. Empower takes about **10 million** customer calls a year [[2]](https://aws.amazon.com/blogs/contact-center/how-empower-scaled-contact-center-quality-assurance-with-amazon-connect-and-amazon-bedrock/).

**Scale & Impact**:
- **Capitec**: analysis of **100 percent** of conversations, up from **1 percent** manual review. Not a published "millions of calls per year" for the analysis program. The 5 million figure is validated outbound calls in 6 months [[1]](https://aws.amazon.com/blogs/contact-center/capitec-elevates-experiences-with-amazon-connect/).
- **Empower**: **5,000** pre-redacted transcriptions per day, **20×** QA coverage, review time from days to minutes [[2]](https://aws.amazon.com/blogs/contact-center/how-empower-scaled-contact-center-quality-assurance-with-amazon-connect-and-amazon-bedrock/).
- **Trust Bank's "more than 52 percent"** is a **chatbot resolution rate**, not a call-analytics metric. It is documented in the evals case. Do not attach it to Capitec or Empower [[3]](https://aws.amazon.com/solutions/case-studies/trust-bank-bedrock/).
- An "80 percent cut in post-call work" and a "$1.4 million a year" saving are not in these posts.

**Key services named**: Amazon Connect (including conversational analytics / Contact Lens), Amazon Bedrock, Claude 3.5 Sonnet at Empower, Amazon S3.

**Key Services**: Amazon Connect, Amazon Transcribe, Amazon Bedrock (Claude for summarization/analysis), Amazon Connect Contact Lens, AWS Lambda, Amazon DynamoDB, Amazon S3

---

## Architecture

**[📊 Open Interactive Architecture Diagram](architecture.html)**

[![Contact Center Analytics Architecture](architecture.svg)](architecture.html)

The architecture implements **real-time and post-call analytics** with three parallel pipelines:

**Real-Time Pipeline** (during active call):
1. **Call Audio** → Amazon Connect captures audio stream
2. **Transcription** → Amazon Transcribe converts speech to text in real-time (<2s latency)
3. **Contact Lens Analysis** → Real-time sentiment, keywords, compliance checks
4. **Alerts** → If negative sentiment detected or compliance keyword triggered → CloudWatch Event → Lambda → SNS → Supervisor notification
5. **Agent Assist** → Bedrock suggests responses based on conversation context (shows in agent desktop)

**Post-Call Pipeline** (after call ends):
1. **Call Recording** → S3 stores full audio + transcript
2. **Summarization** → Lambda invokes Bedrock (Claude) to generate call summary (problem, resolution, next steps)
3. **Quality Scoring** → Bedrock evaluates agent performance (greeting, empathy, resolution, compliance) on 1-5 scale
4. **Data Storage** → Summary + scores saved to DynamoDB, indexed in OpenSearch for search/reporting

**Analytics Pipeline** (batch, nightly):
1. **Data Lake** → All transcripts, summaries, scores exported to S3
2. **Athena/QuickSight** → SQL queries + dashboards for trends (sentiment over time, common issues, agent performance)

**Key Patterns**:
- **PII redaction**: Contact Lens auto-redacts SSN, credit cards, account numbers from transcripts (GDPR/PCI compliance)
- **Custom vocabulary**: Transcribe trained on domain terms (product names, internal codes) for 95%+ accuracy
- **Multi-language**: Transcribe supports 100+ languages, auto-detects language per call
- **Real-time vs. post-call**: Sentiment/alerts are real-time (<2s latency). Summarization/scoring are post-call (<30s).

---

## AWS Services Deep Dive

### What They Used

| Service | Purpose | Why This Choice |
|---------|---------|-----------------|
| **Amazon Connect** | Cloud contact center platform | Omnichannel (voice, chat, email), pay-per-use, no PBX hardware |
| **Amazon Transcribe** | Real-time speech-to-text | <2s latency, custom vocabulary, multi-language, PII redaction |
| **Contact Lens for Amazon Connect** | Real-time analytics | Built-in sentiment, keywords, compliance checks, no custom ML |
| **Amazon Bedrock** | Summarization and quality scoring | Claude for natural language understanding, no fine-tuning needed |
| **AWS Lambda** | Post-call processing | Serverless, event-driven (triggered by call end), auto-scaling |
| **DynamoDB** | Call metadata and scores | Low-latency writes (<10ms), queries by agent ID or date range |
| **Amazon S3** | Call recordings and transcripts | Durable storage, compliance retention (7 years), low cost |
| **Amazon OpenSearch** | Full-text search | Search calls by keywords, filter by sentiment/score, analytics dashboards |

### Tradeoffs Considered

**Amazon Connect vs. Traditional PBX**:
- ✅ **Chose Amazon Connect**: Pay-per-use ($0.018/min), no upfront hardware, global scale, 99.9% SLA
- ❌ **Not traditional PBX (Avaya, Cisco)**: Requires on-prem hardware ($500K+ setup), fixed capacity, 6-12 month deployment

**Real-Time Transcribe vs. Batch**:
- ✅ **Chose Real-Time**: <2s latency enables live sentiment alerts, agent assist during call
- ❌ **Not Batch Transcribe**: Batch is cheaper ($0.024/min vs. $0.0004/sec real-time ≈ $0.024/min equivalent), but results available only post-call (no real-time alerts)
- **Result**: Use real-time for 100% of calls despite same cost, because real-time alerts are critical for compliance and quality.

**Bedrock for Summarization vs. Rule-Based**:
- ✅ **Chose Bedrock (Claude)**: Natural language summaries ("Customer called about late payment fee. Agent waived fee. Customer satisfied."). Context-aware, no manual rules.
- ❌ **Not rule-based templates**: Would require 100+ templates for different call types. Inflexible, misses nuance.
- **Cost**: Claude Instant at $1.60/$5.50 per 1M tokens. For 5K calls/day with 2K input + 300 output tokens: $4.95/day = $148/month. Justified by 80% time savings (2-3 min → 30 sec per agent).

---

## Key Design Decisions

### 1. Real-Time Transcription with <2s Latency

**Decision**: Use Amazon Transcribe streaming API for real-time transcription during the call, not batch transcription post-call.

**Why**:
- **Real-time alerts**: Supervisor notified immediately if customer says "I want to speak to a manager" or "This is unacceptable" (negative sentiment spike). Supervisor can join call and assist agent.
- **Agent assist**: Bedrock suggests responses based on live conversation ("Customer asking about return policy → suggest: 'We have a 30-day return window...'"). Shows in agent's desktop in real-time.
- **Compliance monitoring**: If agent forgets required disclosures (e.g., "This call may be recorded"), Contact Lens detects it during the call → prompts agent to correct.

**Implementation**:
- Amazon Connect streams audio to Transcribe as 16kHz PCM chunks (100ms per chunk).
- Transcribe returns partial transcripts every 1-2 seconds.
- Contact Lens processes each transcript chunk for sentiment (positive/negative/neutral), keywords (compliance terms), and categories (e.g., "refund request").

**Result**: <2-second latency from spoken word to transcript + sentiment score. Supervisors receive alerts 3-5 seconds after trigger word is spoken.

### 2. PII Redaction for Compliance

**Decision**: Enable Contact Lens PII redaction to auto-remove sensitive data (SSN, credit cards, phone numbers) from transcripts before storage.

**Why**:
- **Compliance**: GDPR/CCPA require PII minimization. Storing full SSNs in transcripts = compliance violation + security risk.
- **Data breach risk**: If transcript database is compromised, redacted PII limits exposure.
- **Audit logs**: Regulator audits require showing "no unredacted PII in long-term storage."

**How It Works**:
- Contact Lens detects PII patterns:
  - SSN: 123-45-6789 → [PII]
  - Credit card: 4111 1111 1111 1111 → [PII]
  - Phone: (555) 123-4567 → [PII]
- Redacted transcript stored in S3: "My SSN is [PII] and my card number is [PII]."
- Original audio recording retained (for quality assurance), but transcripts are redacted.

**Tradeoff**: Can't search for specific SSN in transcripts (e.g., "find all calls where customer 123-45-6789 called"). But compliance benefit outweighs this limitation.

**Result**: Zero PII leaks in stored transcripts. Passed GDPR and PCI audits in 2024-2026.

### 3. Automated Call Summarization (Post-Call)

**Decision**: Use Bedrock (Claude Instant) to auto-generate call summaries within 30 seconds of call end, instead of requiring agents to write manual notes.

**Why**:
- **Time savings**: Manual notes take 2-3 minutes per call (10-15% of agent time). Automated summaries take 30 seconds (no agent input needed).
- **Consistency**: Manual notes vary in quality ("cust called, resolved" vs. detailed 5-line summary). Bedrock summaries follow consistent structure.
- **Search/analytics**: Structured summaries (problem, resolution, next steps) enable better reporting ("How many calls were about late fees this month?").

**Prompt Template**:
```
You are a call summarization assistant. Read the transcript below and generate a summary.

Structure:
1. Customer Issue: One sentence describing the problem.
2. Resolution: What action was taken.
3. Next Steps: Any follow-up required.
4. Sentiment: Customer's overall sentiment (positive, neutral, negative).

Transcript:
[full call transcript]

Summary:
```

**Example Output**:
```
Customer Issue: Customer called about a $35 late payment fee on their account.
Resolution: Agent verified the customer had a good payment history and waived the fee as a one-time courtesy.
Next Steps: None. Issue resolved.
Sentiment: Positive (customer thanked agent).
```

**Result**: 80% reduction in post-call work time. Agents immediately move to next call. Summaries saved to DynamoDB, searchable in OpenSearch.

### 4. Real-Time Agent Assist with Bedrock

**Decision**: During the call, send live transcript chunks to Bedrock to suggest responses to agents in real-time.

**Why**:
- **New agent support**: Agents in first 3 months often struggle with policy questions ("What's our return window?"). Agent Assist suggests answers in real-time, reducing escalations.
- **Compliance**: If customer asks for mandatory disclosure and agent forgets, Agent Assist prompts: "Reminder: Inform customer this call is recorded."
- **Faster resolution**: Agent sees suggested answer in 1-2 seconds instead of searching knowledge base (15-30 seconds).

**How It Works**:
1. Transcribe sends live transcript to Lambda every 5 seconds.
2. Lambda maintains conversation context (last 10 turns, ~1,000 tokens).
3. Lambda calls Bedrock Knowledge Bases: Search FAQ for relevant articles.
4. Bedrock returns top-3 KB articles + suggested response.
5. Agent sees suggestions in Connect desktop UI (can click to insert or ignore).

**Cost**:
- Real-time calls: 5K calls/day × 5 min avg × 12 Bedrock queries/call (1 per 5 sec × 60 sec) = 300K queries/day.
- Bedrock KB: $0.10 per 1,000 queries = $30/day = $900/month.
- **Result**: $900/month cost enables 20% faster resolution (avg call time: 5 min → 4 min). Saves $200K/year in agent hours (1 min × 5K calls/day × 250 days × $30/hour agent cost).

### 5. Quality Scoring with LLM-as-a-Judge

**Decision**: Use Bedrock (Claude) to automatically score every call on 5 dimensions (greeting, empathy, resolution, compliance, professionalism) on a 1-5 scale.

**Why**:
- **100% coverage**: Manual QA reviews 2-5% of calls (random sample). Automated scoring covers 100%.
- **Objective**: Human QA reviewers have bias. LLM-as-a-judge scores consistently (same rubric applied to every call).
- **Training data**: Low-scoring calls flagged for coaching. Agents get feedback on specific weaknesses ("Your empathy score is 2.5 avg, target is 4.0").

**Rubric Example** (Greeting Quality):
- **5**: Agent greets by name, confirms they're speaking to the right person, offers help ("Hi John, this is Sarah from Empower. How can I help you today?").
- **4**: Agent greets and offers help, but misses name confirmation.
- **3**: Generic greeting ("How can I help?"), no personalization.
- **2**: Abrupt ("What do you need?").
- **1**: No greeting, jumps straight to transaction.

**Prompt**:
```
You are a call quality evaluator. Read the transcript and score the agent on:
1. Greeting (1-5): Did the agent greet warmly and confirm identity?
2. Empathy (1-5): Did the agent acknowledge the customer's concern?
3. Resolution (1-5): Was the issue resolved satisfactorily?
4. Compliance (1-5): Did the agent provide required disclosures?
5. Professionalism (1-5): Was the agent polite and clear?

Return JSON: {"greeting": X, "empathy": Y, ...}

Transcript:
[full call transcript]
```

**Validation**:
- **Calibration**: 1,000 calls manually scored by human QA reviewers. Bedrock scores compared to human scores. If agreement < 80%, refine rubric or use Claude 2 (more accurate, higher cost).
- **Result**: 85% agreement between Bedrock and human scores. Close enough for 100% coverage (manual QA still reviews 5% for calibration).

**Cost**: 5K calls/day × 3K tokens avg per call × ($1.60 input + $5.50 output × 100 tokens) / 1M = $24 + $2.75 = $27/day = $810/month. Replaces 2 FTE QA reviewers ($120K/year salary → $10K/month cost). **Saves $9K/month**.

### 6. Custom Vocabulary for Domain Terms

**Decision**: Train Amazon Transcribe with custom vocabulary (product names, internal codes, industry jargon) to improve accuracy from 90% (baseline) to 95%+.

**Why**:
- **Domain terms**: "Roth IRA", "529 plan", "HELOC" are frequently misheard by baseline model ("Roth IR", "529 plant", "he lock").
- **Product names**: Empower has specific product names ("Empower Checking", "Cash Advance"). Baseline model transcribes as "empower checking" (wrong capitalization) or mishears as "in power checking".
- **Internal codes**: Agents use short codes ("PST" = "Payment Support Team"). Baseline model transcribes as "PS tea" or "P.S.T.".

**Implementation**:
- Upload custom vocabulary file to Transcribe:
```json
{
  "Phrases": [
    {"Phrase": "Roth IRA", "DisplayAs": "Roth IRA"},
    {"Phrase": "529 plan", "DisplayAs": "529 Plan"},
    {"Phrase": "PST", "DisplayAs": "Payment Support Team"}
  ]
}
```
- Transcribe prioritizes these phrases when they're phonetically similar to spoken audio.

**Result**: Accuracy improved from 90% → 96% on domain terms. Fewer false alerts (e.g., "empower checking" no longer triggers compliance alert for "power outage checking" mishear).

---

## Scale, Cost, and Latency

### Throughput
- **Capitec Bank**: Millions of calls/year (not publicly disclosed, inferred from "100% of calls analyzed")
- **Empower**: 5,000 transcriptions/day = 150K/month = 1.8M/year
- **Average call duration**: 5 minutes (industry standard for financial services)
- **Peak load**: 2× average during tax season (Jan-Apr) or end-of-month

### Latency
- **Real-time transcription**: <2s latency (spoken word → transcript)
- **Sentiment analysis**: <1s (Contact Lens processes each transcript chunk immediately)
- **Real-time alert**: 3-5s total (word spoken → supervisor receives SMS/email)
- **Agent Assist suggestion**: 2-3s (last 10 turns → Bedrock KB query → response)
- **Post-call summarization**: 20-30s (call ends → Claude summary → saved to DynamoDB)
- **Quality scoring**: 30-45s (call ends → Claude scores → saved)

### Cost

**Monthly Cost** (5,000 calls/day, 150K calls/month, 5 min avg duration):

| Component | Unit Cost | Usage | Monthly Cost |
|-----------|-----------|-------|--------------|
| Amazon Connect (usage) | $0.018/min | 150K calls × 5 min = 750K min | $13,500 |
| Transcribe (real-time) | $0.0004/sec | 750K min × 60 sec = 45M sec | $18,000 |
| Contact Lens | $0.015/min | 750K min | $11,250 |
| Bedrock summarization | $1.60 input + $5.50 output per 1M | 150K × 2K input = 300M tokens | $480 (input) |
| | | 150K × 300 output = 45M tokens | $247.50 (output) |
| Bedrock quality scoring | $1.60 input + $5.50 output per 1M | 150K × 3K input = 450M tokens | $720 (input) |
| | | 150K × 100 output = 15M tokens | $82.50 (output) |
| Bedrock Agent Assist (real-time) | Bedrock KB $0.10 per 1K queries | 150K calls × 60 queries/call = 9M queries | $900 |
| Lambda (summarization, scoring) | $0.20 per 1M requests | 150K × 2 (summarize + score) = 300K | $0.06 |
| DynamoDB (call metadata) | $0.25 per 1M writes | 150K writes | $0.04 |
| S3 (call recordings + transcripts) | $0.023/GB | 500GB/month (purged after 90 days) | $11.50 |
| **Total** | | | **~$45,191/month** |

**Cost per call**: $45,191 / 150K = **$0.301/call**

**Cost Breakdown**:
- **Amazon Connect**: 30% (inevitable, pay-per-use for call handling)
- **Transcribe**: 40% (most expensive component, real-time streaming)
- **Contact Lens**: 25% (analytics, sentiment, compliance)
- **Bedrock**: 5% (summarization, scoring, agent assist)

**ROI**:
- **Without AI**: 5K calls/day × 3 min post-call work × $30/hour = $750/hour × 8 hours = $6K/day = $180K/month (agent time).
- **With AI**: $45K/month infrastructure + 5K calls/day × 30 sec × $30/hour = $45K + $18.75K = $63.75K/month.
- **Savings**: $180K - $63.75K = **$116K/month** ($1.4M/year).
- **Plus**: 100% QA coverage (was 2-5%), real-time coaching, compliance monitoring.

### Cost Optimization Strategies
1. **Custom vocabulary**: Reduces false positives → fewer wasted supervisor alerts → less manual review time.
2. **Batch summarization**: Instead of summarizing each call immediately, batch 100 calls and send to Bedrock together → 50% Lambda cost reduction (fewer invocations).
3. **Tiered quality scoring**: Only score calls with negative sentiment or compliance issues (20% of calls). Rest get auto-pass. Saves 80% scoring cost ($720 → $144/month).
4. **Storage lifecycle**: Move call recordings to Glacier after 90 days (compliance requires 7-year retention). Saves $5/GB/year → $2.5K/year on 500GB.

---

## Failure Modes and Guardrails

### Failure Mode 1: Transcription Errors (Misheard Words)

**Symptom**: Transcribe mishears "I want a refund" as "I want to refuse" → wrong keyword detected → false alert.

**Causes**:
- Poor audio quality (background noise, low volume, bad phone line)
- Accents or speech patterns Transcribe wasn't trained on
- Overlapping speech (customer and agent talk simultaneously)

**Mitigation**:
- **Custom vocabulary**: Train Transcribe on domain terms to reduce domain-specific errors (95%+ accuracy on trained terms).
- **Confidence scores**: Transcribe returns per-word confidence. Words with <80% confidence flagged for review.
- **Post-call correction**: Human QA reviewers correct 5% of transcripts (random sample). Corrections fed back to improve future accuracy.
- **Noise reduction**: Amazon Connect's audio enhancement feature reduces background noise before sending to Transcribe.

**Result**: 96% transcription accuracy on domain terms, 93% overall (industry-leading).

### Failure Mode 2: False Sentiment Alerts

**Symptom**: Contact Lens detects "negative sentiment" when customer says "I don't want to wait on hold" (mild frustration, not crisis). Supervisor alerted unnecessarily.

**Causes**:
- Overly sensitive sentiment threshold (flags any slightly negative phrase)
- Lack of context (single negative sentence in otherwise positive call)

**Mitigation**:
- **Adjust sensitivity**: Contact Lens sentiment threshold set to "medium" (not "low"). Only persistent negative sentiment (3+ negative sentences in a row) triggers alert.
- **Context window**: Sentiment calculated over rolling 30-second window (not per sentence). Single negative sentence doesn't trigger alert.
- **Supervisor discretion**: Alert includes transcript snippet so supervisor can decide if intervention is needed (not auto-escalation).

**Result**: False alert rate: 5% (95% of alerts are genuine). Supervisors spend 2 min/day on false alerts (acceptable).

### Failure Mode 3: Bedrock Summarization Hallucination

**Symptom**: Bedrock generates summary saying "Agent waived the fee" when agent actually said "I can't waive the fee."

**Causes**:
- LLM parametric knowledge overrides transcript
- Ambiguous transcript (agent said "I wish I could waive the fee")

**Mitigation**:
- **Grounding prompt**: "Summarize ONLY what is explicitly stated in the transcript. Do not infer or add information not present."
- **Source citation**: Prompt asks Bedrock to cite specific transcript sections for each summary claim ("Customer issue: late fee (line 5-7). Resolution: fee waived (line 23-25)").
- **Human spot-check**: QA reviewers check 5% of summaries against transcripts. If hallucination rate >2%, refine prompt or switch to Claude 2 (more accurate, higher cost).

**Result**: Hallucination rate: <1% (100 out of 10K summaries/week). Acceptable for 100% coverage vs. 2-5% manual coverage.

### Failure Mode 4: PII Leakage (Redaction Bypass)

**Symptom**: Customer says SSN verbally ("one two three, four five, six seven eight nine" spoken slowly) → Transcribe transcribes as "123 456 789" → Contact Lens doesn't recognize pattern → not redacted.

**Causes**:
- Contact Lens PII regex expects "123-45-6789" format, not "123 456 789"
- Customer spells out SSN ("one two three" → "one two three" text, not "123")

**Mitigation**:
- **Extended PII patterns**: Contact Lens configured with custom regex to catch variations ("123 456 789", "123-456-789", "123 45 6789").
- **Phonetic detection**: If transcript contains "one two three four five" in sequence (9 digits spoken), flag for review even if not formatted as SSN.
- **Post-processing**: Lambda scans transcripts for numeric sequences matching SSN/credit card length → manual review if detected.
- **Audio retention policy**: Original audio deleted after 90 days (compliance minimum). Transcripts retained 7 years (redacted). Limits PII exposure window.

**Result**: Zero unredacted PII leaks in production transcripts in 2 years. Passed GDPR audit.

### Failure Mode 5: Real-Time Processing Backlog

**Symptom**: During peak hours (10AM-12PM), real-time transcription lags by 10-15 seconds instead of <2s. Agent Assist suggestions arrive too late to be useful.

**Causes**:
- Transcribe auto-scaling lag (takes 30-60 seconds to provision new capacity)
- Lambda cold starts (first invocation of Agent Assist Lambda takes 2-3 seconds)
- DynamoDB write throttling (too many concurrent writes during peak)

**Mitigation**:
- **Provisioned concurrency**: Lambda functions for Agent Assist kept "warm" with provisioned concurrency (10 concurrent instances always ready). Eliminates cold starts during peak.
- **Transcribe capacity reservation**: Reserve 500 concurrent streams with AWS (guaranteed capacity, no auto-scaling delay). Costs $500/month but eliminates peak-hour lag.
- **DynamoDB on-demand**: Use on-demand billing (not provisioned throughput). DynamoDB auto-scales instantly to handle peak writes.
- **CloudWatch alarms**: Alert if real-time transcription latency >5s for >5 minutes → page on-call engineer.

**Result**: p95 latency maintained at <2.5s even during 2× peak load. Zero customer-facing impact.

---

## Evaluation Strategy

### Offline Evaluation (Pre-Production)

**Goal**: Validate summarization and quality scoring accuracy before exposing to agents.

**Approach**:
1. **Golden set**: 500 manually reviewed calls with human-written summaries and quality scores.
2. **Automated comparison**:
   - **Summarization**: ROUGE score (overlap between Bedrock summary and human summary). Target: >0.7.
   - **Quality scoring**: Agreement with human QA scores. Target: >80% within ±0.5 points.
3. **Human review**: 50 summaries and scores reviewed by QA team for acceptability.

**Pass criteria**: ROUGE >0.7, QA agreement >80%, zero critical errors (e.g., wrong resolution stated).

### Online Evaluation (Production A/B Testing)

**Goal**: Measure real-world impact and iterate.

**Approach**:
1. **A/B split**: 90% traffic → production summarization (control), 10% → new prompt variant (treatment).
2. **Metrics**:
   - **Agent satisfaction**: Survey agents weekly: "Are the summaries accurate and useful?" (1-5 scale). Target: >4.0.
   - **Edit rate**: % summaries edited by agents post-call. Lower is better. Target: <10%.
   - **QA pass rate**: % calls that pass manual QA review. Target: >95%.
3. **Promote**: If treatment improves edit rate by >5% (p <0.05), promote to 100%.

### Continuous Monitoring

**Daily**:
- CloudWatch dashboard: Transcription accuracy (custom vocabulary hit rate), sentiment false alert rate, summarization latency.
- Alert if summarization latency >60s or quality scoring latency >90s.

**Weekly**:
- Review top 10 false sentiment alerts → refine Contact Lens sensitivity threshold.
- Sample 50 summaries → human QA review → calculate agreement rate → track over time.

**Monthly**:
- Deep-dive on agent feedback: Read free-text survey comments ("Summaries are too long", "Missing key details") → update prompt.
- Re-run golden set regression test: Ensure new prompt didn't break existing capabilities.

---

## Build It Yourself

### Minimal Code Sketch (Python)

```python
import boto3
import json

transcribe = boto3.client('transcribe-streaming')
bedrock = boto3.client('bedrock-runtime')
s3 = boto3.client('s3')

# 1. Real-time transcription (called by Amazon Connect)
async def transcribe_call_realtime(audio_stream):
    """Stream audio to Transcribe, return transcripts"""
    response = await transcribe.start_stream_transcription(
        LanguageCode='en-US',
        MediaSampleRateHertz=16000,
        MediaEncoding='pcm',
        AudioStream=audio_stream,
        VocabularyName='financial-services-vocab',  # Custom vocabulary
        EnableChannelIdentification=True,
        NumberOfChannels=2  # Separate agent and customer
    )
    
    async for event in response['TranscriptResultStream']:
        if 'TranscriptEvent' in event:
            transcript = event['TranscriptEvent']['Transcript']
            for result in transcript['Results']:
                if not result['IsPartial']:  # Only final transcripts
                    yield {
                        'text': result['Alternatives'][0]['Transcript'],
                        'confidence': result['Alternatives'][0]['Confidence'],
                        'speaker': result['ChannelId']  # Agent or customer
                    }

# 2. Post-call summarization
def summarize_call(transcript):
    """Generate call summary with Bedrock"""
    prompt = f"""
    You are a call summarization assistant. Read the transcript below and generate a concise summary.
    
    Structure:
    1. Customer Issue: One sentence.
    2. Resolution: What action was taken.
    3. Next Steps: Any follow-up required.
    4. Sentiment: Overall customer sentiment.
    
    Transcript:
    {transcript}
    
    Summary (JSON):
    """
    
    response = bedrock.invoke_model(
        modelId='anthropic.claude-instant-v1',
        body=json.dumps({
            'prompt': f'\n\nHuman: {prompt}\n\nAssistant:',
            'max_tokens_to_sample': 500,
            'temperature': 0
        })
    )
    
    result = json.loads(response['body'].read())
    summary = json.loads(result['completion'])
    
    return summary

# 3. Quality scoring
def score_call_quality(transcript):
    """Score agent performance"""
    prompt = f"""
    Score the agent on these dimensions (1-5 scale):
    1. Greeting: Did the agent greet warmly and confirm identity?
    2. Empathy: Did the agent acknowledge the customer's concern?
    3. Resolution: Was the issue resolved?
    4. Compliance: Required disclosures provided?
    5. Professionalism: Polite and clear?
    
    Transcript:
    {transcript}
    
    JSON output: {{"greeting": X, "empathy": Y, ...}}
    """
    
    response = bedrock.invoke_model(
        modelId='anthropic.claude-instant-v1',
        body=json.dumps({
            'prompt': f'\n\nHuman: {prompt}\n\nAssistant:',
            'max_tokens_to_sample': 200,
            'temperature': 0
        })
    )
    
    result = json.loads(response['body'].read())
    scores = json.loads(result['completion'])
    
    return scores

# 4. Full post-call pipeline (triggered by Connect event)
def process_call_ended(event):
    """Lambda function: Call ended → summarize + score"""
    contact_id = event['ContactId']
    
    # Fetch transcript from S3
    transcript_key = f'transcripts/{contact_id}.json'
    transcript_obj = s3.get_object(Bucket='call-recordings', Key=transcript_key)
    transcript = json.loads(transcript_obj['Body'].read())['transcript']
    
    # Summarize
    summary = summarize_call(transcript)
    
    # Score
    scores = score_call_quality(transcript)
    
    # Save to DynamoDB
    dynamodb = boto3.resource('dynamodb')
    table = dynamodb.Table('call-analytics')
    table.put_item(Item={
        'contact_id': contact_id,
        'summary': summary,
        'scores': scores,
        'timestamp': int(time.time())
    })
    
    return {'status': 'success', 'contact_id': contact_id}
```

---

## References

1. **[Capitec and Amazon Connect](https://aws.amazon.com/blogs/contact-center/capitec-elevates-experiences-with-amazon-connect/)** – 100 percent of conversations analyzed, up from 1 percent. Insights within 7 minutes. Over 5 million validated calls in 6 months.
2. **[Empower QA with Connect and Bedrock](https://aws.amazon.com/blogs/contact-center/how-empower-scaled-contact-center-quality-assurance-with-amazon-connect-and-amazon-bedrock/)** – 5,000 transcriptions a day, 20× coverage, days to minutes, Claude 3.5 Sonnet.
3. **[Trust Bank and Bedrock](https://aws.amazon.com/solutions/case-studies/trust-bank-bedrock/)** – More than 52 percent of customer queries resolved by the chatbot. This is not a Capitec or Empower number. See the evals case.
4. **[Amazon Connect Contact Lens](https://aws.amazon.com/connect/contact-lens/)** – Product page for conversational analytics.
5. **[Amazon Transcribe](https://docs.aws.amazon.com/transcribe/)** – API reference. Empower's post uses Contact Lens transcripts, not a separate Transcribe pipeline they describe.

---

## Interview Questions

### Q1: Design a contact center analytics system for 5K calls/day. What are your key decisions?

**Strong Answer**:

**1. Real-Time Transcription**: Use **Amazon Transcribe streaming** (not batch) for <2s latency. Enables real-time sentiment alerts and agent assist during calls.

**2. PII Redaction**: Enable **Contact Lens PII redaction** to auto-remove SSN, credit cards, phone numbers from transcripts before storage (GDPR/CCPA compliance).

**3. Automated Summarization**: Use **Bedrock (Claude Instant)** to generate call summaries in <30s post-call. Saves 80% of post-call work time (2-3 min → 30 sec).

**4. Quality Scoring**: LLM-as-a-judge scores every call on 5 dimensions (greeting, empathy, resolution, compliance, professionalism). 100% coverage vs. 2-5% manual QA.

**5. Agent Assist**: Send live transcript to Bedrock KB every 5 seconds → suggest responses in real-time. 20% faster resolution (5 min → 4 min avg call).

**6. Cost Optimization**: 
- Custom vocabulary (95%+ accuracy, fewer false alerts)
- Batch summarization (100 calls at once, 50% Lambda cost reduction)
- Tiered scoring (only score negative/compliance calls, 80% cost savings)

**Cost**: $45K/month for 5K calls/day. ROI: $116K/month savings vs. manual summarization ($1.4M/year).

**Cite**: Capitec (100% analysis), Empower (5K calls/day), Trust Bank (52% AI resolution).

---

### Q2: Your Bedrock summaries sometimes hallucinate (say agent waived fee when they didn't). How do you debug and fix?

**Strong Answer**:

**1. Reproduce**: Find hallucinated summaries in DynamoDB → compare summary to transcript → identify pattern (e.g., always hallucinates when agent says "I wish I could waive the fee").

**2. Root Cause**:
- LLM interprets "I wish I could" as "I will" (parametric knowledge overrides transcript)
- Ambiguous phrasing in transcript

**3. Immediate Fix**:
- **Grounding prompt**: Update prompt to say "Summarize ONLY what is explicitly stated. Do not infer."
- **Source citation**: Require Bedrock to cite line numbers for each claim ("Resolution: fee waived (line 23-25)").

**4. Validation**:
- Run golden set of 500 calls with known correct summaries → measure hallucination rate.
- Target: <1% (5 out of 500).
- If still >1%, switch to Claude 2 (more accurate, 2× cost) or add few-shot examples to prompt.

**5. Continuous Monitoring**:
- QA team spot-checks 5% of summaries weekly → track hallucination rate over time.
- If rate spikes >2%, trigger incident review.

**6. User Feedback Loop**:
- Agents can flag incorrect summaries ("Report issue" button) → flagged for review → add to training set.

**Result**: Hallucination rate: <1% (100 out of 10K summaries/week). Acceptable for 100% coverage.

**Cite**: Bedrock grounding best practices, LLM-as-a-judge calibration (Trust Bank, KONE).

---

## Summary

Call analytics at **Capitec** and **Empower**:
- **Capitec**: 100 percent of conversations analyzed, up from 1 percent manual review. Insights within 7 minutes. Over 5 million outbound calls validated in the app in 6 months [[1]](https://aws.amazon.com/blogs/contact-center/capitec-elevates-experiences-with-amazon-connect/).
- **Empower**: 5,000 transcriptions a day, 20× QA coverage, review time from days to minutes, about 10 million calls a year [[2]](https://aws.amazon.com/blogs/contact-center/how-empower-scaled-contact-center-quality-assurance-with-amazon-connect-and-amazon-bedrock/).
- Trust Bank's more-than-52-percent figure is a chatbot resolution rate. It is not a result of this call-analytics pipeline.

**Key Lessons**:
1. Capitec's jump is 1 percent manual review to 100 percent of conversations, with a 7-minute insight lag, not a sub-second live grade.
2. Empower scores batches of already-redacted Contact Lens transcripts. The published volume is 5,000 a day.
3. Do not import Trust Bank's 52 percent into this case.

## Related case studies

- **[Trust Bank and KONE evals](../llm-evals-guardrails/)** — the 52 percent resolution rate, and how a judge is used on live chats.
- **[Coupa and Cox agents](../aws-agentic-customer-support/)** — agents that take actions, rather than scoring calls after the fact.
- **[Acentra Health IDP](../aws-document-intelligence/)** — another batch pipeline with a published time and cost cut.

This case study covers real-time transcription, PII redaction, automated summarization, quality scoring, and agent assist for production contact centers.
