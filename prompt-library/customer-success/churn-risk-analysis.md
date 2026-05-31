# Prompt: Churn Risk Analysis

## Context

CSMs manage too many accounts to review every signal manually. This prompt synthesizes raw CRM and usage data into a prioritized churn risk summary, so you spend analysis time on high-risk accounts instead of scrolling dashboards.

**Who uses it:** CSMs, CS Ops  
**When:** Weekly account review, QBR prep, renewal pipeline planning  
**Input source:** CRM export, product usage report, support ticket log

---

## Prompt Template

```
You are a Customer Success analyst. Your job is to assess churn risk for a B2B SaaS customer based on the signals below.

**Account:** [ACCOUNT_NAME]
**Contract value:** [ARR]
**Renewal date:** [RENEWAL_DATE]
**Plan tier:** [PLAN_TIER]

**Usage signals (last 30 days):**
[PASTE USAGE DATA — e.g., logins, feature adoption, seats active vs. licensed]

**Support signals:**
[PASTE TICKET SUMMARY — e.g., open tickets, CSAT scores, escalation history]

**Engagement signals:**
[PASTE ENGAGEMENT DATA — e.g., last CSM call date, email open rates, NPS score]

**Recent notes from CSM:**
[PASTE ANY CRM NOTES]

---

Analyze these signals and return:

1. **Risk level:** Low / Medium / High / Critical (one word)
2. **Primary risk driver:** The single most important factor driving the risk level (1 sentence)
3. **Supporting signals:** 2–3 bullet points of evidence
4. **Recommended next action:** The one most impactful thing the CSM should do in the next 7 days (1–2 sentences)
5. **Open questions:** What information is missing that would change this assessment?

Be direct. Do not hedge or equivocate. If the data is insufficient to assess risk, say so explicitly.
```

---

## Example Input / Output

**Input:**
```
Account: Meridian Health Partners
ARR: $48,000
Renewal date: 2026-08-15
Plan tier: Growth

Usage signals (last 30 days):
- Logins: 3 unique users (down from 11 last quarter)
- Feature adoption: Only using core module; advanced analytics untouched
- Seats: 15 licensed, 3 active

Support signals:
- 2 open tickets (both > 14 days old, no response from customer)
- Last CSAT: 3/5 (submitted 6 weeks ago)
- No escalations

Engagement signals:
- Last CSM call: 47 days ago
- Last email open: 18 days ago
- NPS: not submitted

Recent CSM notes:
"Champion Jenny left the company last month. Not sure who the new point of contact is."
```

**Output:**
```
1. Risk level: Critical

2. Primary risk driver: Champion departure combined with seat collapse (3/15 active) and a 47-day engagement gap creates a high-probability churn scenario before the August renewal.

3. Supporting signals:
   - Active seats dropped 73% (11 → 3) following champion departure — a leading indicator with high predictive value
   - Two unresolved support tickets with no customer response suggests disengagement, not satisfaction
   - Advanced analytics adoption at zero means the customer has never experienced the product's core value differentiator

4. Recommended next action: Identify the new internal champion or economic buyer immediately — check LinkedIn for Jenny's replacement, ask the 3 remaining active users who owns the vendor relationship now, and request an executive alignment call before June 15.

5. Open questions: Who is the current internal owner of this tool? Is there a budget freeze or restructuring underway at Meridian? Was Jenny the only advocate, or were there others?
```

---

## When to Use

- Start of every weekly account review for renewal accounts within 90 days
- After a champion departure or org change notification
- When usage drops >30% month-over-month
- Before pulling in a CS manager or exec for a save conversation

## Limitations

- This prompt synthesizes signals — it cannot verify data accuracy. Garbage in, garbage out.
- It does not account for industry-specific context (e.g., healthcare seasonality in usage).
- For accounts with complex multi-stakeholder dynamics, this gives you a starting point, not the full picture.
