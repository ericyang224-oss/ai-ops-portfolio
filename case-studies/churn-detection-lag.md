# Case Study: Reducing Churn Detection Lag with AI-Assisted Health Scoring

## Situation

A 12-person B2B SaaS company with ~150 SMB customers was managing all customer health tracking manually. Three CSMs each owned 50 accounts and conducted informal reviews when they had time — roughly monthly, if that.

The problem: by the time a CSM noticed a customer was at risk, the account had already been disengaged for 3–5 weeks. At that point, save conversations were hard. The company was losing 2–3 accounts per quarter that, in retrospect, had shown clear warning signs 3–4 weeks earlier.

The CSMs knew which accounts to worry about — but gut-feel reviews only happened when someone found time, which meant high-risk accounts often sat unreviewed during the team's busiest periods (end of quarter, right when they needed the most attention).

**Business impact of the problem:**
- Estimated $180,000 ARR lost per year to preventable churn
- CSMs spending 4–6 hours/week on manual account reviews with inconsistent output
- No consistent data on why accounts churned

---

## Constraints

- No engineering resources — the solution needed to be no-code or low-code
- Budget: <$200/month for any new tooling
- Existing stack: HubSpot CRM, a basic product analytics dashboard, Zendesk for support
- Team was already stretched — the solution couldn't add significant CSM time

---

## Approach

The goal was to replace ad hoc mental reviews with a structured, AI-assisted weekly triage that any CSM could run in 45 minutes.

### What Was Built

**1. Weekly renewal risk triage workflow**

Using the [Churn Risk Analysis prompt](../prompt-library/customer-success/churn-risk-analysis.md) and the [Customer Health Scoring framework](../frameworks/customer-health-scoring.md), a weekly Monday ritual was established:

- Export: accounts renewing in the next 90 days from HubSpot (automated weekly export)
- Pull: usage data + support ticket summary for each account
- Analyze: run each account through the churn risk prompt (Claude API, via copy-paste initially; later via a simple Make.com automation)
- Triage: risk levels logged in a shared Google Sheet; High/Critical accounts flagged in HubSpot with a tag; AEs notified via Slack

**2. Standardized health score**

Implemented the 4-dimension health scoring model (Adoption, Engagement, Outcomes, Support) from the [Customer Health Scoring framework](../frameworks/customer-health-scoring.md). Every account got a score at the start of each weekly triage.

Critically: scores were tracked week-over-week, not just in isolation. A score dropping from 4.0 → 2.8 in two weeks triggered immediate review, even if 2.8 wouldn't normally be alarming on its own.

**3. Automated SOP**

The triage process was documented using the [SOP Documentation prompt](../prompt-library/ai-operations/sop-documentation.md) so any CSM could run it consistently, not just the person who designed it.

### Tools Used

| Tool | Purpose | Cost |
|---|---|---|
| Claude API (Sonnet) | Churn risk analysis per account | ~$8/month for 150 accounts weekly |
| HubSpot | CRM, account tagging, AE notifications via workflow | Existing |
| Google Sheets | Health score tracking, triage log | Free |
| Make.com | Automated HubSpot export → Sheets → Claude → Sheets | $9/month |

**Total new tooling cost: ~$17/month**

### Implementation Timeline

| Week | Activity |
|---|---|
| Week 1 | Designed health scoring rubric; tested churn risk prompt on 10 accounts manually |
| Week 2 | Ran full manual triage on all 150 accounts (2 CSMs, 3 hours each) |
| Week 3 | Documented SOP; trained third CSM; ran second triage to validate consistency |
| Week 4 | Built Make.com automation for HubSpot export and Google Sheets logging |
| Month 2 | Reviewed first month's results; calibrated scoring rubric |

---

## Results

**After 90 days:**

| Metric | Before | After | Change |
|---|---|---|---|
| Time between churn signal and CSM awareness | 18–25 days | 3–5 days | -80% |
| Weekly time spent on account reviews (per CSM) | 4–6 hrs (inconsistent) | 45 min (consistent) | -85% |
| Accounts reviewed weekly | ~30% (informal, ad hoc) | 100% | +70 percentage points |
| Accounts with health score on record | 0 | 100% | New capability |
| Save conversations initiated before renewal | ~20% of at-risk accounts | ~75% of at-risk accounts | +55 percentage points |

**Qualitative results:**
- CSMs reported feeling "in control" of their portfolio for the first time
- AEs appreciated early warning on their renewal accounts — one closed an upsell on an account that would previously have churned
- The consistent scoring language made team standups more actionable ("this account dropped from 3.8 to 2.4 this week" vs. "I'm a little worried about this account")

**Revenue impact (estimated, 6-month mark):**
- 2 accounts saved in month 3 that had been flagged as Critical: ~$60,000 ARR retained
- Churn rate for monitored accounts: 4.2% → 1.8% (full-year projection)

---

## Lessons Learned

**What worked better than expected:**
- The score delta (week-over-week change) turned out to be more useful than the absolute score. An account at 3.0 stable is less urgent than an account at 3.5 dropping 0.4 per week.
- CSMs started using the AI output as a starting point for their own thinking, not a replacement for it. The tool made them faster, not lazier.

**What failed or needed iteration:**
- Initial prompt was too long. The AI analysis took 4–5 minutes per account manually. Shortened the input template and cut per-account time to ~90 seconds.
- Health scores drifted when CSMs used different data sources. Standardized the export query in week 3.
- Make.com automation broke twice when HubSpot changed field names. Added a validation step to catch export errors before they silently corrupt the triage data.

**What to do differently:**
- Define the "first value milestone" for every account at kickoff — this makes the Outcomes dimension of the health score objective instead of subjective.
- Start tracking health scores at onboarding, not just for at-risk accounts. Early trend data is more valuable than a snapshot.

---

## Reusable Artifacts

- [Churn Risk Analysis prompt](../prompt-library/customer-success/churn-risk-analysis.md)
- [Customer Health Scoring framework](../frameworks/customer-health-scoring.md)
- [SOP: Weekly Renewal Risk Triage](../prompt-library/ai-operations/sop-documentation.md#example-output) — the example in the SOP prompt is the actual SOP built for this workflow
- [Weekly Renewal Risk Triage SOP](../prompt-library/ai-operations/sop-documentation.md)
