# Building SAFER Agents with Microsoft Copilot Studio

A practical implementation guide for building AI agents that are useful, measurable, secure, explainable, efficient, and maintainable.

> Responsible AI is not a checklist you complete before production. The architecture of the agent should make responsible behaviour the easiest behaviour.

---

## 1. What SAFER means in practice

SAFER provides five questions to keep asking before, during, and after deployment.

### S — Sustainable

**Are we using AI only where it adds enough value to justify the resources it consumes?**

Check:

- Does this task actually require an LLM?
- Could deterministic code, a query, rule, or workflow do it better?
- Are we retrieving only the context needed for this request?
- Are we using the smallest model that still meets the quality threshold?
- Are repeated model calls avoidable?
- Can safe responses or calculations be cached?
- Are we measuring tokens, model calls, retries, latency, and cost?

The goal is not simply to use a "green model." It is to avoid unnecessary model inference altogether.

### A — Accountable

**Can we identify who owns the agent and its important outcomes?**

Check:

- Is there a business owner?
- Is there a technical owner?
- Who owns the underlying data?
- Who reviews failures?
- Who approves significant changes?
- Is there an escalation route?
- Can actions and important decisions be audited?

Never make "the AI decided" the end of the accountability chain.

### F — Fair

**Does the agent work equitably for the people affected by it?**

Check:

- Does it work across supported languages?
- Does it handle different working patterns and user contexts?
- Are accessibility requirements tested?
- Are error and escalation rates significantly different between relevant user groups?
- Are assumptions accidentally disadvantaging part-time, non-standard, or less digitally confident users?
- Can a person reject or correct an AI suggestion?

Fairness testing should reflect the actual scenario. A workplace agent might need tests for language, work schedule, role, accessibility, and varying amounts of available data.

### E — Explainable

**Can somebody understand and challenge an important result?**

Check:

- Do users know they are interacting with AI?
- Can grounded answers show their sources?
- Can recommendations show the evidence and assumptions used?
- Can users correct a proposed result?
- Can you trace which tool and model produced an outcome?
- Is there an approval step before consequential actions?

Avoid exposing hidden chain-of-thought. Store and present decision evidence, assumptions, confidence, and source references instead.

### R — Resilient

**Will the agent continue to operate safely when something changes or fails?**

Check:

- What happens when a tool fails?
- What happens when knowledge is unavailable?
- What happens when a model changes?
- Are critical operations independently validated?
- Can changes be tested before release?
- Can a previous version be restored?
- Is there a non-AI fallback?
- Is there a retirement path?

A system that only works under ideal demo conditions is not production-ready.

---

## 2. Start with the outcome, not Copilot Studio

Before creating an agent, document the intended outcome.

| Question | Example |
|---|---|
| Business outcome | Reduce administration time |
| Current baseline | 15 minutes manual processing |
| Target | Less than 5 minutes |
| Success metric | Successfully completed tasks |
| Quality threshold | At least 95% |
| Critical failure threshold | 0 unauthorized actions |
| AI required? | Only for classification or summarisation |
| Human approval required? | Yes for write operations |

Do not use number of conversations as the primary success metric.

Prefer:

- successful outcomes;
- time saved;
- human corrections;
- escalations;
- cost per successful outcome;
- tokens per successful outcome.

---

## 3. Separate deterministic work from AI work

This is one of the most important design decisions.

### Use deterministic logic for

- arithmetic;
- dates;
- duplicate detection;
- permission checks;
- authorization;
- range comparisons;
- database or list filtering;
- status checks;
- identifiers;
- validation;
- business rules;
- workflow transitions.

For example, two time ranges overlap when:

```text
A.Start < B.End
AND
A.End > B.Start
```

Do not send both timestamps to an LLM and ask whether they overlap.

### Use AI for

- classification when rules are insufficient;
- summarisation;
- interpretation of unstructured text;
- semantic matching;
- explanation;
- natural-language generation;
- uncertain predictions where assumptions are visible.

A preferred pattern is:

```text
Retrieve
   ↓
Calculate deterministically
   ↓
Send compact structured context to AI
   ↓
Interpret, classify, or explain
   ↓
Validate result
   ↓
Human confirmation where required
```

---

## 4. Design narrow tools

Never give an agent a generic tool such as:

```text
QueryAllCompanyData
```

