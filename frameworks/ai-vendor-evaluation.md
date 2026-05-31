# Framework: AI Vendor Evaluation

## Problem

AI tool procurement decisions are often made based on demos, peer recommendations, or whoever had the best sales pitch. Without a structured evaluation process, teams end up with tools that:
- Solve the demo use case but not the real use case
- Cost 3x what was budgeted when you include implementation and maintenance
- Get abandoned after 90 days because adoption never happened

This framework provides a repeatable evaluation process for any AI tool purchase.

---

## The Evaluation Process

```
Phase 1: Define the Problem (before talking to any vendor)
    ↓
Phase 2: Build Your Scorecard
    ↓
Phase 3: Evaluate Vendors (structured, not just demos)
    ↓
Phase 4: Run a Proof of Concept
    ↓
Phase 5: Make the Decision
```

---

## Phase 1: Define the Problem

Before opening a browser, write down:

1. **The specific workflow being replaced or augmented** — not "we want to use AI" but "CSMs spend 4 hours/week manually summarizing call notes, and we want that to take 20 minutes."
2. **Who will use this tool** — title, technical level, how often
3. **Success metric** — how will you know in 90 days that this worked?
4. **Must-haves** — 3–5 requirements that are non-negotiable (if a vendor fails any of these, they're out)
5. **Budget** — total cost of ownership, not just license cost (see Phase 4)

**Do not contact vendors until this document exists.** Sales calls are designed to shape your requirements — define them first.

---

## Phase 2: The Evaluation Scorecard

Use this scorecard for every vendor you evaluate. Scores are 1–5. Weights reflect typical SMB/startup priorities — adjust if your situation differs.

| Dimension | Weight | What to Measure |
|---|---|---|
| Use case fit | 30% | Does it actually solve the specific problem you defined in Phase 1? |
| Ease of implementation | 20% | Can your team set it up with the resources you have? |
| Total cost of ownership | 20% | License + implementation + maintenance + training + integration |
| Vendor reliability | 15% | Uptime SLA, support responsiveness, company stability |
| Scalability | 15% | Will it work when you're 3x the size? |

### How to Score Each Dimension

**Use case fit (30%)**

| Score | Criteria |
|---|---|
| 5 | Solves the exact problem; has customers in your industry doing this today |
| 4 | Strong fit; minor gaps that workarounds exist for |
| 3 | Moderate fit; 20–30% of your use case isn't covered |
| 2 | Partial fit; significant gaps; requires heavy customization |
| 1 | Wrong tool for the job |

**Ease of implementation (20%)**

| Score | Criteria |
|---|---|
| 5 | No-code setup; self-serve onboarding; live in <1 week |
| 4 | Light configuration; some vendor support needed; live in 2–4 weeks |
| 3 | Moderate setup; requires IT or a dedicated implementation effort |
| 2 | Significant technical work; likely needs a contractor or developer |
| 1 | Enterprise-grade implementation required; months of work |

**Total cost of ownership (20%)**

| Score | Criteria |
|---|---|
| 5 | Under budget including all hidden costs |
| 4 | Slightly over license estimate but within 20% of budget when all costs counted |
| 3 | 20–50% over initial estimate; requires budget adjustment |
| 2 | >50% over budget; requires approval from finance |
| 1 | Cost-prohibitive when all factors included |

---

## Phase 3: Hidden Costs Checklist

The sticker price is never the real price. Before finalizing TCO, check every line:

- [ ] **Onboarding/implementation fee** — many vendors charge $2,000–$20,000 for setup
- [ ] **Minimum seat count** — enterprise tools often require 10+ seats even if you only need 3
- [ ] **API usage charges** — per-call or token-based costs that compound with usage
- [ ] **Integration costs** — does connecting to your CRM/tools require a paid tier or developer work?
- [ ] **Training time** — how many hours will your team spend learning this? Cost that at their hourly rate.
- [ ] **Admin overhead** — who manages user provisioning, prompt updates, model changes?
- [ ] **Annual price increases** — ask: "What has your pricing looked like over the last 3 years?"
- [ ] **Contract lock-in** — what are the exit costs if you need to switch in 12 months?

---

## Phase 4: Proof of Concept (PoC) Design

Never sign a contract without a PoC. A good PoC:

**Duration:** 30–60 days  
**Participants:** 2–3 real end users (not just the buyer)  
**Scope:** The single highest-value use case, nothing else  
**Success criteria:** Defined in writing before the PoC starts

### PoC Evaluation Checklist

At PoC end, answer these questions — not "did we like the demo?" but:

- [ ] Did end users adopt it voluntarily, or did they avoid it?
- [ ] Did it produce the time savings / quality improvements we projected?
- [ ] What unexpected problems did we encounter?
- [ ] Would we be embarrassed if a customer knew we were using this tool this way?
- [ ] Is the vendor team someone we want to work with for 2+ years?

---

## Phase 5: Decision Matrix

After scoring all vendors, build a comparison table:

| Vendor | Use Case Fit | Impl. Ease | TCO | Reliability | Scalability | **Weighted Total** |
|---|---|---|---|---|---|---|
| Vendor A | 4 | 5 | 3 | 4 | 3 | **3.85** |
| Vendor B | 5 | 2 | 4 | 3 | 5 | **3.80** |
| Vendor C | 3 | 4 | 5 | 4 | 2 | **3.50** |

`Weighted Total = (Fit×0.30) + (Impl×0.20) + (TCO×0.20) + (Reliability×0.15) + (Scale×0.15)`

**Rule:** The highest weighted score wins, UNLESS a vendor failed a must-have requirement (automatic disqualification regardless of score).

---

## AI Integration

Use the [Vendor Evaluation prompt](../prompt-library/ai-operations/vendor-evaluation.md) to generate an initial scorecard for each vendor from their documentation and demo notes. Then validate the AI assessment against your own judgment before finalizing.

---

## Common Mistakes

| Mistake | Consequence | Prevention |
|---|---|---|
| Evaluating during the demo | Sales controls the agenda | Define requirements first, evaluate separately |
| Ignoring implementation cost | Budget shock post-signature | Always ask for an implementation statement of work |
| Buying for current size only | Tool breaks at scale | Ask for case studies from customers 3x your size |
| No defined success metrics | Can't cancel a bad tool | Write success criteria before PoC starts |
| Evaluating solo | Blind spots | Include at least one end user in the PoC |
