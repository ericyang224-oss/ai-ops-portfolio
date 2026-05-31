# AI Operations Glossary

A reference glossary for AI Operations and Customer Success professionals. Terms are defined for practitioners — not researchers — with emphasis on how each concept applies in business contexts.

---

## A

**Agent / AI Agent**  
An LLM-powered system that can take actions (run code, call APIs, browse the web, send messages) to complete a multi-step goal, not just generate text. Distinct from a simple chatbot because it acts on the world, not just responds.  
*CS/Ops relevance:* AI agents can autonomously run churn analyses, update CRM records, or draft and queue emails — but require careful guardrails to avoid unintended actions.

**API (Application Programming Interface)**  
A way for software systems to communicate. In AI Ops, the LLM API is the connection between your workflows/tools and the AI provider's model.  
*CS/Ops relevance:* Calling the Claude or OpenAI API directly gives you more control and lower cost than using consumer-facing AI tools — but requires some technical setup.

**Agentic workflow**  
A series of AI-driven steps where each step's output feeds the next, with the model making decisions along the way. Contrasted with a single prompt → response.  
*Example:* Pull CRM data → analyze churn risk → if high risk, draft save email → if low risk, log health score and stop.

---

## B

**Batch processing**  
Running many AI calls at once (not in real-time) to reduce cost and manage throughput. Most providers offer a batch API with 50% cost reduction vs. real-time calls.  
*When to use:* Any workflow where the user doesn't need an instant response — weekly triage, bulk email generation, background analysis.

---

## C

**Context window**  
The maximum amount of text (input + output) an LLM can process in a single call. Measured in tokens.  
*Why it matters:* If you try to send more text than the context window allows, the call will fail or truncate. For CS workflows, this rarely matters (most prompts are small). For document analysis workflows, it's a real constraint.

**Prompt caching**  
A provider feature that lets you mark part of a prompt as "cacheable" — if the same prefix is sent on subsequent calls, you pay 80–90% less for those tokens.  
*When to use:* System prompts, shared context documents, or any part of a prompt that stays the same across many calls.

---

## F

**Few-shot prompting**  
Including examples of the desired output inside the prompt itself, so the model learns the format and style from the examples rather than just instructions.  
*Example:* Including 2–3 example churn risk summaries in the prompt template so the model matches the format exactly.  
*Use it when:* The output format is very specific and instructions alone don't produce consistent results.

**Function calling / Tool use**  
A feature where you tell the model what external tools or functions it can call (e.g., "look up this account in HubSpot," "send this Slack message"), and the model decides when to call them.  
*CS/Ops relevance:* Enables AI agents to take real actions in your systems, not just generate text.

---

## G

**Guardrails**  
Rules or filters applied to AI inputs or outputs to prevent harmful, incorrect, or off-brand responses. In AI Ops, guardrails ensure AI workflows don't send wrong information to customers or take unintended actions.  
*Examples:* Human review before sending AI-drafted emails; output validation that checks for required fields before logging to CRM; rate limits on automated actions.

---

## H

**Hallucination**  
When an LLM generates confident-sounding but factually incorrect information. Not a bug — it's an inherent property of how LLMs work.  
*How to manage:* Never let AI output customer-facing facts without human review. Use AI for synthesis, drafting, and analysis — verify specific facts (dates, figures, commitments) against authoritative sources.

**Handoff (in agentic workflows)**  
The moment when control passes from one agent, tool, or human to another. Designing clean handoffs is one of the most important (and often neglected) parts of workflow design.

---

## L

**LLM (Large Language Model)**  
The underlying technology behind AI tools like Claude, ChatGPT, and Gemini. Trained on vast amounts of text to predict and generate language. Not a database — it doesn't "look things up." It generates based on patterns learned during training.

**LLM Ops (LLMOps)**  
The operational practice of managing LLM-based systems in production: model selection, prompt versioning, cost monitoring, output quality tracking, incident response. The AI equivalent of DevOps.

---

## M

**Model**  
The specific AI system you call. Different models have different capabilities, speeds, and costs. Selecting the right model for the right task is a core AI Ops skill.  
*Current landscape (2026):* Claude Opus (most capable, highest cost), Claude Sonnet (balanced), Claude Haiku (fast, cheap, good for simple tasks).

**Multi-modal**  
An AI model that can process multiple types of input — text, images, audio, documents. Relevant for workflows that involve screenshots, PDFs, or voice transcripts.

---

## O

**Orchestration**  
The coordination of multiple AI calls, tools, and data sources into a coherent workflow. An orchestration layer (like Make.com, n8n, or custom code) manages the flow of data between steps.

**Output validation**  
Checking that an AI-generated output meets quality requirements before using it — format is correct, required fields are present, content makes sense. Essential for automated workflows.

---

## P

**Prompt**  
The instruction you send to an LLM. Everything the model knows about your task comes from the prompt (plus its training). Quality of prompt is the primary driver of output quality.

**Prompt engineering**  
The practice of designing and iterating on prompts to reliably get high-quality outputs. More craft than science — involves testing, iteration, and understanding how models respond to different instruction styles.

**Prompt versioning**  
Tracking changes to prompts over time, like version control for code. Critical for AI Ops because a prompt change can silently change output quality for all calls using that prompt.  
*Minimum viable approach:* Keep a changelog file for each production prompt with date, change description, and reason.

---

## R

**RAG (Retrieval-Augmented Generation)**  
A technique where relevant documents or data are retrieved from a database and injected into the prompt, giving the model access to information beyond its training data.  
*CS/Ops relevance:* Enables AI tools to answer questions about your specific product, customers, or policies — not just general knowledge.

**Rate limiting**  
Provider-imposed caps on how many API calls you can make per minute/day. If you exceed limits, calls fail. Design workflows with rate limits in mind, especially for batch operations.

---

## S

**Structured output**  
When an LLM is instructed (or forced by the provider) to return output in a specific format — usually JSON. Makes AI output reliably machine-readable and easier to use downstream.  
*Use it when:* Output will be logged to a system, parsed by code, or needs to match a specific schema.

**System prompt**  
The behind-the-scenes instruction that sets the model's role, tone, and behavioral rules before the user's message. In AI Ops workflows, the system prompt is where you define the persona, output format, and constraints.  
*Example:* "You are a Customer Success analyst. Return only structured JSON. Do not hedge or add caveats."

---

## T

**Temperature**  
A parameter that controls how creative vs. deterministic the model's output is. Higher temperature = more varied, creative responses. Lower temperature = more consistent, predictable responses.  
*For CS/Ops workflows:* Use low temperature (0.0–0.3) for analysis and structured outputs; higher temperature (0.7–1.0) for creative writing like email drafts.

**Token**  
The unit of text that LLMs process and price. Roughly: 1 token ≈ ¾ of a word. "Hello, how are you?" ≈ 6 tokens.  
*Why it matters:* API costs are calculated per token. Longer prompts and longer outputs cost more.

**Tool use**  
See *Function calling*.

---

## Z

**Zero-shot prompting**  
Asking the model to perform a task with no examples — just instructions. Works for most business tasks. Contrast with *few-shot prompting*.