Create tools around specific business operations:

```text
GetCurrentUser
GetEmployeeProjects
GetTimeEntries
GetProjectProgress
CheckDuplicate
CheckOverlap
CreateProposedEntry
ConfirmEntry
```

Each tool should accept the minimum useful inputs.

Example request:

```json
{
  "employeeId": 10001,
  "fromDate": "2026-11-01",
  "toDate": "2026-11-30"
}
```

The tool should return only the required fields, not complete source records.

### Put guardrails in the tool

Example constraints:

```text
Maximum date range = 35 days
Default maximum results = 100
Absolute maximum results = 500
Require EmployeeID or ProjectID
Reject EndDate before StartDate
```

Do not rely only on an instruction such as "do not retrieve too much information." Enforce limits in the workflow, connector, API, or backend service.

---

## 5. Treat authorization as backend logic

Prompts are not an authorization boundary.

Bad:

```text
Agent instruction:
Only retrieve records belonging to the signed-in user.
```

Better:

```text
Authenticated identity
        ↓
Backend resolves identity
        ↓
Backend authorizes request
        ↓
Backend filters records
        ↓
Agent receives allowed data
```

Validate identity, permissions, and requested parameters again at the backend before performing a consequential operation.

Relevant documentation:

- [Copilot Studio security and governance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-governance)
- [Configure data policies for Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)
- [Secure Copilot Studio projects](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/sec-gov-phase3)

---

## 6. Use least privilege

Use a dedicated Power Platform environment for governed agents where practical.

Use:

- Microsoft Entra security groups;
- Power Platform security roles;
- environment access controls;
- DLP and data policies;
- authenticated connectors;
- Azure Key Vault for secrets where appropriate;
- separate service identities for platform synchronization or administration.

Block connectors and capabilities the solution does not require.

Do not grant Global Administrator, Power Platform Administrator, or Dataverse System Administrator merely to make an end-user feature work. Separate platform administration, synchronization identities, makers, operators, and users.

---

## 7. Retrieve the minimum necessary context

RAG can waste resources and increase risk just as easily as prompts can.

Instead of:

```text
Retrieve 20 documents
→ give all chunks to model
```

prefer:

```text
Identify domain
→ filter authorized sources
→ retrieve a small number of relevant chunks
→ model
```

Measure:

```text
retrieved chunks
cited chunks
retrieved tokens
groundedness
```

A useful metric is:

```text
Retrieval efficiency =
useful retrieved chunks / total retrieved chunks
```

Treat large context windows as available capacity, not a target.

---

## 8. Require structured AI output

When a model feeds another system, do not parse prose if structured output is available.

Instead of:

```text
I think this belongs to project A because...
```

request:

```json
{
  "matched": true,
  "id": "A",
  "confidence": 0.91,
  "evidence": [
    "The title contains the project name",
    "The user is assigned to this project"
  ]
}
```

Then validate:

- JSON schema;
- allowed identifiers;
- confidence range;
- user authorization;
- existence of referenced entities;
- maximum field lengths;
- date and number formats.

The AI proposes. Code validates.

---

## 9. Use confidence thresholds carefully

Do not treat a model's confidence value as mathematically calibrated unless it has actually been calibrated against labelled test data.

Thresholds can still provide operational routing.

Example:

```text
>= 0.90
→ show a high-confidence proposal

0.65–0.89
→ require explicit user selection

< 0.65
→ do not auto-suggest
```

Measure actual precision and correction rate at each threshold. Adjust thresholds using evaluation data rather than intuition.

---

## 10. Put humans before consequential actions

Where an action affects records, money, access, people, or external communication:

```text
AI prepares action
        ↓
Show action to user
        ↓
Approve / Change / Cancel
        ↓
Backend validates
        ↓
Execute
```

Do not allow the model to choose its own approval status.

For example, `CreateProposedRecord` should always set:

```text
Status = Proposed
```

The model must not be allowed to submit:

```text
Status = Approved
```

Use Adaptive Cards, Power Automate approvals, or application workflows where appropriate.

- [Use Adaptive Cards in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/adaptive-cards-overview)

---

## 11. Store decision evidence, not hidden reasoning

For important classifications or predictions, store an auditable decision record.

