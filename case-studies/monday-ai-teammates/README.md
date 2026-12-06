# monday.com – AI Teammates on Amazon Bedrock

## Overview

monday.com runs coding agents as teammates inside a decade-old SaaS codebase: same backlog, same pull-request rules, same revert path as a human builder. The agent at the center of the [July 22, 2026 AWS post](https://aws.amazon.com/blogs/machine-learning/ai-teammates-how-monday-com-runs-production-ai-agents-on-amazon-bedrock/) is **Atlas**, a software-engineer identity in their internal system, Sphera. Atlas has no IDE. He picks up a ticket, opens a pull request, and ships through the same CI the humans use. A later agent, **Morphex**, merges without a human only when every gate is already green.

**Problem.** Pair-programming tools raise individual output and then stall on review, on memory between sessions, and on a codebase whose real dependencies (feature flags, third-party services, production traffic) do not exist on a laptop. The first Atlas pull requests passed local tests and broke in CI. Human review became the bottleneck once generation was no longer the slow part. A vector store of old transcripts did not give the agent a usable memory.

**Business context.** monday.com has millions of paying users, hundreds of microfrontends and microservices, and hundreds of Builders (engineers, PMs, analysts, and product designers). Every agent pull request lands in a product those users expect to survive the next deploy. The post's numbers are monday's internal production data, not a benchmark suite.

**What the post reports** [[1]](https://aws.amazon.com/blogs/machine-learning/ai-teammates-how-monday-com-runs-production-ai-agents-on-amazon-bedrock/):

- **Nine in ten** Builders use AI coding tools every month, up from roughly half a year earlier.
- **Per-engineer pull-request throughput is up by more than half.** The post ties that step-up to L2, where engineers still drive and teams build reusable skills and sub-agents. That is where most of monday operates.
- They describe three levels. **L1** is the assistant: Cursor for fast edits, Claude Code for heavier work. Adoption of that pattern nearly doubled year over year. **L3** is multi-agent delivery, with engineers orchestrating.
- Across the top pull-request-generating agents, no cherry-picking: **about three in ten** pull requests merged, **roughly three-quarters of those with zero human edits**, and a **revert rate in the low single digits**. **Around a quarter** of those pull requests were declined by Guardrails before a human saw them.
- **Morphex**, the first fully autonomous engineering agent, merges **nineteen of every twenty** pull requests automatically, by passing every gate, not by skipping review. It opens more pull requests a month than most engineers. Rejections look like everyone else's: flaky tests, ambiguous specs, unhandled edge cases.
- Guardrails evaluates **tens of thousands of pull requests a month** (agent and human) and runs **hundreds of thousands of standard checks**. **Roughly one in five** pull requests fails at least one standard. Human overrides of those standards are in the **low single digits**.
- The first model call from a warm runner usually goes out in **under a second**.
- They changed **no model, no prompts, and no human nudges** across successive Atlas versions, only the evals, and scores moved on every dimension.

**Key services:** Amazon SNS, Amazon SQS, Amazon EKS, Amazon RDS, Amazon ElastiCache, Amazon EFS, Amazon S3, AWS Secrets Manager, Amazon Bedrock with application inference profiles and PrivateLink. The runtime inside the pod is the Claude Agent SDK, wrapped by `monday-agent-sdk`, which they are not open-sourcing. Autoscaling uses KEDA on a Datadog metric. Pull-request standards read internal knowledge through monday's MCP servers.

Amazon RDS is one of the seven services the post lists. The state section explains ElastiCache, EFS, and S3, and does not say which records sit in RDS. This case does not invent a schema for it.

---

## Architecture

**[Open the interactive architecture diagram](architecture.html)**

[![monday.com AI teammates](architecture.svg)](architecture.html)

One agent, three front doors. A Slack mention, a monday item assignment, and a GitHub review request are the same event, the same session, and the same directory on disk. SNS fans out to a per-team SQS queue. CoWORK consumers on EKS decide which agent owns the message and hand it to a runner pod. The pod calls Bedrock, keeps live state in ElastiCache, keeps the checkout and the diary on EFS, and writes the audit copy to S3.

The pull request does not go to a human because it exists. It auto-deploys to a remote sandbox, runs tests and replayed production traffic, and passes Guardrails. A confidence score either merges it or routes it to a person with the failing signal named.

---

## Data Flow

1. **A teammate wakes the agent.** Someone mentions the agent in Slack, assigns a monday item, or requests a GitHub review. All three hit one session.
2. **SNS receives the event** and fans out to the team's SQS queue by topic and routing key. The queue is the back-pressure valve when Bedrock throttles, the retry and dead-letter path, and the replay log. Before a patched build is promoted, they re-run the last day of events against it.
3. **CoWORK consumes the message** on EKS, resolves the agent that owns the work, and starts or resumes a runner pod. Agents have a stable identity through Slack, GitHub, and monday, under the same RBAC as a human, with a manager and a scope. The board is the shared state: tasks, status, blockers, and handoffs live where the team already looks. An earlier CoWORK in a separate workspace failed because humans had to context-switch to see the agent. They moved it onto monday boards.
4. **The pod mounts EFS.** A session is a directory:

```text
/sessions/<session-id>/
├── repos/          # checked-out workspace
├── secrets.json    # encrypted per-session secrets
└── messages/       # chronological event log

/agents/<agent-id>/
├── MEMORY.md
└── diary/2026-04-21.md
```

The diary excerpt in the post is a redacted illustration, not a customer incident. It shows the shape: in-progress tickets, a standard the agent is blocked on, and a lesson from the previous session ("file the error-registry update before the pull request"). The next session reads that file and does the step in the right order.

5. **Live state stays off the filesystem.** Current task, run cursor, distributed lock, heartbeat, and the agent/human message log are in ElastiCache. The post says reads are sub-millisecond, keys expire on their own, and DynamoDB would work but ElastiCache is cheaper and faster for this access pattern. That cost comparison is their judgment for this shape. They do not publish the bill.
6. **Secrets for the session** come from Secrets Manager. The post says per-session secret management. `secrets.json` on EFS is the encrypted file the SDK expects in the session directory.
7. **Model calls go to Amazon Bedrock** through an application inference profile, over PrivateLink. The wrapper exists so the Claude Agent SDK's call site targets a Bedrock endpoint, so the first call is fast because `node_modules` and plugin caches are already warm, and so evals, plugins, Slack, monday, GitHub, and the review harness stay monday's code. They will delete their wrapper if the SDK grows a better runtime. They intend to keep the harness.
8. **The pull request deploys to a remote sandbox** before any human review. Tests, checks, and replayed production traffic run there. Failure goes back to the agent. The first dozen pull requests had passed local tests and broken in CI, because feature flags, third-party services, and real traffic do not exist on the laptop.
9. **Guardrails review the diff** against monday standards: metrics tagging, feature-flag hygiene, Datadog usage, security boundaries, database and microservice conventions, test quality, documentation. A subset block. Each check is wired to internal knowledge through monday MCP servers, so the reviewer sees what the standard's owners would see. Agent and human pull requests both go through this. About one in five fails at least one standard. Overrides are rare.
10. **A confidence score decides the merge** for the agents they are moving from L2 to L3. Four signals, all available when the pull request opens: every blocking Guardrails standard passed; the recent eval-score window for this agent version; the historical revert rate for this agent, this repo, and this change class; and a green sandbox, which is necessary and not sufficient. Above the threshold, the pull request merges and ships with no human in the loop. Below it, a human gets the specific failing signal. The metric they say they are driving is the fraction of merged agent pull requests that ship without a human reviewer, with revert rate flat or better.
11. **S3 keeps the record.** Final transcripts, snapshots, artifacts, and evals, keyed by session id. EFS is working memory. S3 is the audit trail. Bedrock invocation records are the other audit trail: what the agent sent, in a window a regulator can ask about.

If the runner pod dies, another pod mounts the same EFS path and continues. Crash isolation is per session. KEDA scales the fleet on average active sessions, measured in Datadog. One worker image. Repos are cached on EFS and reused. There is no service mesh and no orchestrator in front of the orchestrator.

---

## AWS Services Deep Dive

| Service | Role in the post | Why it is in this design |
|---------|------------------|--------------------------|
| **Amazon SNS** | Front door for Slack, monday, and GitHub events | One bus, many teams. Fan-out stays out of the agent. |
| **Amazon SQS** | Per-team queue, retries, dead-letter, replay | Back-pressure when Bedrock throttles. A patched agent can be proven on yesterday's events before it is promoted. |
| **Amazon EKS** | CoWORK consumers and one pod per session | A coding agent needs a real filesystem, `git`, and a long run. Lambda is the wrong shape. Per-session pods limit the blast radius. |
| **Amazon EFS** | Session workspace, `MEMORY.md`, diary, cached repos | The Claude Agent SDK and its plugins expect POSIX. A resumed pod mounts the same path. |
| **Amazon ElastiCache** | Lock, heartbeat, cursor, live message log | Hot, expiring, concurrent. They considered DynamoDB and rejected it for this access pattern on cost and latency. |
| **Amazon S3** | Transcripts, snapshots, artifacts, evals | Durable audit, separate from the disk the agent can rewrite. |
| **AWS Secrets Manager** | Per-session secrets | The agent has real credentials. They are not baked into the image. |
| **Amazon Bedrock** | Every model call, via application inference profiles | Cost and capacity in one place, one audit trail, cross-Region failover the agent code does not see, PrivateLink so tokens stay in the VPC. |
| **Amazon RDS** | Listed as one of the seven services | The post does not describe the data model. Do not draw a guessed schema. |
| **Datadog and KEDA** | The scale signal | Not AWS. Average active sessions across pods. Named because the autoscaler is useless without the metric. |
| **monday MCP servers** | Context for Guardrails | The standard-owner's knowledge, not a second copy pasted into a prompt. |

### Tradeoffs they wrote down

**Harness versus runtime.** The Claude Agent SDK is the runtime and, in their words, becoming a commodity. Opinions live in the harness: how an agent is scored, how plugins compose, how it talks to Slack, monday, and GitHub, how output is reviewed. Provider neutrality at the call site is what makes Bedrock the model fabric without forking the SDK.

**Filesystem memory versus a vector store.** They tried stuffing the context window and retrieving over past transcripts. Both worked badly. A markdown memory file and a daily diary, written at session end and read at session start, worked. No embeddings, no recall score. They later called the vector-store work an over-investment, and said evals should have existed on day one rather than month nine.

**ElastiCache versus one database for all state.** Three kinds of state in one store costs money, latency, or correctness. Live state, session files, and audit objects are different lifetimes. Putting the lock in S3 would be slow. Putting the audit trail only on EFS would be a file an agent can edit.

**Sandbox before review.** Local tests were a false green. The sandbox costs a deploy per pull request and removes a class of "it passed on the pod" reviews. A green sandbox does not, by itself, authorize a merge.

**Same gates for humans and agents.** Guardrails on every pull request means the agent is not a shadowed process with a private rubric. It also means the one-in-five failure rate is not an "agent quality" number. It includes human authors.

**Confidence merge versus Morphex.** These are easy to smear together. Morphex already merges 19 of 20 because those pull requests pass every gate, inside one scope. The three-in-ten figure is across the top pull-request-generating agents, a wider and harder set. The confidence score is how they intend to grow the auto-merge fraction without pretending the wide set is already at 19 of 20.

---

## Prompt and Tool Design

The post does not publish Atlas's system prompt. It does publish the memory files, the inboxes, and the review standards. Those are the prompt-and-tool design.

### What the session reads first

A teaching sketch of the start-of-session bundle, not monday's prompt:

```text
You are Atlas, a software engineer on this team. Your identity is the
monday user, the Slack user, and the GitHub user you were given.
Read MEMORY.md, then today's diary, then the event that woke you.

Do the diary's "in progress" items before you start a new ticket.
If the diary says a team wants a registry change in a separate pull
request, do not bundle it.

You may edit the workspace and open a pull request. You may not merge.
A remote sandbox will deploy the pull request and run tests and replayed
traffic. If that fails, fix it and push again. Do not ask a human to
look until the sandbox is green.

Guardrails will review the diff against monday standards. Read the
standard through the MCP tool before you argue with a failure.
```

The merge rule is enforced outside the model. Saying "you may not merge" in the prompt is a backstop. The score is the control.

### Tools the post implies

Not a dumped private schema. The surfaces they name:

| Tool | What it is allowed to do | What it must not decide |
|------|--------------------------|-------------------------|
| monday board | Read and update the agent's item, status, blockers | Whether the pull request is correct |
| Slack and GitHub | Read the mention or the review comment, push a branch, open a pull request | Merge |
| Filesystem on EFS | Edit the repo, append `MEMORY.md` and the diary at session end | Invent a standard |
| MCP standard lookup | Fetch the standard-owner's doc for a Guardrails finding | Override a blocking check |
| Sandbox | Deploy this pull request, run tests, replay traffic, return logs | That green means safe to merge |

Tool results that say "flaky test" go back into the diary, because that is how the next session avoids repeating the bundle mistake in the published excerpt. A vector index over the CI log is the design they already found worked badly.

### Guardrails as reviewers, not as a prompt paragraph

Each standard is an automated reviewer. Blocking versus non-blocking is a property of the standard. The model does not choose. Wiring them through MCP means a standard change is a document the reviewer re-reads, not a prompt release. About one in five pull requests bounce. If that rate collapses overnight, the checks got weaker or the agents started routing around them. Both are incidents.

### Evals are the prompt you are actually iterating

Five LLM-scored dimensions per pull request, as published:

- Intent and decision
- Execution and artifact
- Completeness and usefulness
- Instruction and boundary
- Efficiency

Plus deterministic metrics per agent: pull requests merged, revert rate, zero-touch merge rate. The post's result is that holding the model and the prompts fixed, and changing only these evals, moved scores on every dimension. The harness feeds the evals back. They do not publish the judge prompt or the weight of each dimension. Do not invent a formula and attribute it.

---

## Key Design Decisions

### 1. Agents are rows in the same directory as people

**Decision.** Sphera shows humans and agents on one team page. Each agent has a profile, a manager, a scope, and a performance score. The same identity is the Slack user, the GitHub user, and the monday user.

**Why.** A side system with its own login becomes un-auditable the moment it can push code. Existing RBAC, existing review, existing revert. Governance by reuse, which is the phrase the post is arguing for.

**Result.** Deactivating an agent is the same gesture as deactivating a teammate. The post does not claim this removed all new controls. Guardrails and the confidence score are new. They sit on the existing identity, not beside it.

### 2. One queue, three inboxes

**Decision.** Do not run a Slack agent, a GitHub agent, and a monday agent.

**Why.** Memory and the workspace have to be shared or the agent contradicts itself across tools. The expensive bug they describe is agents in silos opening pull requests no team owned.

**Result.** CoWORK on the team's board is both the router and the place a human looks. The first version that lived elsewhere was the one they would undo.

### 3. Memory is a file

**Decision.** `MEMORY.md` plus `diary/YYYY-MM-DD.md`, written at the end, read at the start. POSIX on EFS so any pod can resume.

**Why.** Transcript retrieval brought back the wrong session, and context stuffing crowded out the repo. A diary can say "do the registry pull request first" in one sentence the next run cannot miss. Embeddings can say something nearby.

**Result.** They list the vector store as a mistake. Session 2 now knows what session 1 learned. The diary date in the post is an example file, not a reported outage.

### 4. Evals before a model upgrade

**Decision.** When quality stalled, they did not change the model. They added deterministic rates and the five judged dimensions, and fed both into the harness.

**Why.** "Looks fine" stopped working once volume picked up. A model swap would have confounded the only signal they had.

**Result.** Scores moved on every dimension with prompts held fixed. They say evals should have been in on day one, not month nine. That is the operating lesson, and it is stronger than any unpublished benchmark delta because they do not publish the before and after scores.

### 5. Merge is four signals

**Decision.** Auto-merge only when blocking Guardrails passed, the agent's recent eval window is acceptable, the revert rate for that agent-repo-change-class is acceptable, and the sandbox was green. Otherwise a human, with the failed signal written down.

**Why.** Morphex shows a narrow scope can already sit at 19 of 20 by passing the same gates. The wider set merges about 3 in 10, with a low-single-digit revert rate on what remains after Guardrails drops about a quarter. That filtered revert rate is the evidence they cite that a confidence threshold is workable. It is not evidence that every agent pull request should merge itself.

**Result.** The metric for the following two quarters, as of the post, is the share of merged agent pull requests with no human reviewer, revert rate held. Thresholds themselves are not published.

---

## Scale, Cost, and Latency

### Published

| Fact | Scope |
|------|--------|
| 9 in 10 Builders use AI coding tools monthly | Humans using tools, including L1. Not "90 percent of pull requests are written by agents." |
| PR throughput per engineer up by more than half | Tied to L2 in the post. |
| ~3 in 10 PRs merged | Top PR-generating agents, not cherry-picked. |
| ~3/4 of those merges had zero human edits | Of the merged subset, not of all opened pull requests. |
| Revert rate, low single digits | On that population. Not a published percentage. |
| ~1/4 declined by Guardrails before a human | Same top-agent population. |
| ~1 in 5 PRs fail at least one standard | All Guardrails traffic, agent and human. Tens of thousands of pull requests a month, hundreds of thousands of checks. |
| Human overrides, low single digits | Of Guardrails decisions. |
| Morphex, 19 of 20 auto-merged | One autonomous agent, same gates. Not the 3-in-10 population. |
| First model call usually under a second | Warm `node_modules` and plugin caches on the runner. Not model time-to-first-token, and not time-to-merge. |
| Millions of paying users, hundreds of services | The codebase the pull request lands in. Not agent QPS. |

No token volumes, no model id, no dollar figure, no p50 for a pull request.

### Latency (illustrative)

| Stage | What the post supports |
|-------|------------------------|
| Queue | SQS absorbs Bedrock throttling. A retry is a feature. No delay target is published. |
| Pod start to first model call | Usually under a second when the image is warm. A cold image that installs dependencies inline would miss this. |
| Model turn | Not published. Coding turns are dominated by the model once the pod is up. |
| Sandbox | A full deploy plus tests plus replayed traffic, before a human. This is the long pole they added on purpose after CI broke what local tests missed. No duration is published. |
| Review | Guardrails are automated. The human wait is what they are trying to remove for the high-confidence slice. By late Q1 2026, review, not generation, was the bottleneck. |

### Cost (illustrative estimate)

monday does not publish spend. Application inference profiles exist so they can answer the question from billing data. The table below is a stand-in you can re-rate. It is not their bill.

**Assumptions, all ours:**

- 200 sessions a day, 30 days, **6,000 sessions a month**. "Hundreds of agents" in the post is a fleet size, not a session count.
- **40 model turns** per session.
- **15,000 input tokens** and **1,500 output tokens** per turn. A repo-sized prompt can be much larger. This is a placeholder so the arithmetic is visible.
- Stand-in rates: Claude 3 Haiku on-demand, because those rates were checked and the post names no model. Input **$0.25 per million** (`USE1-Claude3Haiku-input-tokens` on the us-east-1 Bedrock price list, read 6 Dec 2026). Output **$1.25 per million** from the price-list snapshot checked 19 Oct 2026 [[2]](https://github.com/pydantic/genai-prices/blob/main/prices/providers/aws.yml). A coding agent on a frontier model will not cost this. Multiply both lines by (your model's price / these rates). Confirm current prices.

| Line | Quantity | Illustrated Haiku cost |
|------|----------|------------------------|
| Input | 6,000 × 40 × 15,000 = 3,600 million tokens | $900 |
| Output | 6,000 × 40 × 1,500 = 360 million tokens | $450 |
| **Model stand-in** | | **$1,350 / month** |

EKS (one pod per active session), EFS (cached repos and workspaces), ElastiCache, NAT, and the sandbox environment are outside this number and can dominate it. The post's cost control is not a cheaper model story. It is: every call is tagged through an inference profile, cross-Region failover does not fork the agent, and they refused to spend the next quarter on a model upgrade before the evals moved.

---

## Guardrails and Security

**Identity is the human system's identity.** The agent is a real user in Slack, GitHub, and monday, under the same RBAC. A parallel "agent admin" role is the design they avoided. Deactivate the user and the agent stops.

**The model does not merge.** Merge is the confidence function over Guardrails, eval trajectory, historical reverts, and the sandbox. The prompt can ask. The score disposes.

**Sandbox is not production, and it is not optional.** Feature flags and replayed traffic are why local green was a lie. Production credentials do not need to live in that environment for the tests they describe. The post does not publish the sandbox's IAM boundary. A review of this design starts there: the pod that can open a pull request should not also be the role that edits the confidence threshold.

**Secrets are per session,** via Secrets Manager, with an encrypted file on the session directory because the SDK expects a file. A resumed pod on another node still needs that file. EFS permissions are part of the control. The post does not spell out the file mode.

**PrivateLink and invocation logs.** Model traffic stays in the VPC. Application inference profiles are how they answer "what did agents send, in this window?" S3 holds the transcript and the eval. Two trails, for two questions: the provider's record of the call, and monday's record of the session.

**Guardrails see standards through MCP,** including security-boundary rules. The diary excerpt is blocked on a Guardrails security-boundary rule waiting on the standard's owner. That is the shape of a stop: the agent waits, it does not talk itself into an exception. Overrides exist and are rare (low single digits). An override spike is the audit.

**Revert stays the backstop.** Morphex uses the same revert protocol as every builder. Auto-merge without a revert path is not the design. The low-single-digit revert rate is what makes the score believable, and it is only believable on the population Guardrails already filtered.

**They are not publishing the SDK.** The post says the wrapper is small and the harness is monday-specific. Nothing in this case depends on reading their repo.

---

## Observability

What they already correlate, because the score needs it:

- Per agent: merged, reverted, zero-touch merge rate.
- Per pull request: five judge dimensions, plus which agent version produced it. The eval result is only meaningful per version. They held the model still so this would be true.
- Per (agent, repo, change class): historical revert rate. A dependency bump in a low-risk service is not a monolith migration. The score is wrong if change class is a single bucket.
- Guardrails: which standard failed, blocking or not, whether a human overrode it. Volume is high enough (hundreds of thousands of checks a month) that a broken standard shows up as a rate, not an anecdote.
- Sandbox: pass/fail and the log the agent reads when it retries. A green that did not actually replay traffic will inflate the merge rate and the revert rate together.
- Bedrock: tokens, errors, and throttles on the inference profile, which is also the SQS back-pressure signal.
- Runner: time to first model call, session resumed versus started, EFS mount failures. The "under a second" claim is this metric.
- KEDA: average active sessions, from Datadog. Scale on the queue depth alone will start pods that have no session yet, or miss pods that are busy and not pulling.

Replay of the last day of events against a patched build is an observability practice as much as a deploy practice. If you cannot re-run yesterday, you cannot tell a harness change from a traffic change.

---

## Failure Modes

### 1. Local green, CI red

**What happened.** Atlas's first dozen pull requests. The post names feature flags, third-party services, and real traffic as the missing dependencies.

**What they do now.** Every pull request auto-deploys to a remote sandbox. Tests, checks, and replayed traffic run before a human is asked. Failure returns to the agent. A green sandbox is then necessary for auto-merge and still not sufficient.

### 2. The agent forgets yesterday

**What happened.** Session 2 had no idea session 1 existed. Context stuffing and vector retrieval over transcripts both worked badly.

**What they do now.** Diary and `MEMORY.md` on EFS, read at start, written at end. The published lesson in the sample diary is procedural ("file the registry change first"), which is exactly what similarity search fumbles.

### 3. Pull requests nobody owns

**What happened.** Agents in a silo opened work no team was accountable for. The first CoWORK lived off to the side, so humans did not see it.

**What they do now.** The board the team already uses is the state layer. The router's view and the human's view are the same board.

### 4. Review becomes the queue

**What happened.** By late Q1 2026, generation was no longer the bottleneck. Guardrails had taken the checks humans used to do, and a person still approved every pull request.

**What they do now.** Morphex auto-merges inside a scope where 19 of 20 already pass every gate. The wider population uses a four-signal score, and the explicit goal is more reviewer-free merges at a flat revert rate. They do not claim the wider population is at 19 of 20.

### 5. A model upgrade hides a harness regression

**What would go wrong.** Shipping a new model and a new prompt and a new eval in one week makes the five dimensions uninterpretable.

**What they did.** Held model, prompts, and human nudges fixed. Moved evals only. Scores moved on every dimension. The post does not give the numeric deltas. The method is the part worth copying.

### 6. Auto-merge on the wrong change class

**What would go wrong.** One revert rate for "Atlas" treats a dependency bump like a migration. The next migration inherits a threshold it did not earn.

**What they require.** The third signal is per agent, per repo, and per change class. If change class is missing, the score is not the score in the post. Route it to a human.

### 7. Guardrails rot

**What you see.** The one-in-five failure rate falls, overrides rise, and reverts follow a month later.

**Why.** A standard's MCP document drifted, a blocking check was demoted, or agents learned a phrasing that skips the checker.

**What to do.** Overrides are a first-class metric. They are already low single digits. Alert on the delta. Re-run the last day of events, which they already do before promoting a build, and compare standard-failure rates.

---

## Evaluation Strategy

### Published

Two layers, both feeding the harness:

1. **Deterministic, per agent.** Pull requests merged, revert rate, zero-touch merge rate.
2. **LLM-scored, per pull request.** Intent and decision, execution and artifact, completeness and usefulness, instruction and boundary, efficiency.

The experiment they report: successive Atlas versions, model fixed, prompts fixed, human nudges fixed, evals changed, scores moved on every dimension. They do not publish the scores. "Moved" is the claim.

Guardrails are a separate, non-model gate. Tens of thousands of pull requests a month, hundreds of thousands of checks, about one in five pull requests failing at least one standard, overrides in the low single digits. For the top agents, about a quarter of pull requests never reach a human because Guardrails declined them.

The confidence score consumes both layers plus the sandbox. It does not replace them.

### How to run this without their judge

**Freeze the candidate.** One variable. If you change the model, do not also change the rubric. Their result is only interpretable because they did not.

**Grade the diff and the trace, not the chat.** The dimensions are about the pull request: what was decided, what landed, whether it followed instructions, whether it thrashed. A fluent summary of a bad diff will pass a chat eval and fail this one.

**Split the deterministic metrics by change class** before you draw a threshold. Otherwise the 3-in-10 and the low-single-digit revert rate get applied to the migration they were not measured on.

**Keep Morphex's 19-of-20 in its own row.** It is a floor they mention for one agent that passes the same gates, not a company-wide merge rate.

**Replay yesterday** before you promote the harness. They already do this with the SQS log. An eval that only runs on fresh traffic cannot tell a bad deploy from a quiet day.

**Do not wait nine months.** They say that directly. The score lift from evals was the result they wished they had started with. There is still no published magnitude on that lift.

---

## Build It Yourself

A weekend version is one SQS queue, one worker process, one Bedrock application inference profile, a directory that pretends to be EFS, and a check script that pretends to be Guardrails. It will not merge anything.

```mermaid
graph LR
    Q[SQS message] --> W[Worker]
    W --> D[session directory]
    W --> B[Bedrock converse]
    W --> G[Local guard script]
    W --> S3[Transcript object]
```

### Code sketch

`converse` is the Bedrock API. The model id is an application inference profile ARN, which is how the post routes every call for cost and audit. The profile is yours. The post does not name the foundation model behind theirs.

```python
import os
from pathlib import Path

import boto3

bedrock = boto3.client("bedrock-runtime")
s3 = boto3.client("s3")

PROFILE = os.environ["BEDROCK_APPLICATION_INFERENCE_PROFILE_ARN"]
ROOT = Path(os.environ.get("SESSION_ROOT", "/tmp/sessions"))


def session_dir(session_id: str, agent_id: str) -> Path:
    path = ROOT / session_id
    (path / "repos").mkdir(parents=True, exist_ok=True)
    (path / "messages").mkdir(parents=True, exist_ok=True)
    memory = ROOT / "agents" / agent_id / "MEMORY.md"
    memory.parent.mkdir(parents=True, exist_ok=True)
    memory.touch(exist_ok=True)
    return path


def run_turn(session_id: str, agent_id: str, task: str) -> str:
    memory = (ROOT / "agents" / agent_id / "MEMORY.md").read_text()
    response = bedrock.converse(
        modelId=PROFILE,
        system=[{
            "text": (
                "You are a software-engineer agent. Read the memory. "
                "Propose a patch plan. Do not claim the change is merged.\n\n"
                f"MEMORY.md:\n{memory}"
            )
        }],
        messages=[{"role": "user", "content": [{"text": task}]}],
    )
    text = response["output"]["message"]["content"][0]["text"]
    out = session_dir(session_id, agent_id) / "messages" / "turn.txt"
    out.write_text(text)
    s3.put_object(
        Bucket=os.environ["AUDIT_BUCKET"],
        Key=f"sessions/{session_id}/turn.txt",
        Body=text.encode(),
    )
    return text


def guard(diff_text: str) -> list[str]:
    """A stand-in for one blocking standard. Not monday's Guardrails."""
    failures = []
    if "TODO" in diff_text and "feature flag" not in diff_text.lower():
        failures.append("feature-flag hygiene: new behavior has no flag")
    return failures
```

Wire `run_turn` to an SQS poller. On a non-empty `guard` result, send the message back to the agent as the next user turn. Do not call a merge API from this process. Add the diary write at the end of the session as a plain file append. That is the memory design, and it is the part worth having on disk the same day.

Create the application inference profile in the Bedrock console or with the inference-profile API, pointed at a foundation model you are allowed to invoke, and tag it. The post's reason for the profile is that cost and the audit trail stay queryable when you have more than one agent. The ARN, not a bare model id, is what `converse` receives as `modelId`.

### What you skip on the weekend

- KEDA, Datadog, and one pod per session. One process is enough to feel the queue.
- Replay of a full day. Keep the SQS messages. Replay ten.
- MCP. A markdown file of standards next to `guard()` is the same idea at one team.
- Auto-merge. You do not have a revert rate yet. The score without the rate is the mistake the post is structured to avoid.

### Dependencies

```
boto3
```

The Claude Agent SDK is what monday wraps. You do not need it to learn the queue, the directory, and the inference profile. Add it when the weekend worker is looping on a real repository and you want POSIX tool use rather than a single `converse` turn.

---

## References

1. **[AI Teammates: how monday.com runs production AI agents on Amazon Bedrock](https://aws.amazon.com/blogs/machine-learning/ai-teammates-how-monday-com-runs-production-ai-agents-on-amazon-bedrock/)** (22 Jul 2026). Primary source for Sphera, Atlas, Morphex, the AWS services, the memory layout, Guardrails, and every rate in this case. The authors include monday engineers and AWS. Figures are described as monday's internal production data.
2. **[genai-prices AWS snapshot](https://github.com/pydantic/genai-prices/blob/main/prices/providers/aws.yml)**, checked 19 Oct 2026, for the illustrative Haiku output rate. Haiku input was read from the public us-east-1 Amazon Bedrock price list on 6 Dec 2026. The post does not use these rates.
3. **[Amazon Bedrock application inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles.html).** The product feature the post uses so each model call is attributable. Confirm the current API name in the Bedrock docs before you copy the weekend sketch into a pipeline.

---

## Interview Questions

### Q1. Design a coding agent that can open pull requests in a ten-year-old SaaS codebase. Where do you start?

**Answer.** Not with the model. Start with identity, the queue, and the place humans already look. One agent identity in the existing RBAC, three inboxes onto one session, a per-team queue so Bedrock throttling becomes back-pressure, and the team's board as the state. Give the agent a real filesystem, because the SDK and `git` will not forgive an object store pretending to be a repo. Put live locks in a cache, the workspace and the diary on a shared filesystem, and the transcript in object storage. Then, before anyone talks about auto-merge, deploy every pull request to an environment that has feature flags and something like production traffic. monday's first dozen pull requests are the reason. Local tests were green. CI was not.

### Q2. The agent passes unit tests and fails CI. What do you change?

**Answer.** Stop treating the laptop as the environment. Auto-deploy the branch to a remote sandbox and run the checks there, including a replay of traffic if the bug depends on a flag or a third-party service. Feed the failure to the agent and let it push again before a human is paged. Keep a human for everything the sandbox cannot see. A green sandbox is one input to a merge decision. monday lists it as necessary and not sufficient, next to Guardrails, the eval window, and the revert history for that kind of change.

### Q3. Should the agent remember prior sessions in a vector store?

**Answer.** That is what they tried, plus stuffing transcripts into the window. Both worked badly. What worked was a markdown file and a daily diary on a filesystem any pod can mount, written at the end and read at the start. The content that matters is procedural and short: which ticket is in progress, which standard blocked the merge, which team wants a separate pull request. Similarity search is a poor index for "do this first." They call the vector-store investment a mistake. Use retrieval when the memory is a large body of documents. Use a file when the memory is how this agent is supposed to behave tomorrow morning.

### Q4. You want to upgrade the model because code quality feels flat. What do you do first?

**Answer.** Freeze the model. Add evals, and change only those. Deterministic rates per agent (merged, reverted, zero-touch) and a judged score per pull request on decision, artifact, completeness, instruction-following, and efficiency. monday held prompts and human nudges fixed too, and the scores moved on every dimension. They do not publish by how much. They do say they should have had the evals on day one rather than month nine. A model upgrade in the same week as a rubric change makes the move unreadable. Application inference profiles at least keep the cost of the experiment in one place.

### Q5. Explain the difference between "3 in 10" and "19 in 20."

**Answer.** They are different populations, and the post keeps them apart. About three in ten is the merge rate across the top pull-request-generating agents, without cherry-picking. Of the ones that merged, about three-quarters had no human edits. About a quarter of that population was declined by Guardrails before a human. The revert rate on what got through is in the low single digits. Nineteen in twenty is Morphex, one autonomous agent, merging because every gate passed, in the same repo and the same revert protocol as everyone else. Using 19 in 20 as the company-wide agent merge rate is a misquote. Using 3 in 10 as "70 percent of agent code is rejected" is also sloppy: a quarter never reach a human, and the rest include drafts that fail tests for ordinary reasons.

### Q6. Design the auto-merge score.

**Answer.** Four signals, all knowable when the pull request opens. Every blocking standard passed. The recent eval window for this version of this agent is acceptable. The historical revert rate for this agent, in this repo, for this class of change, is acceptable. The sandbox was green. Miss any one, and a human reviews, with the miss written on the pull request. Do not include a model self-assessment of confidence. They do not. Do not let a green sandbox skip the revert history. A dependency bump that has never been reverted is not evidence about a schema migration. The target metric is the share of merged agent pull requests with no human, at a revert rate that does not get worse.

### Q7. Why a pod per session instead of a shared worker pool?

**Answer.** Crash isolation and a POSIX workspace. The session directory, the checkout, and the diary are the agent's state. A shared worker that checks out two repos in one process will cross wires. EFS lets a replacement pod mount the same path and continue, so the isolation is of faults, not of progress. They scale with KEDA on average active sessions, measured in Datadog, rather than on CPU. A coding agent can be busy and almost idle on CPU while it waits on the model. SQS depth still matters for back-pressure. It is the wrong sole signal for how many workspaces are open. One image, repos cached on EFS, no service mesh. The post is proud of how little platform sits under the harness.

### Q8. Where do standards live so agents and humans fail the same way?

**Answer.** In automated reviewers on every pull request, blocking or not as a property of the standard, with the text of the standard fetched through MCP from the team that owns it. Metrics tags, feature flags, Datadog, security boundaries, data and service conventions, tests, docs. About one in five pull requests fails something. That rate includes humans. Overrides are rare, and an override is an event, not a quiet checkbox. If agents had a softer rubric, the revert rate on agent merges would not be comparable to anything, and the confidence score would be grading a different product than the one humans ship.

### Q9. What would you undo, based on what they say they would undo?

**Answer.** Three things, in their words. Evals in the first week, not the ninth month. No vector store for session memory once a diary file is obviously the interface. The board the humans already use as the first UI, not a second workspace they have to remember to open. None of these require their SDK. All three are cheaper to copy than the confidence score, and the score does not work without the first one.

### Q10. Presales: a VP of engineering wants agents merging to production next quarter.

**Answer.** Use the two rates, and do not average them. A narrow agent that already passes the same gates humans pass can sit near 19 of 20 auto-merges. monday's Morphex is that story, and the rejections are flaky tests and bad specs, not a special agent failure. A wider set of their top agents merges about 3 in 10, after Guardrails removes about a quarter, with a low-single-digit revert rate and most of the merges untouched by a human. The offer is the score, not a date. You need blocking checks, a sandbox that is not the laptop, an eval that can move while the model stays still, and a revert rate broken out by change class. Until the revert series exists, the honest rollout is human merge with the failing signal pre-filled. Quote their late-Q1-2026 lesson: generation stopped being the bottleneck, review was. Selling more tokens does not fix review.

### Q11. Presales: the security team says an agent must not have GitHub credentials.

**Answer.** An agent that opens pull requests has some write credential. The design question is which identity, and what that identity cannot do. monday made the agent a real user in the same RBAC as a builder, so disablement, review, and revert already apply, and so there is not a shadow admin. The model is still not the merge actor. Merge is outside the prompt, on four signals, and production revert stays in place. Credentials are per session through Secrets Manager, model traffic stays on PrivateLink, and invocation logs plus the session transcript are how they answer a regulator's question about a window of time. What the post does not give you: the sandbox role's exact IAM, or a published pen-test. Do not invent one. Offer to write the role boundary with them: the runner can push a branch, the runner cannot change the threshold, the sandbox cannot read production secrets it does not need for the replay.

### Q12. Presales: "We already have Copilot. Why is this a platform?"

**Answer.** Copilot-style assistance is their L1. They use Cursor and Claude Code, adoption of that pattern nearly doubled, and nine in ten builders use some AI coding tool monthly. The throughput step-up they describe, more than half, sits at L2: reusable skills, with the engineer still driving. The platform work is everything after a suggestion: one queue, a memory the next session actually reads, a sandbox, standards on human and agent pull requests alike, and a merge score that can be wrong in a bounded, revertible way. L1 does not need EFS and a confidence function. L3 does. If they are happy at L1, do not sell them a pod per session. If review is the queue, the case to walk is Guardrails plus the sandbox, and only then the auto-merge slice.

---

## Related Case Studies

- **[TymeX and DTCC code productivity](../aws-code-productivity/)** — IDE assistance and the productivity claims around it. Atlas is past the IDE: the agent is the author, and the question is merge.
- **[Shopify Sidekick](../shopify-sidekick/)** — a production agent with evals, self-healing, and a published cost-reduction path. Different loop, same refusal to ship on "looks fine."
- **[MoEngage AgentCore Gateway](../moengage-agentcore-gateway/)** — MCP as the authorization boundary for a large API estate. monday uses MCP so Guardrails read the standard's source, which is a smaller and equally deliberate tool surface.
- **[Trust Bank and KONE evals](../llm-evals-guardrails/)** — judge models and release gates. monday's extra constraint is that they moved the judge while holding the generator still, and used that as evidence.
