# Framework: LLM Cost Optimization

## Problem

LLM API costs can start small and scale unexpectedly. A workflow that costs $50/month in testing can cost $5,000/month in production if not designed carefully. This framework gives AI Ops teams the tools to model, monitor, and control LLM costs before they become a problem.

---

## The Cost Formula

Every LLM API call has two cost components:

```
Cost per call = (Input tokens × input price) + (Output tokens × output price)

Monthly cost = Cost per call × calls per day × 30
```

**Tokens:** ~750 words = ~1,000 tokens. A typical prompt + response is 500–2,000 tokens total.

### 2026 Reference Pricing (approximate, verify current pricing)

| Model | Input (per 1M tokens) | Output (per 1M tokens) | Best for |
|---|---|---|---|
| Claude Opus 4 | $15 | $75 | Complex reasoning, high-stakes outputs |
| Claude Sonnet 4 | $3 | $15 | Most business workflows |
| Claude Haiku 4 | $0.80 | $4 | High-volume, simple tasks |
| GPT-4o | $5 | $15 | General purpose |
| GPT-4o mini | $0.15 | $0.60 | High-volume, simple classification |

*Always verify current pricing directly with the provider — rates change.*

---

## The 5-Layer Optimization Framework

LLM cost optimization happens at five levels. Work from Layer 1 outward — early layers have the highest ROI.

### Layer 1: Model Selection

**The biggest lever.** Using Claude Opus when Claude Haiku would work is the most common and most expensive mistake.

**Decision rule:**

```
IF task requires nuanced judgment, multi-step reasoning, or creative writing:
    → Use Sonnet or Opus

IF task is pattern-matching, classification, summarization, or template-filling:
    → Use Haiku or an equivalent small model

IF uncertain:
    → Test on Haiku first; upgrade only if output quality is insufficient
```

**Cost impact:** Switching from Opus to Haiku for eligible tasks can reduce costs by 95%.

---

### Layer 2: Prompt Efficiency

Every unnecessary word in a prompt costs money at scale.

**Audit your prompts for:**

| Waste Pattern | Example | Fix |
|---|---|---|
| Redundant context | Repeating the full account history every call | Store context once; reference by ID |
| Verbose instructions | "Please kindly make sure to carefully..." | "Return:" |
| Unnecessary output | Asking for explanations you don't need | "Return only the risk level. No explanation." |
| Over-specified format | Asking for a 10-field JSON when you need 2 fields | Narrow the output schema |

**Measuring prompt efficiency:**
Track the ratio of useful output tokens to total tokens. If you're generating 800 tokens to get 50 tokens of value, optimize the prompt.

---

### Layer 3: Caching

Many LLM providers support **prompt caching** — if the same prompt prefix is sent repeatedly, cached calls cost 80–90% less.

**When to use it:**
- System prompts that don't change (cache the system prompt)
- Shared context that's the same across multiple calls (e.g., a product catalog, a policy document)
- High-frequency workflows where the same instructions repeat

**When it doesn't help:**
- Every call has a fully unique prompt (e.g., per-customer personalization without a shared prefix)
- Low-volume workflows where the cache rarely gets hit

**Providers with caching:** Claude (Anthropic), OpenAI (GPT-4o). Enable explicitly — it's not automatic.

---

### Layer 4: Batching and Async Processing

Real-time LLM calls (user waits for the response) require low-latency models. Async workflows (processing happens in the background) can use slower, cheaper models or batch APIs.

**Batch API cost savings:** Up to 50% cheaper for the same model on Anthropic and OpenAI batch endpoints.

**Apply batching to:**
- Weekly account health scoring runs
- Bulk email generation
- Document processing pipelines
- Any workflow where a human doesn't need the result in <30 seconds

**Keep real-time for:**
- Live chat or support bots
- In-workflow decision support (CSM is waiting for the output)

---

### Layer 5: Output Validation and Retry Logic

Failed or low-quality LLM outputs that trigger retries silently multiply costs.

**Common retry cost multipliers:**
- Unstructured output that fails parsing → automatic retry → 2x cost
- Vague prompts that produce wrong output → human asks for regeneration → 3x cost
- Overly complex single prompts that need multiple attempts → break into smaller, reliable calls

**Prevention:**
- Specify output format precisely in every prompt (JSON schema, bullet list structure, etc.)
- Use structured output features where available (forces valid JSON output)
- Log retry rate; >10% retry rate on any workflow means the prompt needs redesign

---

## Monthly Cost Monitoring Dashboard

Track these metrics monthly to catch cost growth before it becomes a problem:

| Metric | What It Tells You | Alert Threshold |
|---|---|---|
| Total API spend | Absolute cost trend | >20% MoM increase |
| Cost per workflow type | Which workflows drive cost | Single workflow >40% of total |
| Avg tokens per call by workflow | Prompt efficiency | Trending up without usage growth |
| Model distribution | Are you using the right model tier? | Opus/Sonnet >70% of calls |
| Retry rate | Output quality and prompt reliability | >10% on any workflow |
| Cost per output unit | Business ROI (cost per email, per summary, etc.) | Increasing trend |

---

## Cost Modeling Template

Before deploying any LLM workflow, run this estimate:

```
Workflow: [NAME]
Model: [MODEL]
Input tokens per call (estimate): [X]
Output tokens per call (estimate): [Y]
Calls per day: [Z]

Daily cost = ((X × input_price) + (Y × output_price)) × Z
Monthly cost = Daily cost × 30

Input price (per token): [from pricing table above]
Output price (per token): [from pricing table above]

---
Example: Weekly churn risk analysis, Sonnet 4
- Input: 800 tokens (account data) 
- Output: 300 tokens (risk summary)
- Calls per run: 50 accounts
- Runs per month: 4

Cost = ((800 × $0.000003) + (300 × $0.000015)) × 50 × 4
Cost = ($0.0024 + $0.0045) × 200
Cost = $0.0069 × 200
Cost = $1.38/month
```

Most CS workflow automations at SMB scale cost $5–50/month when designed correctly.

---

## Red Flags That Signal Cost Problems

- You can't answer "how much does this cost per run?" → no cost visibility
- LLM is being used for tasks that a simple regex or lookup would solve
- System prompts are >2,000 tokens and include content that rarely changes
- Every call uses the most expensive model regardless of task complexity
- No retry rate monitoring in place

---

## Tools for Monitoring

- **Anthropic Console** — usage dashboard by API key
- **OpenAI Dashboard** — usage by model and time period
- **LangSmith / Helicone / Braintrust** — third-party LLM observability (token usage, latency, cost per call, retry tracking)
- **Spreadsheet** — for small-scale operations, a simple Google Sheet with daily cost exports is sufficient