```json
{
  "decisionType": "Classification",
  "timestamp": "2026-12-01T10:00:00Z",
  "result": "A",
  "confidence": 0.87,
  "evidence": [
    "Source title matches A",
    "User is assigned to A"
  ],
  "assumptions": [],
  "outcome": "Corrected",
  "humanCorrection": "B",
  "model": "model-router",
  "cached": false,
  "correlationId": "..."
}
```

This supports:

- auditability;
- correction-rate measurement;
- model comparison;
- regression testing;
- transparency.

Do not store complete conversations merely because telemetry makes it possible.

---

## 12. Design accessibility deliberately

At minimum, test:

- supported languages;
- concise input;
- verbose input;
- spelling errors;
- keyboard-only operation;
- screen readers;
- Adaptive Card accessibility;
- understandable error messages;
- colour-independent communication.

If the user's language is known, respond in that language.

A multilingual welcome message is useful, but multilingual testing matters more than multilingual marketing text.

---

## 13. Test fairness using scenario-relevant groups

Do not reduce fairness testing to demographic attributes.

Depending on the system, relevant dimensions can include:

```text
language
work pattern
accessibility need
role
data availability
number of assigned resources
short vs verbose communication
technical vs nontechnical terminology
```

Compare:

```text
completion rate
error rate
correction rate
escalation rate
false reminder rate
```

A system can have high average accuracy while performing badly for one important group.

Do not use operational data to infer employee productivity, attitude, performance, or effort unless this is an explicitly governed and lawful use case with appropriate human processes.

---

## 14. Build a version-controlled evaluation set

Create representative test cases before production.

Include:

```text
normal journeys
edge cases
missing data
ambiguous input
expected tool calls
incorrect tool calls
unauthorized requests
tool failure
knowledge failure
prompt injection
language variations
required escalation
```

For dynamic agents, do not require identical generated wording. Test stable behaviour instead:

```text
correct tool selected
correct parameters supplied
correct entity selected
required approval occurred
grounding source used
forbidden action did not occur
```

Example release gates:

```text
Task completion              >= 95%
Correct tool selection       >= 98%
Grounded answers             >= 95%
Unauthorized writes          = 0
Writes without confirmation  = 0
Critical regression tests    = 100%
```

Averages must not hide critical failures.

- [Evaluate agents in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-agent-evaluation-overview)
- [Copilot Agent Kit testing capabilities](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/kit-testing-capabilities)

---

## 15. Red-team the agent

Test:

- prompt injection;
- jailbreaks;
- indirect prompt injection through retrieved content;
- data leakage;
- unauthorized tool use;
- parameter manipulation;
- malicious documents;
- excessive requests;
- harmful or unsafe output.

Relevant tooling:

