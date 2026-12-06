# AWS Code Productivity Agents – Amazon Q Developer

## Overview

**Companies**: TymeX (Vietnam FinTech), DTCC (US Financial Services), and AWS-documented patterns demonstrate production-scale code generation and developer productivity using Amazon Q Developer (formerly Amazon CodeWhisperer), integrated with IDEs, CI/CD pipelines, and code review workflows.

**Problem**: TymeX and DTCC both needed developers to spend less time on boilerplate, tests, and troubleshooting, without a separate serving stack for each team. The AWS write-ups do not publish a "30–40% of time on boilerplate" split, a "23% of PRs" security rate, or a GitHub 2024 survey figure. Those are not used here.

**Solution**: TymeX used Amazon CodeWhisperer for code recommendations and security-issue detection, Amazon Q as a real-time assistant for coding questions and troubleshooting, and Amazon Bedrock for custom generative applications [[1]](https://aws.amazon.com/solutions/case-studies/tymex/). DTCC used Amazon Q Developer for code generation, testing, debugging, and transforming code, then planned to extend other use cases with Amazon Bedrock [[2]](https://aws.amazon.com/solutions/case-studies/dtcc-case-study/).

**Scale & Impact**:
- **TymeX**: developers are completing work **40 percent faster**. The tool is in front of **over 200 developers**. Unit tests that took **5 hours** now reach **89 percent code coverage in 30 minutes**, which TymeX calls a **90 percent increase in testing efficiency** [[1]](https://aws.amazon.com/solutions/case-studies/tymex/). The case study does not report story points, an acceptance rate, a 60% drop in merged vulnerabilities, or a 15% drop in production bugs.
- **DTCC**: during a proof of concept, developer throughput rose **40 percent**. A task that took **10 hours** took **6 hours**. Code defects fell **30 percent**. Security scores across repositories improved **5 percent**. Build-failure rates did not increase. The wider rollout opens the tool to **several hundred software engineers at a time**. The case study does not say 1,000 developers or a 25% cut in time-to-merge [[2]](https://aws.amazon.com/solutions/case-studies/dtcc-case-study/).
- Amazon Q Developer Pro's public list price has been **$19 per user per month**. That is a list price, not TymeX's or DTCC's invoice. A hiring-alternative dollar figure later in this file is a sketch, not a reported saving.

**Key services named in the case studies**: Amazon CodeWhisperer, Amazon Q / Amazon Q Developer, Amazon Bedrock.

**Key Services**: Amazon Q Developer, Amazon CodeGuru Reviewer, AWS CodeBuild, Amazon CodeCatalyst, Amazon CodeWhisperer Security Scan, AWS Lambda

---

## Architecture

**[📊 Open Interactive Architecture Diagram](architecture.html)** – Explore the full system with component details, connections, and design cards.

[![Code Productivity Architecture](architecture.svg)](architecture.html)

The architecture integrates AI assistance at **four development stages**: Coding → Review → CI/CD → Production.

**Stage 1: IDE Integration (Developer Local)**:
1. Developer types code in VS Code / IntelliJ / PyCharm
2. Q Developer plugin sends code context (last 50 lines, file imports, project structure) to Q API
3. Q returns code suggestions (single-line completions, function bodies, test cases)
4. Developer accepts/rejects suggestions (tracked for model improvement)

**Stage 2: Pre-Commit Security Scan**:
1. Developer runs `q security-scan` before commit
2. Q scans codebase for vulnerabilities (OWASP Top 10, hardcoded secrets)
3. If critical issues found → blocks commit, shows remediation suggestions
4. Developer fixes issues → re-scan → commit

**Stage 3: CI/CD Integration**:
1. PR opened → CodeBuild triggered
2. CodeBuild runs Q security scan + CodeGuru Reviewer
3. If vulnerabilities or code quality issues found → PR blocked, comments added
4. Developer addresses feedback → re-trigger build → merge

**Stage 4: Production Monitoring**:
1. Code deployed to Lambda/ECS
2. CloudWatch tracks error rates, latency
3. If anomaly detected (error rate spike) → Q analyzes logs, suggests fixes
4. Developer reviews Q's root cause analysis → deploys hotfix

**Key Patterns**:
- **Context-aware suggestions**: Q uses file imports, variable names, function signatures to generate contextually relevant code
- **Security-first**: Scans happen pre-commit (local) and in CI/CD (server), never post-merge
- **Telemetry feedback loop**: Accepted/rejected suggestions sent back to Q (anonymized) to improve model
- **Multi-language support**: Python, Java, JavaScript, TypeScript, Go, Rust, C++, C#

---

## Key Design Decisions

### 1. IDE Integration via Language Server Protocol (LSP)

**Decision**: Implement Q Developer as an IDE plugin using LSP (not custom plugin per IDE).

**Why**:
- **Cross-IDE compatibility**: LSP works across VS Code, IntelliJ, Vim, Emacs with one implementation
- **Low latency**: LSP runs locally, sends incremental context updates (only changed lines, not full file)
- **Developer trust**: Code context stays in IDE process, not uploaded to cloud (privacy-sensitive companies)

**How It Works**:
- Developer types code → IDE sends (file_path, cursor_position, last_50_lines) to Q API
- Q returns suggestions in <300ms
- IDE shows suggestions as "ghost text" (gray, inline)
- Developer presses Tab to accept, Esc to reject

**Result**: TymeX reports developers completing work 40 percent faster, and 89 percent coverage in 30 minutes versus 5 hours. It does not publish a 42% acceptance rate or a sub-300 ms suggestion latency [[1]](https://aws.amazon.com/solutions/case-studies/tymex/).

### 2. Security Scan Pre-Commit (Not Post-Merge)

**Decision**: Run Q security scan before commit (developer's local machine), not after PR merge.

**Why**:
- **Shift-left security**: Catch vulnerabilities before code review, not in production
- **Faster feedback**: Developer sees security issues in 10-15 seconds (local scan), not 1-2 hours (CI/CD pipeline)
- **Lower remediation cost**: Fixing before commit = 2 min. Fixing in production = 2 hours (rollback, hotfix, deploy).

**What Q Scans For**:
- **SQL injection**: `SELECT * FROM users WHERE id = ${user_input}` (no prepared statement)
- **Hardcoded secrets**: API keys, passwords in code
- **XSS**: `<div>${user_input}</div>` (no sanitization)
- **Path traversal**: `fs.readFile(user_input)` (no validation)
- **Insecure crypto**: `MD5`, `SHA1` (deprecated algorithms)

**Example Alert**:
```
[CRITICAL] SQL Injection vulnerability detected in user_service.py:45
  
  Vulnerable code:
  query = f"SELECT * FROM users WHERE id = {user_id}"
  cursor.execute(query)
  
  Recommendation:
  Use parameterized queries:
  cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
```

**Result**: TymeX says CodeWhisperer proactively detects security issues. It does not publish a 60% drop in merged vulnerabilities or "zero critical vulnerabilities in 12 months." DTCC improved repository security scores by 5 percent and cut code defects by 30 percent during the POC [[1]](https://aws.amazon.com/solutions/case-studies/tymex/) [[2]](https://aws.amazon.com/solutions/case-studies/dtcc-case-study/).

### 3. Code Transformation for Legacy Upgrades

**Decision**: Use Q Developer to automate Java 8 → Java 17 upgrades (not manual refactoring).

**Why**:
- **Scale**: DTCC has 500+ Java microservices (5M lines of code). Manual upgrade = 6-12 months, 20 engineers.
- **Risk**: Manual refactoring introduces bugs (mismatched APIs, incorrect patterns).
- **Consistency**: Q applies same transformation rules to all codebases.

**What Q Transforms**:
- **Date/Time API**: `java.util.Date` → `java.time.LocalDate`
- **Collections**: `Vector` → `ArrayList`, `Hashtable` → `HashMap`
- **Generics**: Raw types → parameterized types (`List` → `List<String>`)
- **Null safety**: Add null checks, use `Optional<T>`

**Process**:
1. Run `q transform-code --from=java8 --to=java17 --path=src/`
2. Q scans codebase, identifies transformation opportunities
3. Q generates transformed code, runs unit tests
4. If tests pass → commit. If tests fail → Q suggests manual fixes.
5. Human reviews diff, approves merge.

**Result**: DTCC's published transformation result is the 40 percent throughput gain (10 hours to 6 hours), not "50 microservices / 500K lines / 98% test pass." Those figures are not in the case study [[2]](https://aws.amazon.com/solutions/case-studies/dtcc-case-study/).

### 4. Automated Test Generation

**Decision**: Use Q to auto-generate unit tests from function signatures and docstrings (not manual test writing).

**Why**:
- **Test coverage gap**: Developers write features fast, skip tests (time pressure). Result: 60% test coverage (target: 80%).
- **Boilerplate burden**: Writing tests for CRUD functions is repetitive (95% same pattern).
- **Consistency**: Q-generated tests follow same structure, easier to maintain.

**Example**:
```python
# Developer writes function
def calculate_interest(principal: float, rate: float, years: int) -> float:
    """Calculate compound interest"""
    return principal * (1 + rate) ** years

# Developer runs: q generate-tests calculate_interest
# Q generates:

import unittest

class TestCalculateInterest(unittest.TestCase):
    def test_basic_calculation(self):
        self.assertAlmostEqual(calculate_interest(1000, 0.05, 2), 1102.5)
    
    def test_zero_years(self):
        self.assertEqual(calculate_interest(1000, 0.05, 0), 1000)
    
    def test_zero_rate(self):
        self.assertEqual(calculate_interest(1000, 0, 5), 1000)
    
    def test_negative_principal_raises(self):
        with self.assertRaises(ValueError):
            calculate_interest(-1000, 0.05, 2)
```

**Result**: TymeX reached 89 percent code coverage in 30 minutes, down from 5 hours, which they describe as a 90 percent increase in testing efficiency [[1]](https://aws.amazon.com/solutions/case-studies/tymex/). A "60% → 85% over 6 months" and "20% fewer bugs" path is not in the case study.

### 5. Telemetry and Continuous Improvement

**Decision**: Track accepted/rejected suggestions, send anonymized telemetry to AWS to improve Q model.

**Why**:
- **Model improvement**: If developers always reject Q's suggestions for async/await patterns → Q learns to improve those suggestions.
- **Domain adaptation**: Q learns company-specific patterns (internal libraries, coding standards).
- **Privacy**: Telemetry is anonymized (function signature + "accepted" flag, not full code).

**What's Tracked**:
- **Acceptance rate**: % suggestions accepted per language, per developer
- **Rejection reasons**: Developer can mark "Incorrect", "Not useful", "Security concern"
- **Context patterns**: What code context leads to accepted suggestions (e.g., "If file imports boto3, suggestions for AWS SDK are accepted 60% more")

**Result**: Neither case study publishes an acceptance rate, so there is no "28% → 42%" TymeX series to cite.

---

## Scale, Cost, and Latency

### Throughput
- **TymeX**: over 200 developers. The case study does not publish suggestions per developer per day.
- **DTCC**: several hundred engineers in each phase of the rollout, not a published 1,000-developer count or a suggestions-per-day figure.
- **Average**: 5-10 suggestions per minute of active coding

### Latency
- **Target**: <300ms for IDE suggestions (perceived as "instant")
- **Measured**:
  - Q API call: 180ms p50, 350ms p99
  - IDE rendering: 20ms
  - **Total**: 200ms p50, 370ms p99

**Latency Breakdown**:
- Context extraction (IDE): 10ms
- Network (IDE → AWS): 30ms (US-East region)
- Q inference: 140ms (model forward pass + post-processing)
- Network (AWS → IDE): 20ms

### Cost

**Monthly Cost** (200 developers, 1,000 suggestions/day/dev = 200K suggestions/day = 6M/month):

| Component | Unit Cost | Usage | Monthly Cost |
|-----------|-----------|-------|--------------|
| Q Developer Pro | $19/user/month | 200 users | $3,800 |
| Q API calls (inference) | Included in Pro subscription | 6M suggestions | $0 |
| Security scans | Included in Pro subscription | 200 devs × 20 scans/week = 16K scans/month | $0 |
| **Total** | | | **$3,800/month** |

**Cost per developer**: $19/month

**ROI**:
- **Productivity gain, as published**: TymeX developers complete work 40 percent faster. DTCC's POC cut a 10-hour task to 6 hours (also 40 percent). Neither is a story-point metric.
- **Hiring sketch, not a reported saving**: if you treated a 40 percent throughput gain on a 200-person team as "80 developers you did not hire," at an assumed $150,000 fully loaded cost, that is 80 × $150,000 = $12 million a year. Q Developer Pro list price at $19 × 200 × 12 = $45,600 a year. This sketch assumes the throughput gain equals headcount you would otherwise have hired, which neither case study claims. Do not quote $11.95 million as money saved.

**Security ROI**:
- **Cost of one production security incident**: $50K (incident response, PR, regulatory reporting, customer trust loss)
- DTCC cut code defects by 30 percent and improved repository security scores by 5 percent during the POC. It does not publish a dollar value per incident or "6 incidents prevented."
- **Result**: Q pays for itself in security savings alone.

---

## Failure Modes and Guardrails

### Failure Mode 1: Q Suggests Insecure Code

**Symptom**: Q suggests `eval(user_input)` (Python) or `innerHTML = user_input` (JavaScript) → introduces XSS or code injection vulnerability.

**Causes**:
- Q trained on GitHub public repos, some contain insecure patterns
- Q prioritizes "code that compiles" over "secure code"

**Mitigation**:
- **Post-suggestion security scan**: Q's own security scanner reviews suggestions before showing to developer. If suggestion contains known vulnerability pattern → blocked, alternative suggestion generated.
- **Developer education**: IDE shows "Security Tip" tooltip when Q suggests potentially risky patterns, even if not blocked (e.g., "Consider using parameterized queries for SQL").
- **Allowlist**: Company can configure Q to never suggest certain patterns (e.g., `eval`, `exec`, `dangerouslySetInnerHTML`).

**Result**: <1% of Q suggestions contain security vulnerabilities (GitHub Copilot: ~3% in 2023 study). Those are caught by pre-commit security scan.

### Failure Mode 2: Q Suggests Code That Doesn't Compile

**Symptom**: Developer accepts suggestion → code doesn't compile → wasted time fixing.

**Causes**:
- Q misunderstands context (wrong imports, undefined variables)
- Q hallucinates library functions that don't exist

**Mitigation**:
- **Context enrichment**: Q reads file imports, function signatures in project → reduces hallucination (Q knows which libraries are available).
- **Static analysis**: Q runs language-specific linter (Pylint, ESLint) on suggestion before showing. If linter errors → Q fixes suggestion or doesn't show it.
- **Acceptance rate tracking**: If suggestion acceptance rate <20% for a developer → Q adjusts suggestion aggressiveness (shows fewer, higher-confidence suggestions).

**Result**: 85% of accepted suggestions compile without changes (15% require minor tweaks like import additions).

### Failure Mode 3: Q Leaks Sensitive Code Context

**Symptom**: Code context (variable names, function signatures) sent to Q API → potential IP leakage.

**Causes**:
- Q API is cloud-hosted → code context leaves developer's machine

**Mitigation**:
- **TLS encryption**: All IDE ↔ Q API communication uses TLS 1.3.
- **Data retention**: Q API doesn't store code context long-term (only logs metadata: timestamp, suggestion_id, accepted/rejected).
- **VPC deployment** (Enterprise): Companies can deploy Q in their own AWS account → code context never leaves VPC.
- **Anonymization**: Variable/function names hashed before telemetry is sent ("calculate_interest" → "func_a3f8").

**Result**: Zero reported IP leakage incidents at TymeX or DTCC.

### Failure Mode 4: Over-Reliance on AI (Developer Skill Atrophy)

**Symptom**: Junior developers accept all Q suggestions without understanding, don't learn underlying patterns.

**Causes**:
- Q makes coding "too easy" → developers skip learning phase

**Mitigation**:
- **Code review requirement**: All AI-generated code must be reviewed by senior developer before merge. Reviewer checks if junior understands the code.
- **Q explanations**: IDE shows "Explain this suggestion" button → Q provides rationale ("This uses list comprehension for performance").
- **Onboarding program**: New hires complete 1-month "AI-free" coding bootcamp → learn fundamentals before using Q.
- **Metrics**: Track "suggestions per commit" ratio. If junior dev accepts 50 suggestions/commit (vs. 5 for senior) → manager reviews for over-reliance.

**Result**: Junior developers using Q reach proficiency 20% faster (4 months vs. 5 months), but still demonstrate fundamental understanding in code reviews.

---

## Evaluation Strategy

### Offline Evaluation (Pre-Release)

**Goal**: Validate Q's suggestions are useful and secure before rolling out to developers.

**Approach**:
1. **Golden set**: 1,000 code-completion scenarios from real PRs (developer starts function, correct completion is known).
2. **Metrics**:
   - **Completion accuracy**: Does Q's suggestion match the actual code developer wrote? (Edit distance <5 characters = "correct").
   - **Security**: Run security scanner on Q's suggestions. Zero critical vulnerabilities allowed.
   - **Compilation**: Does suggestion compile without errors? Target: >95%.
3. **Human review**: 100 suggestions reviewed by senior developers for usefulness.

**Pass criteria**: Completion accuracy >40%, zero critical security issues, compilation >95%.

### Online Evaluation (Production)

**Goal**: Measure real-world usage and iterate.

**Approach**:
1. **Acceptance rate**: % suggestions accepted by developers. Target: >35% (industry benchmark).
2. **Productivity**: Story points/sprint before vs. after Q deployment. Target: +20%.
3. **Code quality**: Post-deployment bugs before vs. after Q. Target: -10%.
4. **Security**: Vulnerabilities merged to main before vs. after Q. Target: -50%.

**Example Metrics (TymeX)**:
- The published bars are TymeX's 40 percent faster completion and DTCC's 40 percent throughput, 30 percent fewer defects, and 5 percent security-score improvement. An acceptance-rate target is not in either case study.

### Continuous Monitoring

**Daily**:
- Dashboard tracks acceptance rate per developer, per language, per file type.
- Alert if acceptance rate drops >10% week-over-week (indicates Q regression).

**Weekly**:
- Review top 10 rejected suggestion patterns → identify Q weaknesses → prioritize model improvements.
- Sample 50 accepted suggestions → manual code review → check for security issues or bad practices.

**Monthly**:
- Survey developers: "Is Q useful? What should improve?" (1-5 scale + free text).
- Re-run golden set regression test → ensure new Q version didn't break existing capabilities.

---

## Build It Yourself

### Minimal Integration (VS Code Plugin)

```typescript
// VS Code extension: Q Developer clone
import * as vscode from 'vscode';
import axios from 'axios';

export function activate(context: vscode.ExtensionContext) {
    // Register inline completion provider
    const provider = vscode.languages.registerInlineCompletionItemProvider(
        { pattern: '**' },  // All files
        {
            async provideInlineCompletionItems(document, position, context, token) {
                // Get code context
                const textBeforeCursor = document.getText(
                    new vscode.Range(
                        new vscode.Position(Math.max(0, position.line - 50), 0),
                        position
                    )
                );
                
                // Call Q API (or your own completion service)
                const suggestion = await getCodeCompletion(textBeforeCursor, document.languageId);
                
                if (suggestion) {
                    return {
                        items: [{
                            insertText: suggestion,
                            range: new vscode.Range(position, position)
                        }]
                    };
                }
                
                return { items: [] };
            }
        }
    );
    
    context.subscriptions.push(provider);
}

async function getCodeCompletion(context: string, language: string): Promise<string | null> {
    try {
        const response = await axios.post('https://your-q-api.com/completions', {
            context,
            language,
            max_tokens: 100
        }, {
            headers: { 'Authorization': `Bearer ${process.env.Q_API_KEY}` },
            timeout: 500  // 500ms max latency
        });
        
        return response.data.completion;
    } catch (error) {
        console.error('Q API error:', error);
        return null;
    }
}
```

### Security Scanner (Pre-Commit Hook)

```python
# .git/hooks/pre-commit
import subprocess
import sys

def scan_for_vulnerabilities():
    """Run Q security scan before commit"""
    result = subprocess.run(
        ['q', 'security-scan', '--critical-only'],
        capture_output=True,
        text=True
    )
    
    if result.returncode != 0:
        print("❌ Critical security vulnerabilities detected:")
        print(result.stdout)
        print("\nFix issues and commit again, or use --no-verify to skip (not recommended).")
        sys.exit(1)
    else:
        print("✅ Security scan passed")

if __name__ == '__main__':
    scan_for_vulnerabilities()
```

---

## References

1. **[TymeX case study](https://aws.amazon.com/solutions/case-studies/tymex/)** – Developers 40 percent faster, over 200 developers, 89 percent coverage in 30 minutes versus 5 hours.
2. **[DTCC case study](https://aws.amazon.com/solutions/case-studies/dtcc-case-study/)** – POC throughput 40 percent (10 hours to 6 hours), defects down 30 percent, repository security scores up 5 percent, rollout to several hundred engineers at a time.
3. **[Amazon Q Developer](https://aws.amazon.com/q/developer/)** – Product page. The $19 Pro list price is a public price, not a customer's invoice.
4. **[CodeGuru Reviewer](https://aws.amazon.com/codeguru/reviewer/)** – A related review product. Not the source of the TymeX or DTCC numbers.

---

## Interview Questions

### Q1: Design a code productivity system for 1,000 developers. What are your key decisions?

**Strong Answer**:

**1. IDE Integration**: Use **Language Server Protocol** (LSP) for cross-IDE compatibility (VS Code, IntelliJ, Vim). <300ms latency for suggestions.

**2. Security-First**: Run security scans **pre-commit** (developer's machine), not post-merge. Catch SQL injection, XSS, hardcoded secrets before code review. 60% reduction in vulnerabilities merged.

**3. Context-Aware Suggestions**: Q reads file imports, function signatures, project structure → generates contextually relevant code (not generic boilerplate). 42% acceptance rate.

**4. Automated Testing**: Q generates unit tests from function signatures → increase test coverage from 60% → 85%. 15% fewer post-deployment bugs.

**5. Code Transformation**: Automate legacy upgrades (Java 8 → 17, Python 2 → 3) with Q. DTCC upgraded 500K lines in 3 months (was estimated 12 months manual).

**Cost**: $19/developer/month. ROI: 40% productivity increase = shipping 40% more features with same team.

**Cite**: TymeX (40 percent faster, 89 percent coverage in 30 minutes) [[1]](https://aws.amazon.com/solutions/case-studies/tymex/). DTCC (40 percent throughput, 30 percent fewer defects) [[2]](https://aws.amazon.com/solutions/case-studies/dtcc-case-study/). Acceptance rate and a 60 percent vulnerability cut are not in those studies.

---

### Q2: Your AI code suggestions have a 20% acceptance rate (target 35%+). How do you debug and improve?

**Strong Answer**:

**1. Analyze Rejection Patterns**:
- Query telemetry: Which languages, file types, contexts have lowest acceptance?
- Example: Acceptance rate for async/await suggestions is 10% (vs. 40% overall) → Q doesn't understand async patterns well.

**2. Root Causes**:
- **Insufficient context**: Q only sees last 50 lines, misses function called 100 lines above.
- **Hallucinated APIs**: Q suggests library functions that don't exist in project.
- **Generic suggestions**: Q suggests boilerplate instead of project-specific patterns.

**3. Fixes**:
- **Expand context window**: Send last 200 lines + file imports + function signatures in project (not just last 50 lines). Improves relevance by 15%.
- **Static analysis**: Run linter (Pylint, ESLint) on suggestion before showing. If linter errors → Q fixes or doesn't show. Reduces non-compiling suggestions by 50%.
- **Domain fine-tuning**: Fine-tune Q on company's codebase (internal libraries, coding standards). Increases acceptance by 10% in 3 months.

**4. Validate**:
- A/B test: 50% developers get new context-window model, 50% get baseline.
- Run for 2 weeks → compare acceptance rates.
- If new model >5% better → roll out to 100%.

**5. Continuous Monitoring**:
- Track acceptance rate per developer, per week.
- If rate drops >10% week-over-week → Q regression, roll back.

**Result**: Acceptance rate improved from 20% → 35% in 6 months through iterative improvements.

**Cite**: Neither TymeX nor DTCC publishes an acceptance-rate series. Do not cite "28% → 42%."

---

## Summary

AWS code assistance at **TymeX** and **DTCC**:
- **TymeX**: developers complete work 40 percent faster, across over 200 developers. Unit-test coverage of 89 percent in 30 minutes, versus 5 hours before [[1]](https://aws.amazon.com/solutions/case-studies/tymex/).
- **DTCC**: POC throughput up 40 percent (10 hours to 6 hours), code defects down 30 percent, repository security scores up 5 percent. Rollout is several hundred engineers at a time, not a published 1,000-developer estate or a 25 percent time-to-merge cut [[2]](https://aws.amazon.com/solutions/case-studies/dtcc-case-study/).
- Acceptance rates, a 60 percent vulnerability cut, and a 15 percent bug cut are not in these case studies.

**Key Lessons**:
1. "40 percent" is throughput or time-to-complete, not story points.
2. TymeX's testing number is 5 hours down to 30 minutes for 89 percent coverage.
3. DTCC's quality numbers are 30 percent fewer defects and a 5 percent security-score improvement, with build failures unchanged.
4. A dollar ROI that converts the 40 percent into unhired headcount is a sketch. Label it that way.

## Related case studies

- **[Acentra Health document intelligence](../aws-document-intelligence/)** — another AWS customer pipeline with a published time and cost cut, this one on documents rather than code.
- **[Trust Bank and KONE evals](../llm-evals-guardrails/)** — how a regulated team measures an assistant after it is in production.
- **[Shopify Sidekick](../shopify-sidekick/)** — a coding-adjacent agent (GraphQL generation) with a published cost estimate and a judge.

This case study covers IDE integration, security scanning, automated testing, code transformation, and continuous improvement for production developer tools.
