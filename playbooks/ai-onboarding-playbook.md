# Playbook: AI-Assisted Customer Onboarding

## Purpose

Get new customers to their first value milestone as fast as possible. This playbook integrates AI tools at four key points to reduce CSM manual work and increase onboarding personalization — without removing the human relationship.

**Trigger:** Customer contract signed  
**End state:** Customer has achieved their defined "first value milestone" (product-specific, defined in kickoff call)  
**Target timeframe:** 30 days  
**Owner:** CSM (with AI Ops support for tool configuration)

---

## Process Flow

```mermaid
flowchart TD
    A([Contract Signed]) --> B[Sales → CS Handoff Call]
    B --> C{Handoff quality?}
    C -- Complete --> D[Generate onboarding email series\nusing AI prompt]
    C -- Incomplete --> E[CSM requests missing info\nfrom AE]
    E --> D

    D --> F[Send Email 1: Welcome\nDay 0]
    F --> G[Schedule kickoff call\nDay 1-3]
    G --> H[Run kickoff call:\ndefine success metrics\nand go-live plan]
    H --> I[Create account in CRM\nwith AI-generated health baseline]

    I --> J[Send Email 2: Getting Started\nDay 2]
    J --> K{Day 7 check:\nFirst value action completed?}

    K -- Yes --> L[Send Email 3: Check-in\n'Nice work, here is what is next']
    K -- No --> M[Proactive outreach:\nidentify and remove blocker]
    M --> N{Blocker cleared?}
    N -- Yes --> L
    N -- No --> O[Escalate to CS Manager\nif stuck > 3 days]
    O --> L

    L --> P[Day 14: Early win review\nSend Email 4]
    P --> Q{First value milestone\nachieved?}

    Q -- Yes --> R[Celebrate win:\ndocument outcome in CRM]
    R --> S[Schedule 30-day\nbusiness review call]
    Q -- No --> T[Extended onboarding:\nweekly check-ins]
    T --> S

    S --> U([Onboarding Complete:\nhand off to standard cadence])
```

---

## Step-by-Step Instructions

### Pre-Kickoff (Day 0)

**Step 1: Sales → CS Handoff**
- Join the internal sales-to-CS handoff call or request a written handoff document
- Minimum required information: company background, primary use case, stated goals from sales process, known risks or concerns, champion name/title, economic buyer name/title
- If handoff is incomplete, do not start onboarding until gaps are filled — a bad handoff creates avoidable churn

**Step 2: Generate Onboarding Email Series**
- Use the [Onboarding Email Series prompt](../prompt-library/customer-success/onboarding-email-series.md) with the handoff information
- Review and personalize all 4 emails before loading into your CRM sequence
- Do not auto-send without reviewing — one wrong variable breaks the personalization

**Step 3: Send Welcome Email (Email 1)**
- Send same day as contract sign, even if only a few hours after
- First impression sets the tone for the relationship

**Step 4: Schedule Kickoff Call**
- Target: Day 1–3 post-signature
- Required attendees: CSM + Champion (economic buyer if available)
- Duration: 45–60 minutes

---

### Kickoff Call (Day 1–3)

**Kickoff Call Agenda:**

| Time | Topic | Owner |
|---|---|---|
| 0:00–0:05 | Introductions | CSM |
| 0:05–0:15 | Their goals — confirm what success looks like in 30/60/90 days | CSM (listening) |
| 0:15–0:25 | Product overview — tailored to their use case, not a generic demo | CSM |
| 0:25–0:35 | Technical setup — account configuration, integrations, seat provisioning | CSM + Champion |
| 0:35–0:45 | Go-live plan — who does what, by when | Both |
| 0:45–0:50 | First value milestone — define the specific thing that means "onboarding worked" | Both |
| 0:50–0:55 | Q&A | Both |
| 0:55–1:00 | Recap next steps out loud | CSM |

