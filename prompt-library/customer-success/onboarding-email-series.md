# Prompt: Onboarding Email Series

## Context

Generic onboarding emails get ignored. Personalized emails — referencing the customer's actual use case, industry, and stated goals — drive 2–3x higher click-through and faster time-to-value. This prompt generates a 4-email onboarding sequence tailored to a specific account.

**Who uses it:** CSMs, CS Ops, Onboarding Specialists  
**When:** Account is newly signed; use before Day 1 kickoff  
**Input source:** Sales handoff notes, signed order form, kickoff call transcript or notes

---

## Prompt Template

```
You are a Customer Success Manager writing a personalized onboarding email sequence for a new B2B SaaS customer. Your tone is warm, direct, and helpful — not salesy. You already sold them; now your job is to make them successful.

**Customer context:**
- Company: [ACCOUNT_NAME]
- Industry: [INDUSTRY]
- Primary use case: [WHAT THEY BOUGHT THE PRODUCT TO DO]
- Key stakeholders: [CHAMPION NAME + TITLE], [EXECUTIVE SPONSOR NAME + TITLE if known]
- Team size using the product: [NUMBER OF USERS]
- Stated goals from sales call: [PASTE GOALS — 2-3 bullet points]
- Go-live date: [TARGET DATE]
- Potential challenges noted in sales handoff: [ANY RED FLAGS OR COMPLEXITY]

**Product context:**
- Product name: [PRODUCT NAME]
- The #1 thing new customers must do in Week 1 to see value: [FIRST VALUE ACTION]
- The most common mistake new customers make: [COMMON PITFALL]

---

Write a 4-email onboarding sequence:

**Email 1 — Welcome (send: Day 0, same day as contract sign)**
Goal: Warm handoff from sales, set expectations, build confidence. 
Include: Introduction, what happens next, one concrete action they can take today.

**Email 2 — Getting Started (send: Day 2)**
Goal: Drive the first value action. Remove friction.
Include: Reference their specific use case, link to the most relevant resource, anticipate one question they probably have.

**Email 3 — Check-in (send: Day 7)**
Goal: Surface blockers before they become problems.
Include: Ask one specific question about their progress, offer two concrete ways to get help.

**Email 4 — Early Win (send: Day 14)**
Goal: Reinforce momentum, celebrate progress, preview next milestone.
Include: Reference a metric or outcome they should have by now, tee up the 30-day check-in call.

Format each email with:
- Subject line (A/B option if helpful)
- Body (3–5 short paragraphs)
- Call to action (one per email, clearly stated)

Keep each email under 150 words. Customers are busy.
```

---

## Example Output (abbreviated)

**Email 1 — Welcome**

Subject: Welcome to [Product] — here's what happens next

Hi [Champion],

Excited to have [Company] on board. I'm [Name], your CSM, and I'll be your main point of contact from here.

Here's what the next two weeks look like: we'll kick off on [date], get your team set up in the first week, and have you running [use case] before your 30-day mark.

One thing you can do right now: forward the invite I just sent to the [number] team members you want on the platform. Early access = faster ramp.

I'll be in touch Thursday with your getting-started guide. Questions before then — just reply.

[Name]

*CTA: Forward the platform invite to your team.*

---

**Email 3 — Check-in (Day 7)**

Subject: Quick check-in — how's [use case] going?

Hi [Champion],

One week in — how are things going with [first value action]?

Two questions:
1. Have you been able to [specific milestone they should have hit]?
2. Any blockers we should clear before your team is fully up and running?

Two fastest ways to get help: [link to help docs] or reply here and I'll jump on a 15-min call this week.

[Name]

*CTA: Reply with one word — "smooth," "stuck," or "questions" — and I'll take it from there.*

---

## When to Use

- Every new account, without exception
- Customize depth of personalization based on ARR — high-touch accounts get more bespoke emails
- If using a CRM sequence tool (HubSpot, Salesloft), load these as templates and auto-trigger on contract sign date

## Limitations

- These are starting templates. Add 1–2 account-specific details per email before sending — reference their industry challenge, their champion's name, their specific use case.
- Do not auto-send these without human review. One wrong variable ruins the personalization effect.
- Email 4 timing may need adjustment for longer or shorter onboarding periods.