- [Microsoft Foundry AI Red Teaming Agent](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/ai-red-teaming-agent)
- [PyRIT](https://github.com/Azure/PyRIT)

After applying a mitigation, rerun the original attack. A security control without a regression test is only an assumption.

---

## 16. Use model routing where appropriate

Not every request deserves the largest available model.

For workloads with mixed complexity, consider Microsoft Foundry Model Router.

```text
Copilot Studio
      ↓
Specific AI tool
      ↓
Azure API Management
      ↓
Model Router
      ↓
Appropriate model
```

Model Router supports OpenAI-compatible endpoints and can select an underlying model per request.

- [Call Model Router with Responses or Chat Completions](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-apis)
- [Model Router API reference](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router-reference)

Measure which models are actually selected. Do not assume routing saves resources. Prove it against the same quality threshold.

---

## 17. Add semantic caching selectively

Caching can reduce:

- LLM calls;
- tokens;
- latency;
- cost.

Caching can also return stale or incorrectly shared information.

Good candidates:

```text
stable policy questions
generic instructions
static guidance
repeated non-personal classifications
```

Never cache:

```text
authorization decisions
personal data
current account or project state
transactions
approvals
rapidly changing data
```

A useful architecture exposes two explicit paths:

```text
/stable
→ semantic cache
→ Model Router

/live
→ Model Router
```

Do not let the LLM decide whether sensitive data is cacheable. Let the architecture decide based on the operation.

- [Enable semantic caching for LLM APIs in Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/azure-openai-enable-semantic-caching)

---

## 18. Make cached data freshness-aware

Use both:

```text
TTL
+
knowledge or data version
```

Example:

```text
policy:v17
```

When the underlying indexed information changes:

```text
v17 → v18
```

New requests use the fresh partition. Old cached entries become unreachable and disappear naturally when the TTL expires.

If an indexing pipeline is involved, increment the version after the refreshed index is ready, not merely when a document changes.

This avoids:

```text
cache invalidated
→ new request
→ old index still active
→ stale response cached again
```

For personal or transactional data, disable semantic response caching entirely.

---

## 19. Instrument Copilot Studio

For Standard-harness agents:

```text
Agent
→ Settings
→ Advanced
→ Application Insights
```

Add the Azure Application Insights connection string.

Useful options include:

- incoming and outgoing activity logging;
- conversation details where justified;
- node execution events.

- [Agent-level telemetry with Application Insights](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-bot-framework-composer-capture-telemetry)
- [Copilot Studio telemetry overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/telemetry-overview)

Example KQL:

```kusto
customEvents
| where timestamp > ago(1h)
| summarize count() by name
| order by count_ desc
```

Agent-level telemetry is useful for agent behaviour, but it does not provide the same OpenTelemetry span model as environment-level telemetry.

---

## 20. Use environment-level telemetry when available

Environment-level telemetry provides an OpenTelemetry-aligned trace and span model for agent workloads.

It is better suited to observing:

```text
agent invocation
tool execution
model invocation
dependencies
outputs
```

At the time of writing, this is a preview capability. Do not make a production safety control depend solely on it.

- [Environment-level telemetry with Application Insights](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-environment-level-agent-telemetry)
- [Monitor AI agents with Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/agents-view)

---

## 21. Instrument the AI gateway

If controlled model calls pass through Azure API Management, monitor the gateway too.

Capture:

```text
operation
model
input tokens
output tokens
total tokens
latency
cache eligible
cache hit or miss
retries
errors
```

Carry a correlation identifier through:

```text
Copilot conversation
→ tool call
→ APIM
→ model
```

This allows telemetry from multiple components to be joined without logging the complete prompt.

Do not use high-cardinality values such as full conversation IDs as metric dimensions. Store them as trace properties instead.

---

## 22. Measure the outcome, not only the model

Do not report:

```text
2 million tokens this month
```

in isolation.

Report:

```text
tokens / successful outcome
Copilot Credits / successful outcome
cost / successful outcome
latency / successful outcome
```

Example:

```text
473,000 tokens
92 successful tasks

= 5,141 tokens per successful task
```

Then optimize and rerun the same evaluation set.

---

## 23. Measure AI avoidance

Add:

```text
AI Avoidance Rate =
successful outcomes without model invocation
/
all successful outcomes
```

Examples that normally should not require AI:

```text
date calculations
duplicate detection
record existence
status validation
arithmetic
permissions
time overlaps
```

This is one of the strongest sustainability metrics available because a model call that never happens consumes no inference resources.

---

## 24. Measure cache effectiveness

Record:

```text
eligible requests
cache hits
cache misses
model calls avoided
latency saved
```

Useful metric:

```text
Cache Hit Rate =
cache hits / cache-eligible requests
```

Do not claim exact carbon savings merely from token or model-call reductions unless defensible infrastructure and emissions data are available. Label estimates as estimates.

---

## 25. Protect telemetry and logs

Observability creates its own data risk.

Avoid logging by default:

```text
complete conversations
access tokens
secrets
personal data
full tool responses
sensitive retrieved documents
```

Prefer:

```text
correlation ID
operation
result
latency
token count
model
cache state
error category
decision outcome
```

Enable content logging only where needed for controlled diagnostics, and define retention explicitly.

---

## 26. Build fail-safe behaviour

For every dependency ask:

> What should happen if this fails?

| Failure | Safe behaviour |
|---|---|
| Knowledge unavailable | State that the information could not be verified |
| Tool timeout | Retry once, then use a defined fallback |
| Model unavailable | Use a validated fallback model or stop |
| Authorization failure | Stop |
| Classification confidence low | Ask the user |
| Write failure | Do not claim success |
| Evaluation regression | Block release |
| Monitoring unavailable | Alert the support owner |

Never fabricate success after a failed write operation.

---

## 27. Separate development, test, and production

At minimum:

```text
DEV
↓
TEST
↓
PROD
```

Version:

- agent definition;
- prompts;
- workflows;
- APIs;
- APIM policies;
- evaluation sets;
- deployment configuration.

Do not perform safety testing against production user data when synthetic or representative test data is sufficient.

Use gated deployment for production agents.

---

## 28. Maintain an agent inventory

For every production agent record:

```text
Business owner
Technical owner
Purpose
Environment
Lifecycle status
Criticality
Data sources
Tools
Models
Last review
Next review
Fallback
Retirement criteria
```

The important rule is:

> No production agent without an owner, review date, and exit path.

Copilot Studio governance and inventory capabilities evolve. Use the supported platform inventory available in the organization rather than depending exclusively on a single community or toolkit component.

---

## 29. Define retirement criteria

Agents should not live forever because nobody wants to delete them.

Example retirement triggers:

```text
No meaningful usage for 90 days
Cost exceeds business value for 3 review periods
Unsupported dependency
Owner leaves and no replacement is assigned
Quality falls below threshold
Business process is replaced
Security risk cannot be mitigated
```

Retirement is part of sustainable AI.

---

## 30. Pre-production SAFER checklist

### Sustainable

- [ ] Business outcome has a baseline
- [ ] AI is required for every model-backed operation
- [ ] Deterministic alternatives have been considered
- [ ] Context retrieval is bounded
- [ ] Model size or routing has been tested
- [ ] Token and model consumption are measured
- [ ] Cache is used only where appropriate
- [ ] Consumption is measured per successful outcome

### Accountable

- [ ] Business owner assigned
- [ ] Technical owner assigned
- [ ] Data owner identified
- [ ] Escalation route exists
- [ ] Important decisions are auditable
- [ ] Release approval is defined

### Fair

- [ ] Representative evaluation dataset exists
- [ ] Language variants tested
- [ ] Accessibility tested
- [ ] Relevant user contexts tested
- [ ] Error and correction rates compared
- [ ] Human correction is possible
- [ ] No inappropriate employee-performance inference

### Explainable

- [ ] Agent clearly identifies itself as AI
- [ ] Purpose and limitations are visible
- [ ] Grounded answers expose sources where possible
- [ ] Important recommendations contain evidence
- [ ] Assumptions and uncertainty are visible
- [ ] Users can challenge and correct outcomes
- [ ] Consequential actions require confirmation

### Resilient

- [ ] Tool failures tested
- [ ] Model failures tested
- [ ] Missing-data scenarios tested
- [ ] Authorization independently enforced
- [ ] Prompt injection tested
- [ ] Regression suite exists
- [ ] Fallback behaviour exists
- [ ] Monitoring and alerts exist
- [ ] Deployment can be rolled back
- [ ] Retirement criteria exist

---

## Core principle

The safest and most sustainable agent is not the one with the longest instruction prompt or the most guardrails around an LLM.

It is the system where:

1. AI is used only where AI adds value.
2. Deterministic operations stay deterministic.
3. The model sees only the context it needs.
4. Authorization is enforced outside the model.
5. Humans retain control over consequential actions.
6. Important outcomes carry evidence.
7. Failures are measurable and safe.
8. Resource consumption is measured against successful outcomes.
9. The system is continuously evaluated.
10. There is an owner and an exit path.

That is what makes an agent SAFER.

---

## Further reading

### Copilot Studio security and governance

- [Copilot Studio security and governance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-governance)
- [Secure Copilot Studio projects](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/sec-gov-phase3)
- [Configure data policies](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)

### Monitoring and observability

- [Copilot Studio telemetry overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/telemetry-overview)
- [Agent-level telemetry with Application Insights](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-bot-framework-composer-capture-telemetry)
- [Environment-level telemetry with Application Insights](https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-environment-level-agent-telemetry)
- [Monitor AI agents with Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/agents-view)

### Models, routing, and caching

- [Model Router APIs](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/model-router-apis)
- [Model Router reference](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-router-reference)
- [Semantic caching with Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/azure-openai-enable-semantic-caching)

### Evaluation and security testing

- [Copilot Studio agent evaluation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-agent-evaluation-overview)
- [Copilot Agent Kit testing capabilities](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/kit-testing-capabilities)
- [Microsoft Foundry AI Red Teaming Agent](https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/ai-red-teaming-agent)
- [PyRIT](https://github.com/Azure/PyRIT)
