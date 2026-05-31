# AI Operations Tools Reference

A curated, opinionated guide to tools for AI Operations and Customer Success professionals. Organized by use case. Not exhaustive — focused on what's actually useful at SMB scale without deep engineering resources.

---

## LLM Providers

The core AI models you'll call directly or through tools.

| Provider | Top Model (2026) | Best For | Pricing Tier |
|---|---|---|---|
| Anthropic (Claude) | Claude Sonnet 4 | Complex analysis, nuanced CS workflows, long documents | Mid |
| OpenAI (GPT) | GPT-4o | General purpose, strong tool use, wide ecosystem integration | Mid |
| Google (Gemini) | Gemini 1.5 Pro | Document/spreadsheet heavy workflows; Google Workspace integration | Mid |
| Anthropic (Claude Haiku) | Claude Haiku 4 | High-volume, simple tasks (classification, extraction, short summaries) | Low |
| OpenAI (GPT-4o mini) | GPT-4o mini | High-volume, low-cost tasks | Low |

**Recommendation for most CS/AI Ops workflows:** Start with Claude Sonnet for quality, drop to Haiku for tasks that pass quality bar.

---

## No-Code Automation (Workflow Orchestration)

Connect AI to your existing tools without code.

| Tool | Best For | Learning Curve | Pricing |
|---|---|---|---|
| **Make.com** (formerly Integromat) | Complex multi-step workflows; most CRM integrations; good AI support | Medium | Free tier; $9/mo for basic |
| **Zapier** | Simple 2-3 step automations; huge app library; fastest to set up | Low | Free tier; $20/mo for AI steps |
| **n8n** | Technical users who want more control and self-hosting | High | Free (self-hosted); $20/mo cloud |
| **Relay.app** | AI-native workflows; good for CS use cases specifically | Low | $10/mo |

**Recommendation:** Make.com for most use cases. Zapier if you need something fast and simple. n8n if you have a technical co-pilot and want flexibility.

---

## CRM + CS Platforms

| Tool | Best For | AI Features (2026) |
|---|---|---|
| **HubSpot** | SMB → mid-market; strong automation; free tier available | AI email assistant, deal forecasting, contact enrichment |
| **Salesforce** | Enterprise; deepest customization; steep learning curve | Einstein AI (predictive scoring, auto-summaries) |
| **Gainsight** | CS-specific platform; health scoring built in; enterprise | AI-generated health scores, churn risk, playbook triggers |
| **ChurnZero** | Mid-market CS; good automation; easier than Gainsight | AI health scoring, engagement tracking |
| **Intercom** | Customer communication + CS hybrid; strong chat | Fin AI agent (support automation), conversation summaries |

**Recommendation for SMB AI Ops role:** HubSpot + a lightweight automation tool covers 80% of use cases without enterprise pricing.

---

## LLM Observability (Monitoring AI Costs + Quality)

Essential once you have more than 1-2 AI workflows in production.

| Tool | What It Does | Best For |
|---|---|---|
| **Helicone** | Logs all LLM calls; cost tracking; prompt versioning | Simple, fast setup; good for non-engineers |
| **LangSmith** | Full observability for LangChain-based workflows; tracing | Engineering-heavy teams |
| **Braintrust** | Evaluation and benchmarking; compare prompt versions | Teams iterating on prompt quality |
| **Anthropic Console** | Native usage dashboard for Claude API | Starting point; no setup required |
| **OpenAI Dashboard** | Native usage + cost tracking for OpenAI | Starting point for OpenAI users |

**Recommendation:** Start with your provider's native dashboard. Add Helicone once you need cross-provider visibility or detailed per-workflow cost tracking.

---

## AI-Augmented CS Tools

Purpose-built tools that layer AI onto specific CS workflows.

| Tool | Use Case | Notable Feature |
|---|---|---|
| **Gong** | Call recording + analysis; coaching | AI-generated call summaries, next steps, deal risk |
| **Chorus (ZoomInfo)** | Call intelligence; similar to Gong | Competitor — compare head-to-head if evaluating |
| **Grain** | Lightweight call recording + highlights | Much cheaper than Gong; good for SMB |
| **Otter.ai** | Meeting transcription + summaries | Lowest cost option; works across all meeting tools |
| **Kana** | CS-specific AI workflows | Newer entrant; watch |
| **Vitally** | CS platform + health scoring | Strong for SaaS CS teams |

---

## Prompt Management

Tracking and versioning your prompts as they evolve.

| Approach | Best For | Cost |
|---|---|---|
| **GitHub / Git** | Version control for prompt files; free; works for non-coders with basic Git knowledge | Free |
| **Notion database** | Non-technical teams; easy to search and update prompts | Existing Notion cost |
| **PromptLayer** | Dedicated prompt version control; connects to OpenAI/Anthropic | Free tier available |
| **LangSmith Hub** | Teams using LangChain | Included with LangSmith |

**Recommendation:** Start with a Notion database or a GitHub folder. Only add dedicated tooling if your prompt library grows beyond ~20 production prompts.

---

## Document and Data Processing

For workflows that involve processing PDFs, transcripts, spreadsheets, or other documents.

| Tool | What It Does |
|---|---|
| **Claude API (native)** | Process PDFs, images, long documents directly — no third-party needed |
| **Unstructured.io** | Parse complex documents (PDFs, HTML, Word) into clean text for LLM input |
| **Docparser** | Extract structured data from PDFs (forms, invoices, reports) |

---

## Building Your Stack: A Progression

Start simple and add complexity only when you have a specific reason.

**Stage 1: Manual + AI assist (first 30 days)**  
- Claude.ai or ChatGPT (browser) for prompt-based workflows  
- CRM you already have  
- Google Sheets for tracking  
- Cost: ~$0-$20/mo  

**Stage 2: Semi-automated (60-90 days)**  
- Claude API or OpenAI API for direct calls  
- Make.com or Zapier for automation  
- Provider dashboard for cost monitoring  
- Cost: ~$30-100/mo  

**Stage 3: Systematized (90+ days)**  
- Dedicated LLM observability (Helicone or similar)  
- Prompt versioning in Git or Notion  
- Defined incident response process  
- Team training and SOPs documented  
- Cost: ~$100-300/mo depending on volume  

---

## What to Avoid

**Avoid over-engineering early.** Zapier → Make.com → custom code is a natural progression. Don't build custom infrastructure for a workflow that runs 10 times a week.

**Avoid vendor lock-in on prompts.** Write prompts that work across models. Test on Claude; verify on GPT-4o. A prompt that only works on one model is a fragile dependency.

**Avoid "AI for everything."** The best AI Ops practitioners know which tasks benefit from AI and which don't. A human skimming a 3-line Slack message is faster than an AI summary of it.
