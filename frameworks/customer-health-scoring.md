# Framework: Customer Health Scoring

## Problem

Most CRM health scores are either gut-feel labels ("Green/Yellow/Red" set manually by CSMs) or black-box vendor algorithms that CSMs don't trust. Neither drives consistent action.

A good health scoring framework is:
- **Transparent** — every CSM knows what goes into the score
- **Actionable** — a score change triggers a specific response
- **Consistent** — two CSMs looking at the same account reach the same score

---

## The Health Score Model

This framework uses a weighted composite score across four signal categories.

### Signal Categories and Weights

| Category | Weight | Rationale |
|---|---|---|
| Product Adoption | 35% | Strongest predictor of retention |
| Engagement | 25% | Measures relationship health, not just usage |
| Outcomes / ROI | 25% | Whether the customer is getting value |
| Support Health | 15% | Friction indicator |

### Scoring Each Category (1–5 scale)

#### Product Adoption (35%)

| Score | Criteria |
|---|---|
| 5 | ≥80% of licensed seats active; using ≥2 core features regularly |
| 4 | 60–79% active seats; using primary feature consistently |
| 3 | 40–59% active seats; mixed feature adoption |
| 2 | 20–39% active seats; only 1 feature used |
| 1 | <20% active seats; product barely used |

#### Engagement (25%)

| Score | Criteria |
|---|---|
| 5 | CSM call in last 14 days; champion responsive; exec sponsor known |
| 4 | CSM call in last 30 days; champion responsive |
| 3 | CSM call in last 45 days; some responsiveness |
| 2 | No CSM call in 60+ days; slow to respond |
| 1 | Dark — no response in 30+ days; champion unknown or departed |

#### Outcomes / ROI (25%)

| Score | Criteria |
|---|---|
| 5 | Customer can articulate specific ROI; shared in case study or reference call |
| 4 | Clear business outcome achieved; customer acknowledges value |
| 3 | Some value achieved; customer sees potential but not yet fully realized |
| 2 | Value unclear; customer skeptical or noncommittal |
| 1 | Customer does not see value; expressing doubt about ROI |

#### Support Health (15%)

| Score | Criteria |
|---|---|
| 5 | No open tickets; CSAT ≥4.5; no escalations |
| 4 | ≤1 ticket open <7 days; CSAT ≥4.0 |
| 3 | 2–3 tickets; at least one aging; CSAT 3.5–4.0 |
| 2 | Multiple open tickets; aging issues; CSAT <3.5 |
| 1 | Active escalation; payment dispute; executive complaint |

---

## Composite Score Calculation

```
Health Score = (Adoption × 0.35) + (Engagement × 0.25) + (Outcomes × 0.25) + (Support × 0.15)

Scored 1–5. Multiply by 20 to get a 0–100 scale if preferred.
```

### Health Bands

| Score | Band | Color | Meaning |
|---|---|---|---|
| 4.5–5.0 | Thriving | Green | Expand conversation; case study candidate |
| 3.5–4.4 | Healthy | Green | Maintain cadence; watch for plateau |
| 2.5–3.4 | Needs Attention | Yellow | Increase touch frequency; identify blockers |
| 1.5–2.4 | At Risk | Orange | Proactive save plan required; loop in manager |
| 1.0–1.4 | Critical | Red | Executive escalation; renewal in jeopardy |

---

## Required Actions by Band

Each health band should trigger a **specific, non-optional action**. A score without an action is just a number.

| Band | Required Action | Owner | Cadence |
|---|---|---|---|
| Thriving | Expand conversation or ask for reference | CSM | Next scheduled call |
| Healthy | Standard cadence | CSM | Monthly |
| Needs Attention | Identify #1 blocker; address within 2 weeks | CSM | Bi-weekly |
| At Risk | Formal save plan; CS Manager aware | CSM + Manager | Weekly |
| Critical | Executive alignment call; renewal risk flagged | CSM + CS Manager + AE | Immediately |

---

## Implementation Guide

### Step 1: Score Your Portfolio

Run a scoring session for all accounts monthly (or before each QBR cycle). Use the [Churn Risk Analysis prompt](../prompt-library/customer-success/churn-risk-analysis.md) to accelerate the Adoption and Support signal analysis.

### Step 2: Track Score Changes

A score that is declining is more important than a score that is low. Track:
- Current score
- Score last month
- Delta (+ or -)

An account dropping from 4.2 → 3.1 in one month is more urgent than an account that has been stable at 2.8 for six months.

### Step 3: Review in Team Standups

Weekly CS team standup: CSMs surface any account that crossed a band boundary (either direction) since last week.

### Step 4: Calibrate Quarterly

Once per quarter, review scoring decisions with the team:
- Did any accounts churn that were scored Green?
- Did any accounts scored Critical renew successfully?
- Do the weights still reflect what actually predicts retention?

Adjust weights and criteria based on what you learn.

---

## AI Integration Points

This framework integrates with the AI prompt library in three places:

1. **Adoption scoring** → Use the [Churn Risk Analysis prompt](../prompt-library/customer-success/churn-risk-analysis.md) to synthesize usage data into an adoption score
2. **QBR preparation** → Health score feeds directly into the [QBR Prep prompt](../prompt-library/customer-success/qbr-prep.md)
3. **Escalation** → Critical/At Risk accounts trigger the [Escalation Summary prompt](../prompt-library/customer-success/escalation-summary.md)

---

## What This Framework Does Not Cover

- Automated scoring via API (requires CRM integration — see tools reference)
- Product-led growth signals (PQL scoring is a different model)
- Multi-product accounts where a customer might be thriving in one product and at risk in another
