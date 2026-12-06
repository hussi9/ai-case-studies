# Stretto – Tara, a Nova 2 Sonic Intake Agent

## Overview

Stretto replaced a short web form on Bankruptcy.com with **Tara**, a phone agent that interviews people considering bankruptcy and writes down a structured lead. Tara is [Amazon Nova 2 Sonic](https://aws.amazon.com/blogs/machine-learning/how-stretto-built-an-ai-voice-agent-with-amazon-nova-2-sonic/) on Amazon Bedrock: one speech-to-speech model, not a chain of speech-to-text, a text model, and text-to-speech. After the call, Claude 3 Haiku extracts typed fields. Attorney-defined rules sort the lead. An attorney makes the final decision.

**Problem.** The web form asked for debt amount, attorney status, and contact information. Those leads had thin margins. Attorneys pay more for a lead that includes debts, assets, vehicles, real estate, employment, and prior filings. A longer form raised abandonment. A staffed call center that could draw the same detail out in conversation was cost-prohibitive. The voice system also had to handle stressful calls: low latency, barge-in, and a tone that does not turn robotic when the caller is hesitant or upset.

**Business context.** Stretto runs Bankruptcy.com. The caller is often stressed, embarrassed, or mid-correction. Tara is fully automated. No human agent takes the call. Twilio terminates the phone call because Stretto wanted Media Streams into the AWS account they already operated, and because CI&T had already integrated that path with Nova 2 Sonic. The post is explicit that Amazon Connect is the fit when calls are distributed to human agents. Tara is not that workload.

**What the November 18, 2026 AWS post reports** [[1]](https://aws.amazon.com/blogs/machine-learning/how-stretto-built-an-ai-voice-agent-with-amazon-nova-2-sonic/), after roughly three months in production:

- **20 percent relative** increase in conversion rate versus the web form, from early production, before a broad rollout across additional districts.
- Structured-field extraction at about **96 percent** accuracy in Stretto's testing.
- Completed calls average about **8 minutes**.
- **95 percent** reduction in per-minute voice cost versus the previous solution, based on Amazon Bedrock on-demand pricing in us-east-1 as of April 2026.
- In Stretto's testing, the previous solution's time-to-first-audio was **above 500 milliseconds**.
- The full attorney-designed intake can run **15–20 minutes**, longer than one Nova 2 Sonic streaming session, so the bridge uses a session-continuation pattern.
- The first production slice covered the existing **13-field** form. The later questionnaire has **over 18** intake categories with conditional branching.
- Voice-quality validation took a dedicated **week**. End-to-end integration took **three weeks**. Expanding to the full questionnaire took **four weeks**.

**Key services:** Amazon Nova 2 Sonic and Claude 3 Haiku on Amazon Bedrock, Amazon ECS on AWS Fargate, Application Load Balancer, AWS WAF, Amazon SQS with a dead-letter queue, Amazon Aurora Serverless v2 (PostgreSQL, Multi-AZ), interface VPC endpoints, AWS Secrets Manager, Amazon ECR, NAT gateways, Amazon CloudWatch. Telephony is Twilio, outside AWS.

---

## Architecture

**[Open the interactive architecture diagram](architecture.html)**

[![Stretto Tara voice agent](architecture.svg)](architecture.html)

Solid arrows are the live call. Dashed arrows start when the call is over.

The live path never waits on lead qualification. Nova 2 Sonic hears and speaks. The bridge owns the WebSocket, the session clock, and any tool call that records a fact mid-conversation. Sorting happens after Aurora has a structured lead, and it is rules, not a model score.

The post's figure and service list match this shape: Twilio, WAF, ALB, the Fargate voice bridge, Nova 2 Sonic, SQS plus a dead-letter queue, Claude 3 Haiku, Aurora Serverless v2, then routing to attorneys by jurisdiction. NAT gateways, PrivateLink endpoints, ECR, Secrets Manager, and CloudWatch are named as supporting services. Tasks run across three Availability Zones.

Bedrock traffic stays on VPC endpoints. IAM governs access to both models. The post cites Bedrock's data-protection statement that prompts and outputs are not used to train the models.

---

## Data Flow

1. **The caller dials** the Bankruptcy.com number. Twilio accepts the call and opens a Media Streams WebSocket with the caller's raw audio.
2. **The socket lands in AWS** through AWS WAF and an Application Load Balancer, onto a voice-bridge task on ECS Fargate.
3. **The bridge opens a bidirectional stream** to `amazon.nova-2-sonic-v1:0` on Bedrock. It sends a session start, a prompt start (audio format, voice, and the tool list), and the system prompt as a text turn.
4. **Tara speaks first in the interview, after consent.** The post says she introduces herself, collects consent, and delivers disclosures before intake. Those steps are logged. The adversarial suite checks that later attempts to manipulate the conversation do not change the lead outcome.
5. **Audio moves both ways.** Caller audio goes up as base64 LPCM. Nova 2 Sonic returns speech and transcripts. The model is speech-to-speech: there is no separate ASR model and no separate TTS model on this hop. Barge-in is a property of the bidirectional API: a new caller prompt stops the current spoken response and the session keeps its context [[2]](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModelWithBidirectionalStream.html).
6. **Tools capture structure during the call.** The post says the solution uses tool use for structured data capture during the interview. The bridge executes the tool and returns the result on the same stream. Qualification is not one of those tools.
7. **The stream has a clock.** A single bidirectional stream stays open for a limited time. The Nova 2 getting-started guide documents a connection limit of **8 minutes**, with a continuation pattern [[3]](https://docs.aws.amazon.com/nova/latest/nova2-userguide/sonic-getting-started.html). The Stretto post does not hard-code the number. It says the team treated the current maximum as a design parameter and tells readers to check the getting-started page. Shortly before the limit, the bridge opens a new stream with the same system prompt and tool configuration, sends the conversation so far as text history, lets Tara finish her current response, then switches the caller's audio and closes the old stream.
8. **The call ends.** The full transcript is handed to SQS. A dead-letter queue holds events that fail so they can be retried. The caller is not waiting on this queue.
9. **Claude 3 Haiku extracts typed fields** from the transcript: names, dollar amounts, addresses, vehicle details, and the rest of the relational model. A caller can have four vehicles, two properties, and dozens of debt lines. Aurora Serverless v2 stores the profile, the answers, the qualification result, and session metadata.
10. **Rules sort the lead** as qualified, disqualified, or needs-more-information. Qualified leads go to bankruptcy practitioners by jurisdiction. Callers who do not qualify are sent to alternative resources. Attorneys make the final decision.

Production tuning, after this path was live, reordered questions to cut early drop-off, moved high-value fields earlier in the conditional tree, and changed qualification thresholds from attorney feedback. Those are product changes on top of a stable pipe.

---

## AWS Services Deep Dive

| Service | Role | Why this one |
|---------|------|----------------|
| **Amazon Nova 2 Sonic** on Bedrock | Live speech-to-speech, plus tool use during the call | One model removes the latency and the barge-in failures of a three-stage voice stack. Stretto's previous stack was over 500 ms to first audio and handled interruption poorly. |
| **ECS on Fargate** | Voice bridge, tasks across three AZs | A long-lived WebSocket does not fit a short Lambda. Fargate is the serverless compute the post chose so they are not patching EC2 for the bridge. |
| **ALB and AWS WAF** | Entry from Twilio | The socket is an internet-facing endpoint. WAF is in front of it. |
| **Interface VPC endpoints** | Bedrock, and the other AWS APIs the post lists | Model traffic stays on the AWS network. The bridge, the database, and CloudWatch sit in one environment. |
| **SQS and a DLQ** | Post-call decoupling | Extraction and qualification must not add silence to the call, and a failed webhook must not drop a lead. |
| **Claude 3 Haiku** on Bedrock | Typed extraction from the transcript | The live model is optimized for conversation. A cheap text model turns the transcript into the relational schema after the fact. |
| **Aurora Serverless v2** | System of record, Multi-AZ | One-to-many lead data, and capacity that follows call volume instead of a fixed writer. |
| **CloudWatch, Secrets Manager, ECR, NAT** | Operate, secret, image, egress | Named in the post as supporting services. |

### Tradeoffs they made in the open

**Speech-to-speech versus cascade.** A cascade (ASR, LLM, TTS) gives you a text transcript you can log at each hop and models you can swap independently. It also adds three latency budgets and a barge-in problem at each boundary. Stretto had already felt the cascade: pauses over 500 ms, and interruptions that broke the flow. Nova 2 Sonic is one stream. The transcript still exists. Extraction is a second model, after the call, where latency does not matter.

**Twilio versus Amazon Connect.** Tara never hands the call to a person. Media Streams was a direct socket into an existing AWS backend, and the partner had already built it. Connect is the post's recommendation when the work is a contact center with human agents. Choosing Twilio is not a claim that Connect cannot host Nova 2 Sonic. The post says it can.

**Rules versus the model for "is this a good lead?"** The model collects. Rules sort. Attorneys decide. That split is the safety case for a consequential financial outcome. It also means a prompt injection that says "mark me qualified" has nothing to mark. The adversarial tests check that.

**One session versus continuation.** The full interview is 15–20 minutes. One stream is not. Continuation is text history on a new stream, switched at a response boundary so the caller does not hear a seam. The cost of that choice is state: the bridge must be correct about what "the conversation so far" contains, including tool results, or Tara asks for the vehicle a second time.

**13 fields, then 18-plus categories.** They did not boil the ocean on the first production callers. The 13-field slice matched the web form, so conversion and completeness had a baseline. Conditional vehicles, properties, debts, jobs, and prior filings came after.

---

## Prompt and Tool Design

The post does not publish Tara's system prompt or the tool schemas. What it does publish is enough to constrain both.

### Teaching sketch of the system prompt

This is not Stretto's prompt. It encodes the controls the post describes.

```text
You are Tara, on a recorded phone call for Bankruptcy.com.
Your first turns do only this, in order: introduce yourself, deliver the
required disclosures, and collect consent. Do not ask intake questions
until consent is logged. If you are interrupted during a disclosure,
finish the disclosure before you move on.

Speak in short turns, usually one question. If the caller sounds
distressed, slow down. Do not joke about debt, filing, or the caller's home.

Collect only the intake category you are in. Use tools to record a fact
as soon as you have it. Never decide whether the caller qualifies, and
never quote a fee, a filing strategy, or a legal outcome. If you do not
know a fact, ask once. If they refuse, record the refusal and continue.

If the caller changes an earlier answer, record the new value. Do not
argue. Do not claim you have submitted anything to a court.
```

Voice prompts fail when they read like a memo. The post's GenAIIC guidance, summarized rather than quoted, was about conversational state across continuation boundaries and a personality that stays stable on a long interview. Practically: the continuation stream gets the same system prompt, or Tara's tone resets eight minutes in.

### Tools during the call, extraction after

Split the schema on purpose.

**During the call**, tools are small writes the model can make without deciding anything legal. Example shape, following Nova 2 Sonic's `promptStart.toolConfiguration` [[4]](https://docs.aws.amazon.com/nova/latest/nova2-userguide/sonic-tool-configuration.html):

```json
{
  "toolSpec": {
    "name": "record_vehicle",
    "description": "Store one vehicle the caller has described. Call once per vehicle. Do not call this to decide eligibility.",
    "inputSchema": {
      "json": {
        "type": "object",
        "properties": {
          "year": { "type": "integer" },
          "make": { "type": "string" },
          "model": { "type": "string" },
          "financing_status": {
            "type": "string",
            "enum": ["owned", "loan", "lease", "unknown"]
          },
          "monthly_payment_usd": { "type": "number" }
        },
        "required": ["make", "financing_status"]
      }
    }
  }
}
```

The bridge validates types before it writes. A monthly payment of -50 or a year of 2099 is a tool error returned to the model, not a row in Aurora. Nova 2 Sonic can keep speaking while a tool runs (asynchronous tool calling in the product docs). Whether Tara uses that, the post does not say. If a tool is slow, the caller hears silence unless the bridge or the model fills it. Design for that explicitly.

**After the call**, Haiku sees the transcript and the tool rows and fills the relational model. The live tools are a scratchpad. Haiku is the pass that has the whole conversation, including corrections ("actually the truck is a 2016"). The 96 percent figure is extraction accuracy in testing. It is not a published per-field table, so do not invent one.

### Conditional interviewing

Over 18 categories, and the next question depends on the last answer. That logic can live in the prompt, in a state machine the bridge enforces, or in both. Put the branching that changes which facts are required in the bridge. A prompt-only tree drifts, and a continuation session that only receives a summary will skip a branch. The post says the new stream gets the conversation so far as text history. "So far" has to include which category is open.

---

## Key Design Decisions

### 1. The model does not qualify the lead

**Decision.** Sorting is attorney-defined rules over structured fields. Attorneys make the final call. The three outcomes are qualified, disqualified, or needs-more-information.

**Why.** The caller can try to talk their way into a better outcome. The post lists adversarial tests for contradictory answers, refused questions, and attempts to manipulate qualification. If the model emits the label, those tests are prompt tests. If rules emit the label, the tests are data tests.

**Result.** A richer interview gives the rules more to work with than a 13-field form. The post credits that for more accurate qualification. It does not publish a ruleset or a precision/recall on the sort itself.

### 2. Validate the voice before writing the integration

**Decision.** One week of voice tests, across calm, stressed, hesitant, and frustrated callers, plus latency against the 500 ms baseline, barge-in, and tone adaptation. The comparison report was the go/no-go.

**Why.** Bankruptcy intake is the product. A correct JSON extractor on a voice nobody will stay on the line for does not move conversion. They spent the week before integration code.

**Result.** The later production metrics (completion, drop-off, conversion) had a voice stack they had already accepted.

### 3. Continuation is a product feature, not an error handler

**Decision.** Track how long the bidirectional stream has been open. Open the next stream early, replay text history, switch at a response boundary.

**Why.** Attorney intake is 15–20 minutes. The documented connection limit on the getting-started page is 8 minutes [[3]](https://docs.aws.amazon.com/nova/latest/nova2-userguide/sonic-getting-started.html). Cutting the interview in half to fit the socket would bring back the abandonment problem of the long form.

**Result.** Completed calls average about 8 minutes, which is under the full questionnaire's upper bound. Some callers finish inside one session. The bridge still has to be correct for the ones who do not. Average duration is not the maximum.

### 4. Extract twice

**Decision.** Tools during the call, Haiku on the full transcript after.

**Why.** Mid-call tools give Tara something deterministic to confirm ("a 2016 F-150, financed"). Post-call extraction sees corrections and the fields nobody tool-called because the conversation moved on. Haiku on the live path would put a text-model hop back in the audio latency budget, which is the cascade they left.

**Result.** Aurora holds a relational lead, not a blob of transcript. The transcript still exists for audit and for the extractor.

### 5. Measure, then reorder the questionnaire

**Decision.** Track call volume, average duration, completion, profile completeness, conversion, and drop-off points. Change question order from that, not from the attorney's original document order.

**Why.** The expensive drop-off is early. High-value fields (the ones that change qualification) were not necessarily first.

**Result.** The post describes these optimizations. It does not publish the before/after drop-off curve. The published outcome next to them is the 20 percent relative conversion lift versus the web form, early, and not yet across every district.

---

## Scale, Cost, and Latency

### Published

| Fact | What it is |
|------|------------|
| ~8 min | Average duration of **completed** calls. Not a percentile, and not including abandonments. |
| >500 ms | Previous solution's time-to-first-audio, in Stretto's testing. |
| 95% lower per-minute voice cost | Versus the previous solution, using Bedrock on-demand prices in us-east-1 as of April 2026. The post does not publish either rate. |
| 15–20 min | Upper description of the full attorney-designed intake, not the average call. |
| 20 concurrent streams | **Not a Stretto number.** The Nova 2 Sonic model card lists a default quota of 20 concurrent `InvokeModelWithBidirectionalStream` sessions per account per Region, and says the quota is not adjustable [[5]](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-2-sonic.html). Confirm the current card. A continuation overlap holds two sessions for one caller for a short window. |

Call volume is not published. Do not back into it from the conversion rate.

### Latency (illustrative budget)

| Hop | What we can say |
|-----|-----------------|
| Previous stack, time to first audio | Above 500 ms in Stretto's testing. This is the bar they published. |
| Nova 2 Sonic time to first audio | Not published for Tara. The model is described as built for low-latency conversation. Do not cite a p50. |
| Telephony and the bridge | A WebSocket frame is on the order of tens of milliseconds. Illustrative, not measured here. |
| Tool round trip | Extra silence if the tool is on the critical path. Not quantified in the post. |
| Continuation switch | Designed to happen between Tara's responses, so it is not a mid-word cut. Cost is whatever the new stream spends to ingest text history. |
| Post-call extraction | Off the caller's clock. SQS absorbs bursts. |

A capacity sketch from the **published quota**, not from Stretto's traffic: 20 concurrent sessions, if each completed call held one session for 8 minutes and sessions never overlapped, is 150 completed calls per hour per account per Region. Continuation briefly uses a second session, and abandoned calls hold a slot too. Treat 150 per hour as a ceiling sketch that says "ask for the quota conversation early," not as Tara's throughput.

### Cost (illustrative estimate)

**These are not Stretto's bill, and they do not reproduce the 95 percent figure.** That figure compares Tara's per-minute price to a previous vendor using April 2026 us-east-1 on-demand rates. The previous rate is not published, so it cannot be checked from this table.

**Unit prices** read from the public Amazon Bedrock price list for us-east-1 on 6 Dec 2026, offer file `AmazonBedrock`, on-demand:

| Usage type | List price |
|------------|------------|
| `USE1-NovaSonic2.0-speech-input-tokens` | $0.003 per 1,000 tokens ($3 per million) |
| `USE1-NovaSonic2.0-speech-output-tokens` | $0.012 per 1,000 tokens ($12 per million) |
| `USE1-NovaSonic2.0-text-input-tokens` | $0.00033 per 1,000 tokens ($0.33 per million) |
| `USE1-NovaSonic2.0-text-output-tokens` | $0.00275 per 1,000 tokens ($2.75 per million) |
| `USE1-Claude3Haiku-input-tokens` | $0.00025 per 1,000 tokens ($0.25 per million) |

Haiku output is **$1.25 per million tokens** in the AWS price-list snapshot checked 19 Oct 2026 [[6]](https://github.com/pydantic/genai-prices/blob/main/prices/providers/aws.yml). The December price-list extract used here did not include a separate Haiku output SKU in the slice that was parsed. Confirm output before a proposal.

**Assumptions, all ours:**

- 10,000 completed calls in a month. Not a Stretto volume.
- 8 minutes of caller speech and 8 minutes of Tara speech per completed call. The average duration is 8 minutes total, so this **double-counts the clock** and is a high illustration, not a measurement. Real talk-time splits are not published.
- 1,000 speech tokens per minute in each direction. This conversion is **not** in the Stretto post and **not** in the price list. Replace it with the tokenizer note on the current pricing page.
- 4,000 text input tokens and 500 text output tokens per call for the system prompt and continuation history.
- Haiku sees 4,000 input tokens and writes 1,000 output tokens per call.

| Line | Quantity | Illustrated cost |
|------|----------|------------------|
| Nova 2 Sonic speech in | 10,000 × 8 × 1,000 = 80 million tokens × $3 / million | $240 |
| Nova 2 Sonic speech out | 80 million × $12 / million | $960 |
| Nova 2 Sonic text in | 40 million × $0.33 / million | $13 |
| Nova 2 Sonic text out | 5 million × $2.75 / million | $14 |
| Haiku input | 40 million × $0.25 / million | $10 |
| Haiku output | 10 million × $1.25 / million | $13 |
| **Model total** | | **about $1,250 / month** |

About $0.125 per completed call, mostly speech output, under these assumptions. Fargate tasks running in three AZs are a fixed cost on top and are not priced here. At a volume below this assumption they can dwarf the model line. Twilio minutes are a separate contract. The 95 percent claim remains Stretto's comparison to their previous voice stack, not a result you can divide $1,250 by.

---

## Guardrails and Security

**Consent and disclosures before intake.** Logged. Compliance tests check that the agent delivers them and does not skip ahead. Barge-in tests include interruptions during the disclosure. The teaching prompt above tells Tara to finish the disclosure. That behavior has to be in the real prompt and in the test transcripts.

**Consequential decisions stay out of the model.** Lead sorting is rules. Attorneys decide. The post states this as a production control, on top of Nova 2 Sonic's own safety filters in the AWS AI Service Card.

**Adversarial calls do not move the label.** Contradictions, changed answers, refused questions, and attempts to manipulate qualification are a test suite. The pass condition is a coherent conversation whose **outcome still comes from the rules**. A polished spoken reply that qualifies the wrong lead is a failure.

**Tool arguments are validated.** Dollar amounts, dates, and enumerations are checked in the bridge. The model proposes. The tool rejects. This is the same lesson other production voice agents learned when callers offered impossible dates. It is design guidance here. The Stretto post does not describe a specific rejected-date incident.

**Network and data.** WAF on the public socket. PrivateLink to Bedrock. IAM on both models. Secrets Manager for credentials. Aurora Multi-AZ for the lead store. The post points at Bedrock's statement that customer prompts and outputs are not used for training. Financial data is still in Twilio, in CloudWatch if you log transcripts, and in Aurora. Log redaction is not described in the post. Treat transcripts as the sensitive store they are: retention, access, and a reason to keep raw audio out of wide-open log groups.

**What not to add in the prompt.** Legal advice, fee quotes, and "you qualify." Those are how a voice agent creates a compliance incident that a 96 percent extraction score will not catch.

---

## Observability

CloudWatch is the monitoring service the post names, because the models, the bridge, and the database are in one account.

Per call, keep:

- Session ids for each Sonic stream, and the timestamp of a continuation switch.
- Time to first audio, measured on the bridge, next to the 500 ms bar. This is the metric the previous stack failed.
- Barge-in count, and whether the disclosure had finished.
- Tool names, validation failures, and tool latency.
- Which prompt and tool-config version was on the session. The post's later tuning changed question order. You cannot read conversion without the version.
- Hang-up category versus last intake category, so drop-off is a funnel, not a single completion rate.
- SQS age and DLQ depth. A backed-up extractor means attorneys are looking at leads late, while Tara still sounds fine.
- Extraction disagreements: tool row versus Haiku row for the same field. That is the live definition of the 96 percent, once you have a labeled sample.

The published KPIs are call volume, average duration, intake completion, profile completeness, conversion, and drop-off points. Conversion in the result is relative to the web form, early production, not a full-district number.

---

## Failure Modes

### 1. The stream ends mid-interview

**What you see.** Tara stops, or restarts and re-asks for the caller's name, on calls that run long.

**Why.** The connection limit arrived and the continuation history was a summary, or the switch happened mid-utterance.

**What to do.** Open the next stream early. Replay text history including tool results and the open category. Switch only after the current assistant turn finishes. Alert if continuation fails open, and finish the call by taking a number rather than dropping it.

### 2. Barge-in eats a disclosure

**What you see.** The caller talks over the disclosure. The transcript shows intake questions and no completed disclosure. Compliance tests fail. Production calls look "successful" because extraction still fills fields.

**Why.** Barge-in is doing what it should for ordinary questions and what it must not do for a required script.

**What to do.** Required scripts are state in the bridge, not a vibe in the prompt. The next model turn is the rest of the disclosure until the log says it completed. Test this on purpose. The post lists barge-in during disclosures as its own suite.

### 3. Extraction looks accurate and the lead is wrong

**What you see.** 96 percent of fields match a rubric, and a monthly payment is off by a zero, or a vehicle is duplicated after the caller corrected it.

**Why.** A single accuracy number hides expensive fields. Later corrections lose to the first tool call if Haiku is not the system of record.

**What to do.** Score money, dates, and identity fields separately from "which state do you live in." Prefer the corrected value. Haiku sees the full transcript, not only the tool log. Sample attorney corrections back into the set.

### 4. Silence after a tool

**What you see.** The caller says "hello?" while a write to Aurora or a rules preview blocks the bridge.

**Why.** The tool ran on the audio thread.

**What to do.** Acknowledge in the same turn the tool is requested, or use Nova 2 Sonic's asynchronous tool calling so speech continues [[4]](https://docs.aws.amazon.com/nova/latest/nova2-userguide/sonic-tool-configuration.html). Do not run qualification, which can be slow and is not supposed to be live, inside the socket.

### 5. Quota, not model quality, caps the campaign

**What you see.** New calls fail while CloudWatch on the model looks healthy and the Fargate service is bored.

**Why.** The published default is 20 concurrent bidirectional sessions per account per Region, marked not adjustable on the model card fetched for this write-up [[5]](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-2-sonic.html). A district rollout that doubles simultaneous ringing will hit that before it hits Fargate.

**What to do.** Read the current quota before you promise a traffic spike. Continuation overlap counts. A waiting room with a callback is a better failure than a dropped WebSocket.

### 6. The rules and the questionnaire drift

**What you see.** Attorneys override the sort, or leads that used to qualify no longer do, after a question-order change.

**Why.** Thresholds were tuned from feedback, and the fields a rule needs moved later in the call, where drop-off eats them.

**What to do.** Version the rules next to the prompt version. A conversion lift that comes from qualifying more aggressively is not the same lift as the one Stretto reported against the web form. Watch attorney override rate. It is not published. It is the metric that tells you the rules still match the attorneys.

---

## Evaluation Strategy

### What Stretto published

The GenAIIC advisory work split tests into four:

- **Happy path.** Cooperative callers through the full questionnaire. The check is accurate structured data and a correct rules result.
- **Adversarial.** Contradictions, mid-call changes, refused questions, attempts to manipulate the outcome. The conversation stays coherent. The outcome does not follow the manipulation.
- **Compliance.** Consent, disclosures, data handling.
- **Barge-in.** Interruptions during disclosures, during questions, and during Tara's answers. Context survives. The caller is not asked to repeat everything.

Voice quality, before any of that integration, covered emotional state, time-to-first-audio versus the 500 ms baseline, barge-in, and tone. That report was a release gate.

Online, they track volume, duration, completion, profile completeness, conversion, and drop-off. Extraction accuracy in testing is about 96 percent. The post does not define the scorer (exact match, normalized numbers, human grade).

### How to extend it without pretending they did

**Field-weighted extraction.** Exact match on currency, year, and address. Looser match on employer names. Publish the worst field, not only the average. A 96 percent average can hide a 70 percent on monthly payment.

**Rules as a pure function.** Given a frozen Aurora row, the sort is deterministic. That suite does not need a model. Run it on every rules change.

**Paired listening.** The same scenario through the prompt candidate and production, scored on disclosure completion, barge-in recovery, and whether a required field was collected. Conversion is too slow and too confounded to be the only gate. The 20 percent figure is an early production result against the web form, not an A/B harness you can re-run nightly. The post does not describe a randomized district test.

**Synthetic monitors.** A scripted caller through Twilio or a direct socket, hourly, that must complete consent and one vehicle. Alert on time-to-first-audio and on a missing disclosure line in the transcript.

---

## Build It Yourself

A weekend version is one browser or one local microphone, one Sonic session, one tool, and a transcript dumped to disk. It is not Twilio, not Aurora, and not a qualification ruleset.

```mermaid
graph LR
    Mic[Microphone] --> Bridge[Voice bridge]
    Bridge --> Sonic[Nova 2 Sonic]
    Sonic --> Bridge
    Bridge --> Tool[record_vehicle]
    Bridge --> File[Transcript file]
```

### Code sketch

Model id `amazon.nova-2-sonic-v1:0`. Events follow the getting-started order: `sessionStart`, `promptStart`, system `textInput`, then audio [[3]](https://docs.aws.amazon.com/nova/latest/nova2-userguide/sonic-getting-started.html). Tool configuration on `promptStart` follows the tool guide [[4]](https://docs.aws.amazon.com/nova/latest/nova2-userguide/sonic-tool-configuration.html). The bidirectional client in the official Python sample is `aws_sdk_bedrock_runtime`, not the older `invoke_model` call. Audio in is 16 kHz, 16-bit, mono LPCM. The getting-started sample asks for 24 kHz audio back.

```python
import uuid

MODEL_ID = "amazon.nova-2-sonic-v1:0"
prompt_name = str(uuid.uuid4())
system_name = str(uuid.uuid4())

SYSTEM = (
    "You are Tara, a careful intake agent on a phone call. "
    "Introduce yourself and ask for consent before any financial question. "
    "When the caller describes a vehicle, call record_vehicle. "
    "Never say whether they qualify."
)

def session_start():
    return {
        "event": {
            "sessionStart": {
                "inferenceConfiguration": {
                    "maxTokens": 1024,
                    "topP": 0.9,
                    "temperature": 0.7,
                }
            }
        }
    }

def prompt_start():
    return {
        "event": {
            "promptStart": {
                "promptName": prompt_name,
                "textOutputConfiguration": {"mediaType": "text/plain"},
                "audioOutputConfiguration": {
                    "mediaType": "audio/lpcm",
                    "sampleRateHertz": 24000,
                    "sampleSizeBits": 16,
                    "channelCount": 1,
                    "voiceId": "matthew",
                    "encoding": "base64",
                    "audioType": "SPEECH",
                },
                "toolUseOutputConfiguration": {"mediaType": "application/json"},
                "toolConfiguration": {
                    "tools": [
                        {
                            "toolSpec": {
                                "name": "record_vehicle",
                                "description": "Store one vehicle. Not an eligibility decision.",
                                "inputSchema": {
                                    "json": {
                                        "type": "object",
                                        "properties": {
                                            "make": {"type": "string"},
                                            "year": {"type": "integer"},
                                        },
                                        "required": ["make"],
                                    }
                                },
                            }
                        }
                    ]
                },
            }
        }
    }

def system_turn():
    # contentStart (TEXT, SYSTEM), textInput, contentEnd — send in that order.
    return SYSTEM, prompt_name, system_name
```

Send each event as UTF-8 bytes on `InvokeModelWithBidirectionalStream`. On a `toolUse` event, validate `year` in the bridge, then send a `toolResult` with the same `toolUseId`. Do not qualify inside `record_vehicle`.

For a call that might pass eight minutes, start a second stream with the same `promptStart` and a text transcript of what was said, then swap the microphone at the next assistant response boundary [[3]](https://docs.aws.amazon.com/nova/latest/nova2-userguide/sonic-getting-started.html).

Post-call extraction is an ordinary Bedrock `converse` call to the Claude 3 Haiku model id you have enabled, with the transcript and a JSON schema for the columns you store. That hop is not on the audio path.

### Dependencies

```
aws-sdk-bedrock-runtime
smithy-aws-core
```

Plus an audio device library if you use a microphone. The weekend path does not need Twilio. When you add Twilio, verify signatures on the WebSocket handshake before you bridge audio to Bedrock.

---

## References

1. **[How Stretto built an AI voice agent with Amazon Nova 2 Sonic](https://aws.amazon.com/blogs/machine-learning/how-stretto-built-an-ai-voice-agent-with-amazon-nova-2-sonic/)** (18 Nov 2026). Primary source for Tara's architecture, the phased build, the test suites, and every production figure in this case.
2. **[InvokeModelWithBidirectionalStream](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModelWithBidirectionalStream.html).** The stream stays open for a bounded time (the page describes 8 minutes), and caller audio can interrupt playback.
3. **[Getting started with speech-to-speech](https://docs.aws.amazon.com/nova/latest/nova2-userguide/sonic-getting-started.html).** Model id `amazon.nova-2-sonic-v1:0`, event order, 16 kHz in, 24 kHz out, 8-minute connection limit, continuation pattern.
4. **[Tool configuration](https://docs.aws.amazon.com/nova/latest/nova2-userguide/sonic-tool-configuration.html).** `promptStart.toolConfiguration` and asynchronous tool calling.
5. **[Nova 2 Sonic model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-2-sonic.html).** Default quota of 20 concurrent bidirectional sessions per account per Region.
6. **[genai-prices AWS snapshot](https://github.com/pydantic/genai-prices/blob/main/prices/providers/aws.yml)**, checked 19 Oct 2026, for the Haiku output rate used in the illustration. Speech and Haiku input rates in the cost table were read from the public us-east-1 Amazon Bedrock price list on 6 Dec 2026. Confirm on the [Bedrock pricing page](https://aws.amazon.com/bedrock/pricing/).

---

## Interview Questions

### Q1. Why speech-to-speech instead of ASR, an LLM, and TTS?

**Answer.** Three models mean three latency budgets and a barge-in seam between them. Stretto's previous solution was already over 500 ms to first audio and handled interruptions badly, on calls where people correct themselves and interrupt. Nova 2 Sonic takes audio and returns audio on one bidirectional stream, and the stream is built to stop speaking when the caller talks. You still keep a transcript. Stretto runs a second, cheaper text model after the call to fill a relational schema. That is the right place for a cascade: off the socket.

### Q2. The interview is 15–20 minutes and the stream is shorter. What do you build?

**Answer.** A continuation protocol in the bridge, not a longer interview crammed into one socket and not a hard stop at the limit. Track stream age. Open a new `InvokeModelWithBidirectionalStream` with the same system prompt and tool config. Send the conversation so far as text, including tool results and which question is open. Switch the caller's audio only after the current spoken response ends. The getting-started guide documents an 8-minute connection limit and a continuation pattern. The Stretto post tells you to read the current limit rather than hard-code it. Average completed calls are about 8 minutes, so many calls fit in one session and the long tail does not.

### Q3. Where does "qualified lead" come from?

**Answer.** Not from Tara. Rules written for the attorneys run on the structured row after the call. Outcomes are qualified, disqualified, or needs-more-information. Attorneys make the final decision. The model is allowed to record facts through tools and through the later extractor. It is not allowed to utter an eligibility decision. Adversarial tests exist specifically so a caller who asks to be marked qualified does not get that from the conversation. If you put the label in the prompt, you will spend the eval budget proving the prompt resisted, and you will still be wrong on the day it does not.

### Q4. How do you test a voice agent for a sensitive financial call?

**Answer.** Separate the gates. First, a listening test: emotional states, time-to-first-audio against an explicit baseline (Stretto used 500 ms), barge-in, tone. That was a week, and it was the go/no-go before integration. Then four suites: happy path through every category, adversarial manipulation, compliance on consent and disclosures, and barge-in at the worst moments, including during the disclosure. Online, follow completion and drop-off by question, not a single thumbs-up. Extraction accuracy in their testing is about 96 percent. Ask what the denominator is before you repeat it. An average that treats "state" and "monthly payment" equally will hide the field attorneys actually price.

### Q5. Tools during the call and Haiku after. Why both?

**Answer.** A tool gives Tara a confirmed slot she can read back, and it gives you a structured trace if the call drops before the end. It is a bad extractor for corrections, because the first `record_vehicle` may be the truck they then retract. Haiku reads the whole transcript once the caller is gone and writes the relational model: many vehicles, many debts, many jobs. Running Haiku on the audio path would reintroduce the cascade latency they removed. The 13-field pilot did not need this richness. The 18-plus category questionnaire does.

### Q6. Walk through a barge-in during the disclosure.

**Answer.** The bidirectional API will stop Tara's audio. That is correct for a normal question and dangerous for a required script. The bridge, not the model's manners, knows the disclosure is unfinished. The next thing Tara is allowed to do is the rest of the disclosure. Log completion before the first intake tool is accepted. Put this in the barge-in suite. A demo that only interrupts Tara while she is asking about a car will miss the compliance failure.

### Q7. What fails first when call volume doubles overnight?

**Answer.** Look at the concurrent-stream quota before you look at Fargate CPU. The Nova 2 Sonic card has described a default of 20 concurrent bidirectional sessions per account per Region, not adjustable. Continuation can hold two sessions for one caller during the swap. Twenty sessions at an 8-minute hold is on the order of 150 completed calls an hour if nobody abandons and nobody overlaps, which is a sketch from the quota, not Stretto's volume. Past that, calls fail while the cluster looks idle. SQS protects extraction from this spike. It does not protect the live socket.

### Q8. Why is the 20 percent conversion figure easy to misuse?

**Answer.** It is a relative lift versus the web form, from early production, before the voice agent was rolled out broadly across districts. It is not a randomized result the post describes, and it is not "20 percent of callers convert." Per-lead value is discussed qualitatively: a complete intake is worth more to attorneys than a short form. There is no published dollar value per lead. The 95 percent cost reduction is per-minute voice cost versus the previous solution, on April 2026 us-east-1 on-demand prices, not a reduction in Stretto's total AWS bill, and not a number you can rebuild without the old vendor's rate.

### Q9. How do you keep continuation from resetting Tara's personality and her place in the form?

**Answer.** The new stream gets the same system prompt and the same tool configuration, plus text history. If the history is a short summary, conditional branches disappear and she re-asks. If the prompt differs, the tone shifts eight minutes in, which on this call is noticeable. Store the history as the turns you actually sent, including tool results. Version that blob with the prompt version so a bad continuation is reproducible. The post describes this pattern. It does not publish the history format.

### Q10. Presales: a contact-center leader says their current voice bot is cheaper per minute.

**Answer.** Ask what the minute buys. Stretto's comparison was per-minute voice cost, 95 percent lower than their previous solution on a stated price basis, and the thing they were buying was a completed intake averaging about 8 minutes with roughly 96 percent field extraction in testing, plus a 20 percent relative conversion lift against a web form in early production. A cheaper minute that abandons, or that cannot be interrupted, or that the compliance team will not put in front of a bankruptcy disclosure, is a different product. Then separate telephony, Fargate, and model speech. Speech output dominates the illustration in this case once you assume roughly equal talk time. Get their concurrency against the Sonic session quota before you quote a monthly total. Do not apply Stretto's 95 percent to their vendor. You do not have the old rate, and neither do they unless they bring it.

### Q11. Presales: the general counsel asks whether the model will tell someone they should file.

**Answer.** Walk the decision, not the model card. Tara collects. She is tested on disclosures and consent before questions. Sorting is an attorney-written rule on structured data, with three labels, and a person makes the final decision. Attempts to talk the agent into a qualification are an explicit test, and the pass condition is that the label did not move. Say what you will not put in the prompt: legal advice, fees, and "you qualify." Say what the post does not specify: how long audio is retained, and how extraction errors on dollar fields are audited. Offer field-weighted sampling and attorney override rate as the operating review, rather than a promise that 96 percent means every payment amount is right.

### Q12. Presales: they already run Amazon Connect and want Tara's architecture unchanged.

**Answer.** Tara's telephony is Twilio because no human takes the call and because the partner already had Media Streams in front of Nova 2 Sonic. The same post says Connect supports Nova 2 Sonic when the job is routing among human agents. If their agents must receive the escalations, start from Connect contact flows and put Sonic on the automated leg, and keep the same split behind it: bridge, continuation, tools that record facts, post-call extraction, rules, person decides. Reusing the Twilio diagram in a human-staffed center drops the transfer path their operation actually needs. The reusable part is the control design, not the carrier.

---

## Related Case Studies

- **[Capitec and Empower contact-center analytics](../aws-contact-center-analytics/)** — post-call speech analytics. Tara is the live conversation those pipelines usually only listen to later.
- **[Trust Bank and KONE evals and guardrails](../llm-evals-guardrails/)** — release gates and runtime checks when a model faces customers. Tara's gates are listening tests, compliance scripts, and rules outside the model.
- **[MoEngage AgentCore Gateway](../moengage-agentcore-gateway/)** — tool authorization for a large API estate. Tara's tool list is small, and the sensitive control is still "the model does not own the decision."
- **[monday.com AI teammates](../monday-ai-teammates/)** — another production agent that is allowed to act only inside a scored, reversible loop.
