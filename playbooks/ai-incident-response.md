# Playbook: AI Tool Incident Response

## Purpose

When an AI tool your team depends on goes down or produces degraded output, the response needs to be fast and coordinated. This playbook defines how to detect, triage, communicate, and resolve AI tool incidents — and how to prevent the same incident from happening twice.

**Trigger:** AI tool outage, degraded performance, or unexpected output quality drop  
**End state:** Service restored; root cause documented; prevention measure in place  
**Owner:** AI Ops Lead  
**Applies to:** Any LLM API, AI workflow automation, or AI-integrated business tool

---

## Incident Severity Levels

Before responding, classify the incident. Severity determines response speed and escalation path.

| Level | Definition | Example | Response SLA |
|---|---|---|---|
| P1 — Critical | Core business process is completely blocked | LLM API down; all customer emails failing | Respond in 15 min; resolve or workaround in 2 hrs |
| P2 — High | Significant degradation; manual workaround exists but is painful | AI summaries failing; CSMs manually writing notes | Respond in 1 hr; resolve in 8 hrs |
| P3 — Medium | Minor degradation; most workflows unaffected | One prompt returning inconsistent output | Respond in 4 hrs; resolve in 48 hrs |
| P4 — Low | Cosmetic or non-blocking issue | Output format changed slightly; minor quality drop | Respond in 24 hrs; resolve in 1 week |

---

## Process Flow

```mermaid
flowchart TD
    A([Issue Detected]) --> B{How detected?}
    B -- Automated alert --> C[Acknowledge alert\nwithin 15 min]
    B -- User report --> D[Confirm issue is reproducible\nLog in incident tracker]
    C --> E[Classify severity: P1/P2/P3/P4]
    D --> E

    E --> F{P1 or P2?}
    F -- Yes --> G[Notify affected teams\nvia Slack immediately]
    F -- No --> H[Log issue; schedule fix\nwithin SLA]

    G --> I[Check provider status page]
    I --> J{Provider outage?}
    J -- Yes --> K[Activate manual fallback\nUpdate status page\nWait for provider fix]
    J -- No --> L[Investigate: our config,\nprompt, or integration issue]

    L --> M{Root cause found?}
    M -- Yes --> N[Deploy fix or workaround]
    M -- No --> O[Escalate to vendor support\nwith reproduction steps]
    O --> N

    K --> P{Provider restored?}
    P -- Yes --> N
    P -- No, SLA exceeded --> Q[Escalate: evaluate\nalternative provider]

    N --> R[Verify fix in staging\nthen production]
    R --> S{Issue resolved?}
    S -- No --> L
    S -- Yes --> T[Send all-clear notification\nto affected teams]

    T --> U[Write post-mortem\nwithin 24-48 hrs]
    U --> V[Update runbook with\nnew failure mode]
    V --> W([Incident Closed])

    H --> W
```

---

## Step-by-Step Response

### Phase 1: Detection and Classification (0–15 minutes)

**Step 1: Confirm the issue**
- Is it reproducible? Run the affected workflow manually.
- Is it isolated (one prompt, one workflow) or systemic (all AI calls failing)?
- Note the exact time the issue started

**Step 2: Check the provider status page**
- Anthropic: status.anthropic.com
- OpenAI: status.openai.com
- Check your workflow automation tool's status page (Zapier, Make, etc.)
- If a provider incident is posted and covers your symptoms → it's their problem, not yours

**Step 3: Classify severity** using the table above

**Step 4: Open an incident in your tracker**
- Title: `[P1] Claude API - all calls returning 500 errors - 2026-05-31 09:15`
- Assign to AI Ops owner
- Set SLA timer

---

### Phase 2: Notification (P1/P2 only)

**Within 15 minutes of classifying P1/P2, send a status message to affected teams:**

```
[AI INCIDENT - P1] 2026-05-31 09:20

What's happening: The Claude API is returning errors for all calls. All AI-assisted workflows (churn analysis, QBR prep, email generation) are currently unavailable.

Impact: CSMs cannot use AI-generated summaries. Manual fallback is in effect (see #ai-ops-runbooks for manual process links).

Status: Investigating. We'll update every 30 minutes.

Owner: [Your name]
Incident: [link to tracker]
```

Update every 30 minutes until resolved. Silence is worse than uncertainty.

---

### Phase 3: Investigation

