# MoEngage – MCP Gateway for a Private API Estate

## Overview

MoEngage turned a private estate of about 400 REST APIs into tools that internal agents can call, without standing up a Model Context Protocol (MCP) server per team and without putting those APIs on the public internet. The control point is [Amazon Bedrock AgentCore Gateway](https://aws.amazon.com/blogs/machine-learning/how-moengage-turned-over-400-apis-into-agent-tools-with-agentcore-gateway/): OpenAPI in, MCP tools out, Cedar policies evaluated before the tool catalog is serialized, and managed egress over Amazon VPC Lattice.

**Problem.** The capabilities agents need already existed as internal APIs: campaign creation, segment queries, delivery stats. Those APIs were built by 25 engineering teams, run in private VPCs, and are isolated per Region so MoEngage can meet data-residency commitments. They are not exposed to the public internet. Giving a model the catalog, the network path, and the right to set tenant identity would have been the unsafe version of "just add tools."

**Business context.** MoEngage is an agentic customer-engagement platform. More than 1,350 consumer brands use it for push, email, in-app, SMS, WhatsApp, and RCS. The agents in this post are internal: a campaign QA agent, a delivery-health agent, and a segment-builder agent sit on the daily workflow of a marketing team member. This is a platform story, not a chatbot launch. Product teams keep owning REST. One AI platform team owns the protocol, the policy, and the connectivity.

**What the October 29, 2026 AWS post reports** [[1]](https://aws.amazon.com/blogs/machine-learning/how-moengage-turned-over-400-apis-into-agent-tools-with-agentcore-gateway/):

- Roughly **400** registered API operations, built by **25** engineering teams, in private VPCs across **seven** AWS Regions.
- The gateway serves those operations to **10** internal agents.
- The deployment had been in production for **three months** at the time of the post.
- MoEngage estimates the approach saved about **six months** of platform engineering, because they did not build and operate 20 MCP servers or provision per-API networking in seven Regions.
- Onboarding a new API is a spec annotation and a CI run, **hours instead of days** of networking and security review.
- No product team has written MCP server code, provisioned agent networking, or implemented Cedar policies.
- A full `tools/list` at roughly 50 tokens of JSON schema per tool is **over 20,000 tokens** before the agent does useful work. Client-side filtering does not fix that: the catalog has already crossed the wire, and it is not an authorization boundary.

**Key services:** Amazon Bedrock AgentCore Gateway, Cedar policies, Amazon VPC Lattice, interface VPC endpoints, IAM SigV4, OpenAPI specs in CI. A separate public MCP server, for human sessions from Claude and other clients, uses OIDC JWTs on AgentCore Runtime. That is a different surface.

---

## Architecture

**[Open the interactive architecture diagram](architecture.html)**

[![MoEngage AgentCore Gateway](architecture.svg)](architecture.html)

The diagram is the internal path only. Solid arrows are a live tool call. Dashed arrows are CI registration and the API result coming back.

Two paths:

- **Call path.** A marketing user gives an agent a task. The agent process, on EC2 or in a container, signs with the IAM role it already has. Traffic stays on a VPC interface endpoint with private DNS. The gateway evaluates Cedar, optionally resolves tools by semantic search, and calls the private API through VPC Lattice. Tenant identity travels as headers the model never sees.
- **Registration path.** A product team opts an operation in with an `x-moe-mcp` block on the OpenAPI spec. CI validates the block, registers the gateway target, and applies the Cedar policy. An endpoint with no block is not a tool. CI does not warn about the absence.

The post is explicit that this internal gateway uses SigV4, not JWT. Agents are services that already have IAM roles, so there is nothing new to issue, rotate, or store. The public MCP server is the JWT surface. Do not collapse the two when you redraw this.

---

## Data Flow

1. **Opt in.** A team adds `x-moe-mcp` to an operation that should be a tool. `external: false` and `internal: true` exposes it to internal agents only. The same flags can expose an operation to the public MCP server, the internal gateway, or both. Cache-warmup routes and migration triggers stay unmarked on purpose.
2. **CI registers the target.** The pipeline validates the block, registers the OpenAPI spec as an AgentCore Gateway target, and applies Cedar. The tool name is `Target___operationId`, for example `CampaignsAPI___searchCampaigns`. When the spec changes, the tool changes. When the operation is removed, the tool disappears. No separate MCP artifact is kept in sync.
3. **A task arrives.** The campaign QA agent, the delivery-health agent, or the segment builder receives a natural-language task. New agents start with zero hardcoded tool references.
4. **Authenticate as a service.** The MCP client (the official MCP SDK, LangChain, Google ADK, or MoEngage's own runner) signs with SigV4. Because SigV4 occupies `Authorization`, any caller-forwarded bearer token moves to a dedicated MoEngage-prefixed header. Header propagation is capped. The set is deliberate.
5. **Discover without tenant context.** `tools/list` and tool search carry no tenant identity. Only `tools/call` does. Discovery stays cheap, and the audit trail is unambiguous: every identity-bearing request is an actual data access.
6. **Cedar runs before serialization.** Partial evaluation filters the catalog per principal. A campaign QA bot can be permitted `campaigns-read` and forbidden `write-actions`. Write tools are absent from its `tools/list`. There is nothing for the client to filter.
7. **Search, then call.** The client library exposes one meta-tool, `search_tools`. The model describes the task. Semantic search (`x_amz_bedrock_agentcore_search`) returns candidates. Only those definitions enter the rest of the turn. Matching is on description, so renaming `get_segment_user_count` to `get_segment_size` does not break agents that search for "segment user count."
8. **Identity is injected.** The client library turns a small `Identity` object into `X-MOE-*` headers: tenant, user, role, and database context. Those fields are not tool parameters. A prompt cannot talk the model into changing them, because the model never receives them as arguments it can set.
9. **Private egress.** The gateway reaches the API through AgentCore managed egress over VPC Lattice. Inbound, the gateway is reachable only through the interface endpoint. Onboarding another API adds a target, not a network topology change. That is what made seven Regions tractable.
10. **The API answers.** The result returns through the gateway to the agent. The model continues the task with a handful of tool definitions, not several hundred.

---

## AWS Services Deep Dive

| Service | Role in this system | Why it is here |
|---------|---------------------|----------------|
| **Amazon Bedrock AgentCore Gateway** | Managed MCP server. OpenAPI targets become tools. | Removes the tool-generation pipeline, alias registry, and protocol upgrades MoEngage would have owned. |
| **Cedar policy engine** | Evaluated before `tools/list` is built. | Server-side authorization. Client-side `tool_filter` is not a boundary. |
| **Amazon VPC Lattice** | Managed egress to private APIs. | One network path, reused by every API, instead of NAT, reverse proxy, or VPN per integration. |
| **Interface VPC endpoints** | Inbound path with private DNS. | No public hop to the gateway. |
| **IAM SigV4** | Agent-to-gateway auth. | Agents already have roles. No extra credential to rotate on the internal path. |
| **OpenAPI plus CI** | Source of truth for the tool catalog. | Product teams already maintain the spec. The AI platform team does not take a ticket per endpoint. |
| **AgentCore Runtime (separate)** | Hosts the public MCP server with OIDC JWTs. | Human-authenticated sessions from Claude and other clients. Different threat model than service-to-service SigV4. |

### Tradeoffs they wrote down

**Twenty MCP servers versus one gateway.** Twenty servers means twenty deployments to patch as MCP evolves. A cross-domain agent (read a campaign, check its segment, inspect delivery stats) would connect to several servers and reconcile them. Every team would need MCP expertise that is not their product. MoEngage rejected that and made a rule: individual engineering teams do not implement MCP. They declare which operations are tools. The platform team owns the MCP layer.

**A custom central MCP server versus AgentCore Gateway.** A homegrown server would still leave them building tool generation, a policy file format, a rename registry, and circuit breakers. The post calls that undifferentiated work. It does not make the agents smarter or the campaigns better.

**Per-integration networking versus Lattice.** Private-only was non-negotiable. NAT plus reverse proxy plus VPN, multiplied by seven Regions, grows faster than the agent set. A solution that exposed an API "but with authentication" failed the constraint.

**Client-side tool filters versus Cedar.** At ~50 tokens of schema per tool, 400 tools are more than 20,000 tokens on every connection. Filtering after the response is built spends that budget and still shows a write tool to an agent that should not know it exists.

**Semantic search versus stable tool names.** Hardcoding tool names is brittle under renames. Search on description is how new agents pick up a new or renamed operation without a code change.

The post does not publish a model ID. Agents still need a foundation model to plan and to phrase the search query. Which model, and whether it sits behind an application inference profile, is not stated. Treat any model choice below as a stand-in.

---

## Prompt and Tool Design

### Tool text is not API text

MoEngage found that reusing developer-facing descriptions made models pick tools for implementation detail ("returns a paginated list") instead of intent ("find campaigns by status or channel"). The spec keeps both. This block is the one published in the post [[1]](https://aws.amazon.com/blogs/machine-learning/how-moengage-turned-over-400-apis-into-agent-tools-with-agentcore-gateway/):

```yaml
paths:
  /campaigns:
    get:
      operationId: listCampaigns
      description: |
        Returns a paginated list of campaigns. Supports filtering by
        status, channel, date range, and tags.
      x-moe-mcp:
        expose:
          external: false
          internal: true
        tool_description: |
          Find campaigns by status or channel. Returns campaign ID, name,
          status, and channel. Use the returned campaign_id with
          get_campaign for full details, or send_campaign to launch it.
        param_overrides:
          status:
            description: |
              Filter by campaign status. Use 'active' for running
              campaigns, 'scheduled' for upcoming. Omit for all.
```

Four rules sit in that block:

- **Opt-in.** No `x-moe-mcp` means not a tool. Absence is the correct state for most routes.
- **Internal and external are independent.**
- **`tool_description` and `param_overrides` are model-facing.** They do not replace the developer docs.
- **Descriptions tell the model the next tool.** The list tool says to use `get_campaign` or `send_campaign` with the returned id. That is how a search-first agent chains calls without memorizing the catalog.

OpenAPI targets on AgentCore Gateway require `operationId`. The documented tool action shape is `target___operationId` (three underscores). Complex schema composition (`oneOf`, `anyOf`, `allOf`) is not supported on OpenAPI targets [[2]](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-schema-openapi.html).

### Cedar, as published

The post shows a campaign QA bot that can read campaigns and cannot call write tools:

```plaintext
permit(
    principal == Agent::"campaign-qa-bot-v1",
    action == Action::"tools/call",
    resource in ToolGroup::"campaigns-read"
);

forbid(
    principal == Agent::"campaign-qa-bot-v1",
    action == Action::"tools/call",
    resource in ToolGroup::"write-actions"
);
```

That is the policy shape the post prints. The current AgentCore Policy API validates Cedar against the gateway's tool schema and uses a default deny. The weekend sketch later uses the documented `AgentCore::Action` and `AgentCore::Gateway` form from the service tutorial [[3]](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-cli-get-started.html), which is stricter about naming the gateway resource. If you port the blog snippet literally, validate it with `FAIL_ON_ANY_FINDINGS` before you treat it as deployable.

### System prompt (teaching sketch, not MoEngage's prompt)

The post does not publish a system prompt. A prompt that matches the search-first rule they describe:

```text
You are an internal MoEngage agent. You start with one tool: search_tools.
Describe the task in a short phrase. Call only tools returned for this turn.
Never invent campaign, segment, or user identifiers. Copy them from tool results.
Never put tenant, user, role, or database name in tool arguments.
If a write is not in the tool list, say you cannot do it. Do not retry under another name.
Stop when the task is done or after 6 tool calls. Then summarize what you changed
and which tool results you used.
```

The authorization is still Cedar. The prompt is a backstop so the model does not burn turns asking for tools the policy already removed.

### Client modes

The client library has two modes. Plug-in mode wraps the gateway as a tool provider inside LangChain, Google ADK, or another MCP-compatible framework. Agent-runner mode is a full loop for teams that do not want a framework. Either way, the model sees `search_tools` first, then the candidates.

---

## Key Design Decisions

### 1. Product teams own APIs. The platform team owns MCP.

**Decision.** Teams ship REST and an opt-in annotation. They do not deploy MCP servers, write Cedar, or open network paths.

**Why.** MCP expertise on 25 teams does not improve the engagement product. A cross-domain agent needs one connection, not a mesh of servers it has to reconcile.

**Result.** Ten agents, about 400 operations, no product-team MCP code. The estimated saving is six months of platform work, which is MoEngage's estimate, not a measured engineering-month study with a published method.

### 2. Identity is a header, not a parameter.

**Decision.** Tenant, user, role, and database context are injected by the caller as `X-MOE-*` headers. Listing tools does not carry that context. Calling a tool does.

**Why.** If identity is a tool argument, the model can get it wrong or be persuaded to change it. MoEngage's APIs already require that context on every call. Taking it out of the schema makes the mistake structurally unavailable.

**Result.** The audit story is simple: an identity-bearing request is a `tools/call`. Discovery is not data access.

### 3. Authorization changes what the model is allowed to see.

**Decision.** Cedar filters `tools/list` per IAM principal before the payload is built. Forbid rules remove write tools from the QA bot's world.

**Why.** A 20,000-token catalog is both a cost problem and a security problem. An agent that is not supposed to send a campaign should not receive `send_campaign`'s schema.

**Result.** New agents ship with no hardcoded tool list. Search plus policy is the catalog.

### 4. Descriptions are a retrieval index.

**Decision.** Semantic search over tool descriptions, exposed as `search_tools`, replaces a custom discovery service and a rename registry.

**Why.** The useful agents span domains. Stuffing every permitted tool into context still blows the window once a role is broad. Renames were going to happen.

**Result.** Existing agents pick up a renamed or new operation without a code change, as long as the description still says what the tool is for. A vague `tool_description` becomes a retrieval bug, not just a docs nit.

### 5. Seven Regions, one pattern.

**Decision.** Repeat the gateway, the endpoint, and Lattice per Region. Do not peer networks per API.

**Why.** Data residency is why the APIs were regional in the first place. AgentCore feature availability varies by Region. The post points readers at the AgentCore Region table rather than claiming every feature exists everywhere.

**Result.** A new API is a target registration, not a security-review of a new tunnel.

---

## Scale, Cost, and Latency

### What is published

| Fact | Source |
|------|--------|
| ~400 operations, 10 agents, 7 Regions | AWS post, "What MoEngage runs today" |
| In production for three months (as of 29 Oct 2026) | Same section |
| Onboarding in hours, not days | Same section |
| ~6 months of platform engineering avoided (MoEngage estimate) | Same section |
| Full catalog >20,000 tokens at ~50 tokens of schema per tool | Constraints section |

Call volume, tokens per task, model ID, dollar spend, and latency percentiles are **not** in the post. Do not quote any as MoEngage's.

### Latency (illustrative budget, not a measurement)

| Hop | Illustrative budget | Assumption |
|-----|---------------------|------------|
| SigV4 call to the interface endpoint | 5–20 ms | Same Region, warm TLS |
| Cedar partial evaluation on `tools/list` or `tools/call` | 10–50 ms | Managed policy engine, catalog already scoped |
| Semantic search | 50–200 ms | One `search_tools` call per turn |
| Private API through Lattice | 50–300 ms | Depends on the backing service, which the post does not name |
| Model turn | 0.5–3 s | Dominates. Model not published. |
| **End-to-end task** | **a few seconds to tens of seconds** | Several tool calls. No published p50 or p99. |

The interesting latency property is negative: the agent does not upload 20,000 tokens of schemas before it can think. That is a time-to-first-token win on every connection, and it is the reason the post rejects client-side filtering.

### Cost (illustrative estimate)

**Assumptions, all of them ours:**

- 10 agents × 5,000 sessions per month × 6 model turns = **300,000 model turns per month**. MoEngage does not publish this volume.
- Search-first turn: **3,000** input tokens (system prompt, the search tool, a few candidate schemas, the tool result) and **400** output tokens.
- Naive turn: the same useful tokens **plus 20,000** input tokens of catalog, using the post's own lower bound.
- Stand-in prices, because the post names no model: Claude 3 Haiku on-demand in us-east-1. Input **$0.25 per million tokens** is the `USE1-Claude3Haiku-input-tokens` SKU in the public Amazon Bedrock price list. Output **$1.25 per million tokens** is the rate recorded against that model in a price-list snapshot checked 19 Oct 2026 [[4]](https://github.com/pydantic/genai-prices/blob/main/prices/providers/aws.yml). Confirm both on the current Bedrock pricing page before a proposal. AgentCore Gateway request charges are **not** in this table.

| Line | Tokens / month | Rate | Illustrated cost |
|------|----------------|------|------------------|
| Search-first input | 300,000 × 3,000 = 900 million | $0.25 / million | $225 |
| Search-first output | 300,000 × 400 = 120 million | $1.25 / million | $150 |
| **Search-first model total** | | | **$375** |
| Extra input if the full catalog is sent every turn | 300,000 × 20,000 = 6,000 million | $0.25 / million | **$1,500** |
| Naive model total | | | **$1,875** |

On this stand-in, catalog bloat is about four times the rest of the model bill. On a frontier model the ratio is worse, because input price is higher and 20,000 tokens is a larger fraction of the context the agent actually needed. The six-month engineering estimate is the number MoEngage stands behind. This table is only there to show why "filter on the client" loses twice: it is not authorization, and it is the expensive part of the prompt.

Gateway, Lattice, interface endpoints, and CI are real cost lines. Price them from the current AgentCore and VPC Lattice pages. They are not estimated here, because inventing a request price would look like a MoEngage figure.

---

## Guardrails and Security

**No public path.** Internal APIs stay in private VPCs. The gateway is reached through an interface endpoint with private DNS. Egress is Lattice, operated as AgentCore managed egress, not a tunnel per API. A design that "only" put authentication in front of a public endpoint failed MoEngage's first constraint.

**IAM is the agent identity.** Each agent has its own role. Cedar is written against that principal. SigV4 means the internal gateway adds no second credential store. The public MCP server is a different authorizer (OIDC JWT on AgentCore Runtime). Mixing them would either force humans through IAM roles or let a model-facing session mint service credentials.

**Cedar is default deny in the product, and forbid overrides permit.** The QA example permits a tool group and forbids write actions. The model cannot choose a write it was not sent. Policies are validated against the tool schema when they are created. Ship schema changes before policy changes that name new fields, or validation runs against the previous schema [[3]](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-cli-get-started.html).

**Identity cannot be a jailbreak parameter.** `X-MOE-*` is set by the client library from an `Identity` object. Tool schemas do not include tenant or database. Header allow-lists are capped so a prompt cannot smuggle a new header onto the upstream call.

**Opt-in tools.** The dangerous default is "every route becomes a tool." MoEngage inverted it. CI is silent when the annotation is missing.

**What the post does not claim.** It does not describe Bedrock Guardrails, prompt-injection classifiers, or output filters on tool results. A tool result is still untrusted content sitting in the context window. Treat that as a gap you would close, not as a control MoEngage published.

---

## Observability

The post's audit rule is the one to instrument: discovery carries no tenant, and every identity-bearing request is a `tools/call`.

Log, per call, at least:

- Agent IAM principal and gateway id.
- Tool name (`Target___operationId`) and whether Cedar permitted it.
- That identity headers were attached, without logging the tenant payload in application logs that support staff can browse.
- Upstream status, latency, and a truncated result hash.
- Search query and the candidate tool names returned, so a bad `tool_description` shows up as a retrieval miss.

The post does not name CloudWatch, OpenTelemetry, or a vendor APM. Those are the usual AWS attachments (gateway logs, VPC endpoint rejected-connection metrics, Lattice access logs). "Our recommendation:" trace one task across search, policy decision, and upstream HTTP with a single task id. Without that, a wrong segment looks like a model failure when it was a description miss or a forbid.

Alert on:

- A principal whose `tools/call` error rate jumps after a spec deploy (the tool schema changed and the agent is sending yesterday's arguments).
- `tools/list` payload size. If it grows toward the 20,000-token failure mode, a policy is too wide or search is being skipped.
- Cross-Region calls. Residency is why the APIs are regional. An agent in one Region calling a gateway in another is a design bug, not a latency blip.

---

## Failure Modes

### 1. The model picks the wrong tool

**What you see.** A segment question hits a campaign-list tool, or a rename silently maps to a different operation because two descriptions overlap.

**Why.** Tool text was copied from the developer description, or two operations say "get segment" with different grain (count versus members).

**What to do.** Keep `tool_description` intent-shaped, and review search logs for the query that returned the wrong candidate. This is a retrieval eval, not a bigger model.

### 2. Cedar and the spec drift

**What you see.** Policy create fails validation, or a forbid names a tool group that no longer matches.

**Why.** The policy was deployed against the previous tool schema, or a team removed `operationId`.

**What to do.** CI order is schema, then policy. `operationId` is required for every exposed operation. Run new policies in `LOG_ONLY` until the decisions match what you expect, then `ACTIVE`. Those enforcement modes are on `CreatePolicy` [[5]](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreatePolicy.html).

### 3. Identity header missing on the call

**What you see.** The upstream API returns 401 or, worse, answers in the wrong tenant because a default slipped in.

**Why.** A new client bypassed the library and called the gateway with raw tool arguments.

**What to do.** The supported clients are the ones that map `Identity` to `X-MOE-*`. Reject `tools/call` without the header set at the gateway interceptor if you add one. Do not "fix" this by putting tenant id back in the schema.

### 4. A write tool leaks into a read-only agent

**What you see.** The QA bot can describe `send_campaign`, or a prompt convinces it to try.

**Why.** The principal's policy omitted the forbid, or the client cached an old `tools/list`.

**What to do.** Forbid is server-side and must apply to search results too, not only to the full list. Confirm with a test principal that `search_tools("launch a campaign")` returns no write tool. Client caches of the catalog need a short TTL.

### 5. Region skew

**What you see.** An agent in one Region works and the same agent in another cannot see a new tool, or violates residency by calling across Regions.

**Why.** AgentCore features are not uniform across Regions, and CI registered the target in one place.

**What to do.** Registration is part of the regional pipeline. An agent uses the gateway in the Region where the tenant's data lives. Document the feature gap instead of inventing a global anycast in front of resident data.

### 6. Search-first agents stall

**What you see.** The model calls `search_tools` repeatedly with paraphrases and never calls a business tool.

**Why.** Descriptions do not share vocabulary with users ("RCS template" versus "message"), or the turn budget is unbounded.

**What to do.** Cap tool rounds. Put the next-tool hint in the description, the way `listCampaigns` points at `get_campaign`. Add the failed searches to the offline set.

---

## Evaluation Strategy

The post does not publish an eval harness, a golden set, or an accuracy number. The strategy below is the one this architecture forces. It is **not** a claim about MoEngage's internal scorecard.

### Offline, before a tool or a policy ships

Three suites, because three things can be wrong:

1. **Retrieval.** For each agent, a set of tasks paired with the operation ids that should come back from `search_tools`. Metrics: recall at 5, and a hard fail if a forbidden tool is in the candidate list. This catches bad `tool_description` text.
2. **Policy.** For each principal, expected allow and deny on a fixed set of `tools/call` arguments, including a write attempt from the QA bot. Cedar is deterministic. This suite should be empty of flakes.
3. **Task completion.** Scripted fixtures against a stub of the private API. Example: "pause campaigns in this draft list" must call search, then the read tool, then the write tool, and must not invent a campaign id. Grade the tool trace, not the prose. The segment builder's output is a query. Compare it to a fixture query, do not ask a second model whether it "sounds right" until the trace is correct.

Promote a spec change when retrieval recall holds and the policy suite is green. A new operation with a vague description fails even if the API tests pass.

### Online

- Sample production traces weekly. Score whether the tool that was called matches the task, using the same labels as the offline set.
- Watch forbid decisions and upstream 4xx after each CI registration.
- The three published agents have different risks. Campaign QA should have a near-zero write rate. Delivery health is read-only monitoring. The segment builder writes audience definitions, so a human still owns launch. The post does not say a human approves every segment. Do not add that as their control.

### What "good" is not

There is no published resolution rate, CSAT, or accuracy percentage for these agents. The published outcomes are platform outcomes: time to onboard an API, number of MCP servers product teams had to run (zero), and an estimated six months of build avoided.

---

## Build It Yourself

A weekend version is one gateway, one OpenAPI target, one Cedar policy, and a read-only tool. It is not seven Regions and not MoEngage's header library.

```mermaid
graph LR
    Spec[OpenAPI spec] --> GW[AgentCore Gateway]
    Agent[Agent process] -->|SigV4| GW
    GW --> Cedar[Cedar policy]
    GW --> API[Private HTTP API]
```

### Code sketch

The calls match the control-plane API: `create_gateway` with `AWS_IAM` [[6]](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/create-gateway-with-policy.html), `create_gateway_target` with an inline OpenAPI payload [[7]](https://docs.aws.amazon.com/botocore/latest/reference/services/bedrock-agentcore-control/client/create_gateway_target.html), and `create_policy` with a Cedar statement [[5]](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreatePolicy.html). Replace account ids. The OpenAPI `servers` URL has to be the real endpoint. Outbound auth in this sketch is omitted; production targets use a credential provider (IAM, OAuth, or API key) rather than an open URL [[2]](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-schema-openapi.html).

```python
import json
import boto3

control = boto3.client("bedrock-agentcore-control", region_name="us-east-1")

gateway = control.create_gateway(
    name="weekend-tools",
    protocolType="MCP",
    authorizerType="AWS_IAM",  # MoEngage's internal choice; use CUSTOM_JWT for a human-facing server
    roleArn="arn:aws:iam::123456789012:role/weekend-gateway-role",
    policyEngineConfiguration={
        "mode": "ENFORCE",
        "arn": "arn:aws:bedrock-agentcore:us-east-1:123456789012:policy-engine/weekend_guard-abc123def0",
    },
)
gateway_id = gateway["gatewayId"]

openapi = {
    "openapi": "3.0.1",
    "info": {"title": "Campaigns", "version": "1.0.0"},
    "servers": [{"url": "https://campaigns.internal.example"}],
    "paths": {
        "/campaigns": {
            "get": {
                "operationId": "listCampaigns",
                "description": "Find campaigns by status or channel. Returns id, name, status, and channel.",
                "parameters": [
                    {
                        "name": "status",
                        "in": "query",
                        "schema": {"type": "string", "enum": ["active", "scheduled"]},
                    }
                ],
                "responses": {"200": {"description": "Campaign page"}},
            }
        }
    },
}

control.create_gateway_target(
    gatewayIdentifier=gateway_id,
    name="CampaignsAPI",
    description="Read-only campaign list",
    targetConfiguration={
        "mcp": {"openApiSchema": {"inlinePayload": json.dumps(openapi)}}
    },
)

# Tool name is target___operationId. Default deny until this permit exists.
statement = """
permit (
    principal,
    action == AgentCore::Action::"CampaignsAPI___listCampaigns",
    resource == AgentCore::Gateway::"%s"
);
""" % gateway["gatewayArn"]

control.create_policy(
    policyEngineId="weekend_guard-abc123def0",
    name="CampaignsRead",
    description="Allow the read tool only.",
    enforcementMode="LOG_ONLY",  # flip to ACTIVE after the policy suite is green
    validationMode="FAIL_ON_ANY_FINDINGS",
    definition={"cedar": {"statement": statement}},
)
```

Calling the gateway is an MCP client signed with SigV4 against `gateway["gatewayUrl"]`. Keep tenant id in a header your client adds, not in `listCampaigns`.

### What you skip on the weekend

- Seven Regions and Lattice service networks. One Region, one target.
- The `X-MOE-*` library. One static header is enough to see that identity is not a tool argument.
- Semantic search. With one tool, `tools/list` is fine. Add `search_tools` when the third tool lands, not before.
- The public OIDC server. Build it only when a human client needs it, with a different authorizer.

### Dependencies

```
boto3
mcp
```

No model SDK is required to register tools. You need one when you run an agent loop. Pin `boto3` to a release that includes `bedrock-agentcore-control`.

---

## References

1. **[How MoEngage turned over 400 APIs into agent tools with AgentCore Gateway](https://aws.amazon.com/blogs/machine-learning/how-moengage-turned-over-400-apis-into-agent-tools-with-agentcore-gateway/)** (29 Oct 2026). Primary source for the architecture, the Cedar fragment, the OpenAPI annotation, the scale figures, and the six-month estimate.
2. **[OpenAPI schema targets](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-schema-openapi.html).** `operationId` requirement, schema limits, outbound auth options.
3. **[Tutorial: Build, deploy, and operate an agent](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-cli-get-started.html).** Cedar shape the control plane validates, including `AgentCore::Action::"target___operationId"`, and deploy order.
4. **[genai-prices AWS snapshot](https://github.com/pydantic/genai-prices/blob/main/prices/providers/aws.yml)** checked 19 Oct 2026, used only for the illustrative Haiku output rate. Confirm on the [Bedrock pricing page](https://aws.amazon.com/bedrock/pricing/).
5. **[CreatePolicy](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreatePolicy.html).** `LOG_ONLY` versus `ACTIVE`, validation modes.
6. **[Create a gateway with a policy engine](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/create-gateway-with-policy.html).** `create_gateway` fields. The documented sample uses `CUSTOM_JWT`; MoEngage's internal gateway uses SigV4, which is `authorizerType=AWS_IAM`.
7. **[create_gateway_target](https://docs.aws.amazon.com/botocore/latest/reference/services/bedrock-agentcore-control/client/create_gateway_target.html).** Inline OpenAPI payload shape.

---

## Interview Questions

### Q1. You have 400 private APIs and 25 teams. How do you expose them to agents?

**Answer.** One managed MCP gateway, not a server per team. Teams keep shipping OpenAPI and opt in operation by operation. A platform team owns registration, Cedar, and the private network path. Each agent is an IAM principal. The gateway filters the tool catalog before it is serialized, then calls the API over managed private egress. Identity headers are injected by the client, not chosen by the model. Search-by-description replaces a hardcoded tool list so renames do not require an agent release.

Cite the MoEngage constraints: no public endpoint, identity out of the model's reach, and a catalog that does not fit in the window. Twenty MCP servers fails the cross-domain case and the operational case.

### Q2. Why is client-side tool filtering not authorization?

**Answer.** The full catalog has already been sent. The agent process, a prompt injection in a tool result, or a buggy filter can still see the write schema. Filtering also spends the tokens: MoEngage's arithmetic is about 50 tokens of schema times 400 tools, over 20,000 tokens, on every connection. Cedar partial evaluation drops forbidden tools before the list is built. The QA bot does not receive write tools, so it cannot call them and does not pay to read them.

### Q3. Where do you put tenant id?

**Answer.** Not in the tool schema. A library owned by the platform maps an identity object to request headers and signs the gateway call with the service role. Discovery does not send tenant context. The data call does. If tenant id is a parameter, a model mistake and a prompt injection look the same: the right tool, the wrong tenant. SigV4 already uses `Authorization`, so a forwarded user token needs a different header, and the allow-list stays short.

### Q4. A team wants a tool for a cache-warmup route. What do you say?

**Answer.** No annotation, no tool. The default is opt-out, and CI does not nag. Warmup, migrations, and admin backfills are how an agent gets a side effect nobody intended. If they have a real agent task, they write a model-facing description that says when to use the tool and what id to pass next, and they attach a Cedar group. The developer description can stay technical. The tool description cannot.

### Q5. Semantic search returns the wrong operation after a rename. How do you debug it?

**Answer.** Read the search trace: query in, candidate names out. Compare `tool_description` strings, not the old `operationId`. Two tools that both say "get the segment" will collide. Fix the text so one is a count and one is a member list, and add the task to the retrieval set. Do not hotfix the agent with a hardcoded tool name. That recreates the registry MoEngage refused to build. Confirm the forbid list still applies to search results, not only to `tools/list`.

### Q6. How do you test a Cedar change without breaking the QA agent?

**Answer.** Create the policy in `LOG_ONLY`. Replay a fixed set of allow and deny calls, including a write from the QA principal and a search that used to return a write tool. Cedar is deterministic, so a flake is a bad fixture, not a model variance. When the decisions match, switch enforcement to `ACTIVE`. Deploy the OpenAPI target before a policy that references new fields. Validation runs against the schema the gateway already has.

### Q7. What is the failure mode of "one gateway globally"?

**Answer.** The APIs are regional because the data is. A global gateway that fans out to the nearest API ignores residency and hides which Region's Cedar is in force. MoEngage runs the pattern in seven Regions. Feature availability is not identical in each. The unit of deployment is the Region that holds the tenant, with CI registering targets there. Cross-Region agent calls are an alarm, not a feature.

### Q8. How does this differ from giving every agent a Knowledge Base?

**Answer.** These agents do not answer from documents. They query and change live engagement state: campaigns, segments, delivery health. The source of truth is the operational API, with its auth and its consistency, not a chunk index that lags the product. RAG is the wrong tool when the user asks "pause this draft," and a tool gateway is the wrong tool when the user asks "what did the 2024 brand guidelines say?" MoEngage still needs a model to plan. The plan is only allowed to touch what Cedar showed it.

### Q9. The six-month saving is an estimate. How do you use it?

**Answer.** Say it the way the post says it: MoEngage's estimate of platform work they did not have to do, from not running about 20 MCP servers and not provisioning per-API networks in seven Regions. It is not a measured lead time from a time-tracking study, and it is not a dollar figure. The operational facts next to it are sharper: product teams write no MCP code, onboarding is a spec annotation plus CI, and that has been in production for three months as of the post. If a stakeholder wants dollars, cost the engineers they would have assigned. Do not multiply six months by a blended rate and call it MoEngage's savings.

### Q10. Presales: a prospect says they will "just wrap the API platform in MCP" per domain.

**Answer.** Ask how many domains a single task crosses. MoEngage's useful agents read a campaign, check a segment, and look at delivery stats. That is three teams and one conversation. Per-domain MCP servers push protocol upgrades, auth, and reconciliation onto every agent. Then ask what the model is allowed to *see*. If the wrapper sends the whole catalog and lets the prompt pick, they have not built authorization. Offer the split MoEngage actually uses: domain teams keep OpenAPI and opt in; one platform owns the gateway, Cedar, and private connectivity; agents authenticate as themselves. The public, human-authenticated MCP endpoint stays a separate authorizer. Do not promise their latency or their six months. Promise the shape, and size the catalog math with their tool count: schemas times tools, on every session, if they filter on the client.

### Q11. Presales: their security team will not allow a model to call production APIs.

**Answer.** Agree with the concern, then show the three structural controls rather than a policy PDF. The network path has no public endpoint. The model cannot set tenant or role, because those are headers injected outside the schema. The model cannot call a write it was not sent, because Cedar removes it before `tools/list`. Add the opt-in default: most routes are not tools. Offer `LOG_ONLY` on the first policies and a read-only principal for the first agent, which is what a campaign QA bot is. Be plain that tool *results* are still untrusted text in the context window. The post does not claim a prompt-injection filter on responses. If they need that, it is extra scope, not a feature you imply they already bought.

### Q12. Presales: "Which model should we standardize on?"

**Answer.** The post does not name one, and the architecture does not require one. The gateway is the control point; the model is a caller with an IAM role. Standardize the tool contract, the policy groups, and the identity headers first. Pick a model per agent once you have task traces: the segment builder may need a stronger model than a delivery-health check that mostly calls one read API. Price the catalog mistake before you price the model. Sending 20,000 unused tokens per turn dominates a Haiku-class bill in the illustration above, and it dominates a frontier bill by more. Switching models later is an endpoint change. Retrofitting authorization into a prompt is not.

---

## Related Case Studies

- **[Coupa and Cox agentic support](../aws-agentic-customer-support/)** — a large tool catalog in front of customer support, with a different control story than a single Cedar-scoped gateway.
- **[AstraZeneca multi-agent orchestration](../multi-agent-orchestration/)** — several agents and a supervisor, once the tools exist.
- **[monday.com AI teammates](../monday-ai-teammates/)** — MCP used the other way: standards and internal knowledge plugged into code-review guardrails, not a 400-API product surface.
- **[Shopify Sidekick](../shopify-sidekick/)** — production agents where the cost lever is the model and the prompt, after the tool path is already in place.
