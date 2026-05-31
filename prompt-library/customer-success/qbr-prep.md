# Prompt: QBR Preparation

## Context

Quarterly Business Reviews are high-stakes. CSMs often spend 3–5 hours pulling data, writing talking points, and structuring the narrative. This prompt compresses that to under 30 minutes by generating a structured QBR outline from raw account data.

**Who uses it:** CSMs, CS Managers  
**When:** 1–2 weeks before a scheduled QBR  
**Input source:** CRM data, product usage report, support summary, previous QBR notes

---

## Prompt Template

```
You are a Senior Customer Success Manager preparing a Quarterly Business Review for a B2B SaaS account. Your goal is to create a compelling, data-driven narrative that demonstrates value, surfaces risks, and aligns on the next quarter's priorities.

**Account context:**
- Company: [ACCOUNT_NAME]
- Industry: [INDUSTRY]
- ARR: [ARR]
- Contract term: [START_DATE] – [RENEWAL_DATE]
- Attendees (customer side): [NAMES AND TITLES]
- Attendees (our side): [NAMES AND TITLES]

**Last quarter performance:**
[PASTE USAGE METRICS — e.g., adoption rate, active users, key feature usage, time saved, outcomes achieved]

**Support summary:**
[PASTE SUPPORT DATA — ticket volume, resolution time, CSAT, any major incidents]

**Goals set last QBR:**
[PASTE GOALS OR "N/A if first QBR"]

**Customer feedback received this quarter:**
[PASTE NPS COMMENTS, CSAT NOTES, OR CALL FEEDBACK]

**Account health indicator:**
[Green / Yellow / Red]

---

Generate a QBR outline with the following sections:

1. **Opening (2 min)** — Agenda and framing statement that sets a forward-looking, collaborative tone
2. **Partnership recap** — 3 bullet highlights of what went well this quarter, tied to their business goals
3. **By the numbers** — Key metrics table (populate with the data provided; flag any missing data as [TBD])
4. **Progress on last quarter's goals** — Status for each goal: Achieved / In Progress / Missed, with one sentence of explanation
5. **Challenges and open items** — Honest acknowledgment of friction points, with our response/resolution
6. **Value delivered** — 1–2 sentences framing business impact in their language (not product feature language)
7. **Next quarter priorities** — 3 proposed joint goals with owners and success criteria
8. **Ask** — One specific ask from the customer (feedback, executive sponsor intro, case study, reference call, etc.)
9. **Closing** — 1-sentence wrap-up that reinforces the partnership

Keep the tone professional but direct. Flag any sections where the input data is insufficient to fill in confidently.
```

---

## Example Input / Output

**Input (abbreviated):**
```
Company: Fieldstone Logistics
Industry: Third-party logistics (3PL)
ARR: $72,000
Contract: 2025-10-01 – 2026-09-30
Attendees (customer): Marcus Webb, VP Operations; Tina Cho, IT Manager
Attendees (us): Eric Yang, CSM; Priya Nair, AE

Last quarter performance:
- 94% of licensed seats active (up from 61% at onboarding)
- Route optimization module: used on 83% of shipments
- Avg time to dispatch reduced from 22 min → 9 min
- 2 power users completed advanced certification

Support: 4 tickets, all resolved < 24hrs, CSAT 4.8/5

Goals set last QBR:
1. Reach 80% seat activation — DONE (94%)
2. Integrate with their TMS (TradeGecko) — IN PROGRESS, delayed by IT
3. Train dispatching team on advanced routing — DONE

Customer feedback:
NPS 9 — "The dispatch time improvement has been huge. The TMS integration delay is frustrating."
```

**Output:**
```
## QBR Outline: Fieldstone Logistics | Q2 2026

### 1. Opening (2 min)
"Thanks for making time today, Marcus and Tina. The agenda is straightforward: we'll look back at the quarter's results, be honest about where things stand on the TMS integration, and lock in priorities for Q3 so we're aligned heading into your peak season. Our goal is to leave this call with three clear joint commitments."

### 2. Partnership Recap
- Seat activation jumped from 61% to 94% — ahead of the goal we set together last quarter
- Dispatch time cut in half (22 min → 9 min), directly impacting throughput during a high-volume quarter
- Two internal power users certified on advanced routing, building internal capability that doesn't depend on us

### 3. By the Numbers
| Metric | Q1 Baseline | Q2 Result | Target |
|---|---|---|---|
| Seat activation | 61% | 94% | 80% |
| Dispatch time | 22 min | 9 min | <15 min |
| Support CSAT | [TBD] | 4.8/5 | ≥4.5 |
| Advanced feature adoption | 0% | 83% | 70% |
| TMS integration | Not started | In progress | Complete |

### 4. Progress on Last Quarter's Goals
- ✅ **Reach 80% seat activation** — Achieved. Hit 94%.
- 🔄 **TMS integration (TradeGecko)** — In Progress. Delayed by IT resource constraints on Fieldstone's side; target now Q3.
- ✅ **Train dispatching team on advanced routing** — Achieved. 2 certifications completed.

### 5. Challenges and Open Items
The TMS integration delay is the main friction point. Tina flagged IT bandwidth as the blocker. We'll propose a lighter-touch integration path today that reduces the IT lift on your side.

### 6. Value Delivered
Fieldstone's dispatching team is processing the same shipment volume with half the time per dispatch — that's capacity recovered without headcount. The 94% seat activation means this is now a team-wide tool, not a pilot.

### 7. Next Quarter Priorities
1. **Complete TMS integration** — Owner: Tina (IT) + [our solutions engineer]. Success: live data sync by August 1.
2. **Expand to warehouse ops team** — Owner: Marcus + Eric. Success: 10 new users onboarded by July 15.
3. **Quantify cost impact for renewal narrative** — Owner: Eric. Success: co-authored one-pager by August 15.

### 8. Ask
We'd love to co-author a brief case study on the dispatch time improvement — it's a compelling story for your industry peers and we'd keep it approved by you before publishing.

### 9. Closing
"You came in with a seat activation problem and an adoption gap — both are solved. Q3 is about expanding that value to the rest of the operation. We're in this together."
```

---

## When to Use

- 1–2 weeks before any scheduled QBR
- Before an executive alignment call where you need to demonstrate ROI
- When building a renewal narrative for an at-risk account

## Limitations

- The prompt generates a framework — review every section before presenting. Don't auto-pilot into a customer call.
- Business impact numbers (cost savings, revenue impact) need to be verified with the customer before being stated as facts.
- Tone calibration may be needed depending on the customer relationship style.
