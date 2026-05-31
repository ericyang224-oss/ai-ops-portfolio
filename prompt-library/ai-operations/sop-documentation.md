# Prompt: SOP Documentation Generator

## Context

Most operational processes live in someone's head or a messy Notion doc. This prompt transforms a brain-dump of how a process works into a clean, structured Standard Operating Procedure that a new team member could follow on Day 1.

**Who uses it:** AI Ops, Operations Managers, CS Ops  
**When:** Documenting any repeatable process; especially useful when adding AI steps to existing workflows  
**Input source:** Voice note transcript, Loom transcript, informal notes, a Slack thread where someone explained the process

---

## Prompt Template

```
You are an Operations specialist who writes exceptionally clear process documentation. Your SOPs are read by new hires on their first week — they must be unambiguous, complete, and actionable.

**Process name:** [NAME THIS PROCESS]
**Team that owns it:** [TEAM NAME]
**How often this runs:** [Daily / Weekly / Ad hoc / Triggered by event]
**Tools used in this process:** [LIST TOOLS — e.g., HubSpot, Claude API, Google Sheets, Slack]
**Who can run this process:** [Role or skill level required]

**Brain dump — describe the process in your own words:**
[PASTE YOUR UNSTRUCTURED DESCRIPTION HERE — don't worry about format or completeness. Just explain how it works.]

---

Convert this into a structured SOP with the following sections:

1. **Purpose** (1–2 sentences): Why does this process exist? What breaks if it doesn't run?

2. **Trigger**: What starts this process? (Event, schedule, or condition)

3. **Inputs required**: What information or assets must be ready before starting?

4. **Steps**: Numbered, sequential steps. Each step must include:
   - Action (imperative verb — "Open", "Paste", "Click", etc.)
   - Tool or location where the action happens
   - Expected output or confirmation that the step is complete
   - Any decision points (if X, do Y; if Z, do W)

5. **Output / Deliverable**: What is produced at the end of this process?

6. **Quality checks**: 2–3 things to verify before considering the process complete

7. **Escalation path**: What to do if something goes wrong or an edge case appears

8. **Revision history**: [Date] — Initial version

Flag any steps where your brain dump was ambiguous and ask clarifying questions at the end.
```

---

## Example Input / Output

**Input brain dump:**
```
So basically every Monday morning I go through the accounts that are up for renewal in the next 60 days, I look at their usage data in our platform and their support ticket history, then I paste that into Claude and ask it to tell me if they're at risk or not. If it says high risk I flag them in HubSpot with a "Renewal Risk" tag and then I send a Slack message to the AE for that account so they know. If it's medium risk I just update the notes in HubSpot. Low risk I do nothing. The whole thing takes like 45 minutes.
```

**Output:**
```
## SOP: Weekly Renewal Risk Triage

**Owner:** Customer Success  
**Frequency:** Weekly (every Monday morning)  
**Tools:** Platform analytics dashboard, HubSpot CRM, Claude (AI assistant), Slack  
**Who can run this:** CSM or CS Ops with HubSpot access

---

### Purpose
Identify accounts at risk of churning before renewal so the CS and Sales teams can intervene proactively. Without this process, at-risk renewals may not surface until it's too late to save them.

### Trigger
Every Monday at start of business, or the first business day of the week.

### Inputs Required
- List of accounts renewing in the next 60 days (export from HubSpot)
- Usage data for each account (export from platform analytics dashboard)
- Support ticket history for each account (export from support system, last 90 days)

### Steps

1. **Export renewal list**
   - Tool: HubSpot
   - Action: Filter deals by "Renewal Date = next 60 days" → export to CSV
   - Confirmation: CSV contains company name, ARR, renewal date, CSM name

2. **Pull usage data**
   - Tool: Platform analytics dashboard
   - Action: For each account in the CSV, note: active seats (vs. licensed), last login date, top 3 features used in last 30 days
   - Confirmation: Data recorded for all accounts (no blanks)

3. **Pull support ticket history**
   - Tool: Support system
   - Action: Filter tickets by account, last 90 days → note: ticket count, avg resolution time, any CSAT scores, any open tickets
   - Confirmation: Support summary recorded for all accounts

4. **Run AI risk analysis**
   - Tool: Claude (using the [Churn Risk Analysis prompt](../../customer-success/churn-risk-analysis.md))
   - Action: For each account, paste usage data + support summary into the prompt template → record risk level (Critical / High / Medium / Low)
   - Confirmation: Risk level recorded for all accounts

5. **Update HubSpot based on risk level**
   - **If Critical or High risk:**
     - Add tag: "Renewal Risk" to the account in HubSpot
     - Add a note with the AI risk summary
     - Send a Slack message to the account's AE: "@[AE name] — [Account] flagged as [risk level] for renewal on [date]. [1-sentence summary of primary risk driver]. Needs your attention."
   - **If Medium risk:**
     - Add a note in HubSpot with the AI risk summary
     - No Slack message required
   - **If Low risk:**
     - No action required

6. **Log completion**
   - Tool: Google Sheets (Renewal Triage Log)
   - Action: Record date run, number of accounts reviewed, number flagged as High/Critical
   - Confirmation: Row added to log

### Output / Deliverable
- HubSpot accounts updated with risk tags and notes
- AEs notified via Slack for all High/Critical accounts
- Triage log updated

### Quality Checks
- [ ] Every account renewing in <60 days has a risk level recorded
- [ ] Every High/Critical account has a HubSpot tag AND an AE Slack notification
- [ ] Triage log entry added

### Escalation Path
- If an account is Critical risk AND the AE does not respond to Slack within 24 hours, escalate to CS Manager
- If the AI output is ambiguous or the data is missing, flag the account as Medium risk and add a note: "Insufficient data — manual review needed"

### Revision History
- 2026-05-31 — Initial version
```

**Clarifying questions flagged:**
1. Which support system is used to pull ticket history? (Zendesk, Intercom, other?)
2. Is the Renewal Triage Log in a specific Google Sheet, or does one need to be created?

---

## When to Use

- Any time you're documenting a repeatable process for the first time
- When adding an AI step to an existing manual workflow
- Before training a new team member on a process
- During operational audits or when building a company knowledge base

## Limitations

- The prompt cannot fill in gaps — if your brain dump is missing steps, it will ask clarifying questions rather than invent steps.
- Review every generated SOP before publishing. AI-generated SOPs can miss implied context that's obvious to you but not to a new hire.
- Step numbering assumes a linear process. For branching workflows, use a flowchart (see the Playbooks section) instead of an SOP.