**If it's NOT a provider outage:**

Work through this checklist:

- [ ] **API key** — Is it valid? Has it expired or been rotated?
- [ ] **Rate limits** — Are you hitting API rate limits? Check provider console.
- [ ] **Prompt changes** — Was the prompt edited recently? (Check version history)
- [ ] **Model deprecation** — Did the provider deprecate or change the model you're calling?
- [ ] **Payload changes** — Did an upstream system change the data format your prompt receives?
- [ ] **Integration config** — Did a no-code tool (Zapier, Make) update and break a step?
- [ ] **Cost limits** — Has a monthly spend cap been hit, cutting off API access?

**Reproduce the issue in isolation:** Call the API directly (outside your automation tool) with a minimal prompt. If it works there but not in your tool, the problem is in the integration layer, not the API.

---

### Phase 4: Workaround Activation (P1/P2)

While the fix is in progress, activate manual fallbacks:

| AI Workflow | Manual Fallback |
|---|---|
| Churn risk summaries | CSM reviews usage + support data manually; uses the scoring rubric in the [Health Scoring framework](../frameworks/customer-health-scoring.md) |
| QBR preparation | CSM uses the QBR outline template without AI generation |
| Onboarding emails | CSM uses base email templates; removes AI personalization |
| SOP documentation | Deferred until AI restored |

Document which accounts or tasks were affected during the outage — you'll need this for the post-mortem.

---

### Phase 5: Resolution and Verification

1. Deploy the fix or restore the provider connection
2. Test with a known-good prompt in staging first
3. Run 3–5 test calls in production with monitoring
4. Verify output quality (not just that the API is responding — check the output is correct)
5. Send all-clear notification to affected teams

**All-clear template:**
```
[RESOLVED] AI Incident 2026-05-31

What happened: Claude API was unavailable 09:15–11:42 due to an Anthropic infrastructure incident.

Impact: 2.5 hours of AI workflow downtime. 4 CSMs used manual fallback.

What we did: Activated manual fallback processes; monitored Anthropic status page; restored automated workflows upon provider confirmation.

Action items from this incident: [list from post-mortem]

Details: [link to post-mortem]
```

---

### Phase 6: Post-Mortem (within 48 hours)

Every P1 and P2 incident gets a post-mortem. Every time. Non-negotiable.

**Post-mortem template:**

```markdown
## Incident Post-Mortem: [Title]
**Date:** [incident date]
**Duration:** [start time] – [end time] ([X hours])
**Severity:** P[1/2]
**Author:** [name]

### What Happened (timeline)
[Bullet-point timeline from detection to resolution]

### Root Cause
[One paragraph. Not "the API was down" — what specifically caused it, and why didn't we catch it sooner?]

### Impact
- Teams affected: [list]
- Workflows blocked: [list]
- Duration of manual fallback: [X hours]
- Customer-visible impact: [Yes/No — if yes, describe]

### What Went Well
[2-3 things that worked — detection speed, communication, fallback activation]

### What Went Poorly
[2-3 honest gaps — slow detection, unclear ownership, missing fallback]

### Action Items
| Action | Owner | Due Date |
|---|---|---|
| [Specific prevention or improvement] | [Name] | [Date] |
```

---

## Prevention Measures

Build these into your AI Ops practice to reduce incident frequency and impact:

| Measure | What It Prevents | How to Implement |
|---|---|---|
| Provider status page monitoring | Slow detection of provider outages | Set up RSS or Slack alert for status.anthropic.com |
| Spend cap alerts | Silent outages when budget is hit | Set 80% and 100% budget alerts in provider console |
| Output quality monitoring | Degraded output that doesn't throw errors | Spot-check AI outputs weekly; log anomalies |
| Fallback documentation | Team paralysis during outages | Each AI workflow has a documented manual fallback |
| Model version pinning | Unexpected behavior from model updates | Specify exact model version in API calls, not "latest" |
| Staging environment | Breaking changes reach production | Test prompt changes in staging before deploying |

---

## Contacts and Resources

| Resource | Location |
|---|---|
| Anthropic status page | status.anthropic.com |
| OpenAI status page | status.openai.com |
| Internal incident tracker | [your tool — Linear, Jira, Notion] |
| AI workflow runbooks | [your internal link] |
| AI Ops owner | [name + Slack handle] |
| Backup AI Ops contact | [name + Slack handle] |
