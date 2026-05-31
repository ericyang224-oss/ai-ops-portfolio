# Prompt: Escalation Summary

## Context

When a customer escalates, every minute spent writing internal summaries is a minute not spent solving the problem. This prompt generates a tight escalation brief for internal stakeholders (CS Manager, Engineering, Support) in under 2 minutes.

**Who uses it:** CSMs, Support Leads  
**When:** Any time a customer issue is escalated above Tier 1; before looping in engineering or leadership  
**Input source:** Support ticket thread, CRM account notes, Slack conversation logs

---

## Prompt Template

```
You are a Customer Success Manager writing an internal escalation brief. Your audience is a cross-functional team (CS Manager, Support, Engineering) who need to get up to speed fast and make a decision.

**Account:**
- Company: [ACCOUNT_NAME]
- ARR: [ARR]
- Renewal date: [RENEWAL_DATE]
- Account health before this incident: [Green / Yellow / Red]
- CSM: [YOUR NAME]

**Escalation details:**
- Issue reported: [DATE]
- Escalation triggered: [DATE AND WHY — e.g., "customer threatened to cancel", "critical business process blocked"]
- Issue description: [PASTE RAW TICKET, EMAIL, OR SLACK THREAD]
- What has already been tried: [STEPS TAKEN SO FAR]
- Customer's stated impact: [WHAT THEY SAY THE BUSINESS IMPACT IS]

**Customer contacts involved:**
[NAME, TITLE for each person who has been involved]

---

Write an escalation brief with these sections:

1. **TL;DR** (2 sentences max): What happened and what's at stake
2. **Timeline**: Bullet list of events in chronological order with dates
3. **Root cause hypothesis**: Best current theory on what caused the issue (flag if unknown)
4. **Customer impact**: What the customer says is affected, in business terms (not technical terms)
5. **Revenue risk**: ARR at risk and renewal proximity
6. **Actions taken**: What we've done so far, bulleted
7. **Recommended next steps**: 2–3 specific actions with suggested owners and deadlines
8. **What we need from this team**: The specific decision or resource being requested

Be direct. Executives will read this. No filler language.
```

---

## Example Output

```
## Escalation Brief: Hartwell Manufacturing | 2026-05-28

### TL;DR
Hartwell's integration between our platform and their ERP (SAP) has been broken for 6 days, blocking their daily inventory sync. Champion Marcus Osei has escalated to his VP and is threatening to pause payment pending resolution.

### Timeline
- 2026-05-22: Customer reports sync failures via ticket #4821
- 2026-05-23: Support Tier 1 confirms issue, escalates internally
- 2026-05-24: Engineering investigates, identifies API timeout but no fix deployed
- 2026-05-26: Marcus emails CSM directly: "This is affecting our daily ops. We need a resolution by Friday or I'm bringing this to my VP."
- 2026-05-27: Marcus's VP (Sandra Reyes) emails our VP of CS — escalation confirmed
- 2026-05-28: This brief written; engineering has not yet committed to a fix date

### Root Cause Hypothesis
API timeout on our side triggered by a payload size change in Hartwell's SAP version upgrade on 2026-05-20. Our integration layer has not been updated to handle larger payloads. (Engineering to confirm.)

### Customer Impact
Daily inventory sync is broken. Hartwell's warehouse team is manually reconciling inventory every morning — ~3 hours of manual work per day across 4 staff members. Their monthly close process starts June 3; if unresolved, it will require a full manual inventory audit.

### Revenue Risk
- ARR: $95,000
- Renewal: 2026-08-01 (63 days away)
- Risk: Medium-High. This is a previously healthy account (Green). VP-level involvement and payment pause threat elevate risk significantly.

### Actions Taken
- Ticket #4821 assigned to Tier 2 support (2026-05-23)
- Engineering root cause investigation started (2026-05-24)
- CSM spoke with Marcus on 2026-05-26 and committed to daily updates
- No fix deployed as of 2026-05-28

### Recommended Next Steps
1. **Engineering** — Commit to a fix ETA by EOD today (2026-05-28). If >48hrs, provide a workaround.
2. **CSM + CS Manager** — Joint call with Marcus and Sandra Reyes tomorrow to communicate timeline and apologize at the right level.
3. **CSM** — Prepare a customer-facing incident summary for Hartwell's records.

### What We Need From This Team
1. Engineering fix ETA or workaround by EOD today
2. CS Manager approval to offer a service credit (suggested: 1 month)
3. VP of CS to respond to Sandra Reyes' email by 3pm today
```

---

## When to Use

- Any ticket that escalates to VP level on either side
- Before looping engineering into a customer issue
- When a customer mentions "cancel," "pause payment," "SLA breach," or "my boss is involved"
- As the first document in a war room or incident channel

## Limitations

- This is an internal document — do not share directly with the customer.
- Timeline accuracy depends on your inputs. Verify dates against ticket history before sending.
- Root cause hypothesis is a starting point for engineering, not a diagnosis.
