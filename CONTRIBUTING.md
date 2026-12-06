# Contributing to Production AI Case Studies

Thank you for your interest in contributing! This repository is a technical portfolio and interview-prep resource for production AI systems.

## What We're Looking For

### New Case Studies
- **Production systems only** – no proofs-of-concept or research prototypes
- **Publicly documented** – AWS blogs, company engineering blogs, conference talks, or published case studies
- **Cited metrics** – real scale/cost/latency numbers with sources
- **Architecture depth** – system diagrams, design decisions, failure modes, and evaluation strategies
- **AWS relevance** – how the system uses AWS services, or how you'd build it on AWS

### Updates to Existing Case Studies
- **New metrics** – updated scale/performance numbers from recent blog posts or talks
- **Architecture evolution** – how the system has changed since the original case study
- **Additional references** – new talks, blog posts, or reference architectures
- **Corrections** – technical inaccuracies, outdated service names, or broken links

### Interview Questions
- **Real interview questions** – from your own loops or credible reports
- **Strong answers** – not just correct, but showing tradeoff thinking and citation of patterns from the case studies
- **Senior+ level** – appropriate for Senior Engineer, Staff Engineer, or Architect roles

## How to Contribute

### 1. Open an Issue First
Before writing a new case study or making significant changes, open an issue describing what you want to add. This helps avoid duplicate work and ensures the content fits the repository's scope.

### 2. Follow the Case Study Template
Every case study should include:
- **Overview**: problem, scale, cited metrics
- **Architecture**: Mermaid diagram, data flow, components
- **AWS Services**: what they used (or what you'd use), with tradeoffs
- **Key Design Decisions**: why X over Y, with justification
- **Scale, Cost, Latency**: throughput, cost breakdown, latency profile
- **Failure Modes & Guardrails**: what can go wrong, how they handle it
- **Evaluation Strategy**: offline/online evals, monitoring
- **Build It Yourself**: minimal code sketch
- **References**: in watch-and-read order
- **Interview Questions**: 5–8 questions with strong answers

See any existing case study for the full template.

### 3. Cite Everything
- Every metric, quote, or architectural detail must cite a public source
- Use inline links: `[Source text](https://url)`
- Preference order: official AWS case study > AWS blog > company engineering blog > conference talk > third-party writeup
- If you infer something (e.g., "This likely uses DynamoDB for..."), label it clearly: **"Our design assumption:"**

### 4. Mermaid Diagrams
- Use Mermaid for all architecture diagrams
- Keep diagrams simple and readable
- Label data flows clearly
- Test rendering locally or in GitHub before submitting

### 5. Code Sketches
- **Minimal** – show the key pattern, not production boilerplate
- **Runnable** – should work with standard AWS SDK + dependencies
- **Commented** – explain non-obvious design choices
- Python preferred, but other languages OK if that's what the case study used

### 6. Interview Questions
- Write questions as the interviewer would ask them
- Provide answers that:
  - Start with high-level architecture
  - Discuss tradeoffs (cost, latency, accuracy, complexity)
  - Cite patterns from this repository's case studies
  - Show awareness of scale considerations (what changes at 10x, 100x)

## Commit Guidelines

- **Descriptive commits**: "Add Shopify Sidekick case study" not "Update files"
- **One logical change per commit**: don't mix new case studies with typo fixes
- **Test links and diagrams**: ensure all references resolve and Mermaid renders

## Review Process

1. **Issue discussion**: maintainers review scope and fit
2. **PR submission**: include issue number in PR description
3. **Technical review**: verify citations, architecture accuracy, AWS service mapping
4. **Editorial review**: clarity, consistency with other case studies
5. **Merge**: once approved, your case study goes live!

## Style Guide

### Writing Tone
- **Technical and precise** – this is a portfolio for senior roles
- **No marketing speak** – "achieved 52% resolution rate" not "revolutionized customer service"
- **Cite, don't claim** – attribute all metrics and architectural details to sources

### Formatting
- **Headings**: Title case for main sections, Sentence case for subsections
- **Code**: Use triple backticks with language identifier (```python, ```yaml, ```bash)
- **Commands**: Inline code for service names (`Amazon Bedrock`, `DynamoDB`)
- **Emphasis**: Use **bold** for key terms, *italics* sparingly

### AWS Service Names
Use official AWS service names:
- ✅ Amazon Bedrock, Amazon S3, AWS Lambda
- ❌ Bedrock service, S3 bucket, Lambda function (when referring to the service itself)

### Metrics
- Always include units: "35M pages/year" not "35M pages"
- Use consistent precision: "52%" not "52.3789%"
- Round appropriately for scale: "200M+ subscribers" not "238,432,109 subscribers"

## Questions?

Open an issue with the `question` label, or reach out on [LinkedIn](https://www.linkedin.com/in/hussain-sehorewala/).

## Code of Conduct

- Be respectful and professional
- Focus on technical accuracy
- Provide constructive feedback
- Respect intellectual property (cite everything, don't share proprietary info)

Thank you for helping build a valuable resource for the AI/ML community!
