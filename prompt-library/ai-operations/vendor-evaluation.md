# Prompt: AI Vendor Evaluation

## Context

Evaluating AI tools without a consistent framework leads to decisions based on demos and sales pitches rather than fit. This prompt generates a structured evaluation scorecard from a vendor's documentation, demo notes, and pricing information.

**Who uses it:** AI Ops leads, Operations Managers, CS Ops  
**When:** Evaluating 2+ AI tools for the same use case  
**Input source:** Vendor documentation, demo notes, pricing pages, G2/Capterra reviews

---

## Prompt Template

```
You are an AI Operations specialist conducting a structured vendor evaluation. You are not affiliated with any vendor. Your goal is an honest, decision-ready assessment.

**Evaluation context:**
- Use case we're solving: [DESCRIBE THE SPECIFIC BUSINESS PROBLEM]
- Team that will use this: [TEAM NAME AND SIZE]
- Technical resources available: [e.g., "no engineering support", "1 part-time developer", "full eng team"]
- Budget range: [MONTHLY OR ANNUAL BUDGET]
- Must-have requirements: [LIST 3-5 NON-NEGOTIABLES]
- Nice-to-have requirements: [LIST 2-3 PREFERENCES]

**Vendor being evaluated: [VENDOR NAME]**

**What I know about this vendor:**
[PASTE DEMO NOTES, DOCUMENTATION EXCERPTS, PRICING, REVIEWS — be as detailed as possible]

---

Evaluate this vendor and return:

1. **Fit score**: Rate 1–5 on each dimension:
   - Use case fit (does it actually solve the problem?)
   - Ease of implementation (given our technical resources)
   - Total cost of ownership (not just license cost)
   - Support quality (responsiveness, documentation, onboarding)
   - Scalability (will it grow with us?)

2. **Must-have checklist**: For each must-have requirement I listed, state: Met / Partial / Not Met + one sentence of evidence

3. **Top 3 strengths**: Specific to our use case, not generic vendor claims

4. **Top 3 risks or gaps**: Honest red flags or limitations

5. **Hidden costs**: Anything not obvious from the pricing page that would affect total cost

6. **Recommended verdict**: Buy / Pilot / Skip — with a one-paragraph rationale

7. **Questions to ask the vendor**: 3 follow-up questions before making a final decision

Format the fit score as a markdown table. Be direct — if the vendor is a poor fit, say so clearly.
```

---

## Example Output (abbreviated)

**Vendor:** Gong.io for CS call analysis
**Use case:** Automated call summaries and coaching for a 12-person CS team

```
### Fit Score
| Dimension | Score (1-5) | Notes |
|---|---|---|
| Use case fit | 5 | Built specifically for CS/sales call analysis |
| Ease of implementation | 3 | CRM integration requires IT involvement; ~2 week setup |
| Total cost of ownership | 2 | $1,400/seat/yr + integration + admin time adds up |
| Support quality | 4 | Dedicated CSM for enterprise; good documentation |
| Scalability | 5 | Scales to 500+ seats; no architectural limits |
| **Overall** | **3.8/5** | |

### Must-Have Checklist
- ✅ Auto-transcription: Met — all calls transcribed with 95%+ accuracy
- ✅ CRM sync (HubSpot): Met — native integration, bi-directional
- ⚠️ Call coaching workflows: Partial — available but requires manager setup time
- ❌ Under $500/seat/yr: Not Met — Gong starts at ~$1,400/seat

### Recommended Verdict: Pilot
Gong is the best-in-class solution for this use case, but the per-seat cost is 2.8x your stated budget. Recommend a 90-day pilot with 3 seats (your top CS leads) to build the internal ROI case before committing to the full team. If the coaching workflows demonstrably reduce ramp time, the cost may justify itself.

### Questions to Ask the Vendor
1. What is the minimum contract commitment — can we start with 3 seats and expand quarterly?
2. What does onboarding look like without an IT resource — who does the HubSpot integration work?
3. Can you share a reference customer in logistics/operations (not just sales teams)?
```

---

## When to Use

- Before any AI tool purchase >$5k/year
- When shortlisting 2–3 vendors for the same use case (run the prompt for each, then compare)
- During annual tech stack audits

## Limitations

- Output quality depends on how much vendor information you provide. Sparse inputs produce generic assessments.
- This prompt evaluates one vendor at a time — run it separately for each vendor, then do your own side-by-side comparison.
- Scores are judgment calls based on the information provided, not objective measurements.