**After kickoff:**
- Document the first value milestone in CRM (this becomes the onboarding success criterion)
- Set a task for Day 7 check-in
- Generate a baseline health score using the [Customer Health Scoring framework](../frameworks/customer-health-scoring.md)

---

### Week 1 (Days 2–7)

**Day 2:** Send Email 2 (Getting Started) — reference their specific use case and first value milestone

**Day 7 Check:**
- Review product usage data: has the customer taken the first value action?
- If yes → acknowledge progress, send encouragement, tee up next milestone
- If no → proactive outreach (call preferred, email if unavailable)
  - Script: *"Hey [name], checking in on [first value action]. What's getting in the way? I have 15 minutes tomorrow if that would help."*
  - Identify the blocker. Common blockers: IT access issue, team adoption resistance, unclear instructions, competing priorities
  - Resolve or escalate within 3 days

---

### Week 2 (Days 8–14)

**Day 14 Review:**
- Has the customer hit their first value milestone?
- Generate a brief AI-assisted progress summary using the [Churn Risk Analysis prompt](../prompt-library/customer-success/churn-risk-analysis.md) — even for healthy accounts, this gives you language for the early win conversation
- Send Email 4 (Early Win) — reference whatever progress they've made

**Day 14 Decision:**
- **Milestone achieved** → document the win in CRM with specific outcome data (time saved, volume processed, etc.); schedule 30-day business review
- **Milestone not achieved** → extend to weekly check-ins; identify root cause; loop in CS Manager if pattern suggests structural issue (wrong use case fit, product gap, internal adoption problem)

---

### Onboarding Close (Day 30)

**30-Day Business Review (30 minutes):**
- Review: milestone achieved? Y/N
- Celebrate wins — have a number ready (even a small one)
- Preview: what's the 60-day goal?
- Ask: is there anyone else who should be using this?
- Handoff: transition to standard monthly/quarterly cadence

**Close criteria:**
- [ ] First value milestone achieved (or extended timeline documented with reason)
- [ ] Health score recorded in CRM
- [ ] Next touchpoint scheduled
- [ ] Onboarding outcome documented (for team learnings)

---

## AI Tools Used in This Playbook

| Step | AI Tool | What It Does |
|---|---|---|
| Day 0 | [Onboarding Email Series prompt](../prompt-library/customer-success/onboarding-email-series.md) | Generates personalized 4-email sequence |
| Day 3 | [Customer Health Scoring](../frameworks/customer-health-scoring.md) | Establishes baseline health score |
| Day 7 | [Churn Risk Analysis prompt](../prompt-library/customer-success/churn-risk-analysis.md) | Assesses early signals if customer is stuck |
| Day 14 | [Churn Risk Analysis prompt](../prompt-library/customer-success/churn-risk-analysis.md) | Generates progress summary |

---

## Success Metrics

| Metric | Target | Measurement |
|---|---|---|
| Time to first value | <14 days | Days from sign to first value milestone |
| Kickoff call completion rate | 100% | % of accounts with kickoff call in first 3 days |
| 30-day milestone achievement rate | >80% | % of accounts that hit their defined first milestone by Day 30 |
| Onboarding NPS | ≥8 | Score collected at Day 30 review |
| CSM time on onboarding per account | <4 hours total | Tracked in CRM |

---

## Common Failure Modes

| Failure | Early Warning Sign | Prevention |
|---|---|---|
| Champion is too busy to engage | No response to Day 2 email | Confirm engagement availability in kickoff call; get a backup contact |
| IT blocks product access | Seats not provisioned by Day 5 | Identify IT contact in kickoff; set up access as the first task |
| Team won't adopt | Only 1–2 people using the product by Day 14 | Plan a team training session in the kickoff agenda |
| Wrong use case | Customer is trying to use the product for something it doesn't do well | Escalate to CS Manager; involve Solutions/Product |
| CSM reactive, not proactive | Waiting for customer to reach out | Day 7 check-in must be proactive — CSM reaches out, not the other way |
