# Prompt Library

A curated collection of production-ready prompts for Customer Success and AI Operations teams. Each prompt is designed to be copy-paste usable with minor variable substitution.

## Organization

### Customer Success
| Prompt | Use Case |
|---|---|
| [Churn Risk Analysis](./customer-success/churn-risk-analysis.md) | Synthesize CRM signals into a churn risk summary |
| [QBR Preparation](./customer-success/qbr-prep.md) | Auto-generate QBR talking points from account data |
| [Onboarding Email Series](./customer-success/onboarding-email-series.md) | Personalized onboarding sequences from customer context |
| [Escalation Summary](./customer-success/escalation-summary.md) | Fast triage write-ups for support escalations |

### AI Operations
| Prompt | Use Case |
|---|---|
| [Vendor Evaluation](./ai-operations/vendor-evaluation.md) | Score and compare AI tool vendors consistently |
| [SOP Documentation](./ai-operations/sop-documentation.md) | Turn messy processes into structured SOPs |

---

## Prompt Format

Every prompt in this library follows the same structure:

```
## Context
What problem this solves and who uses it.

## Prompt Template
The actual prompt — copy this, fill in [VARIABLES].

## Example Input / Output
A worked example showing realistic input and expected output.

## When to Use
Specific trigger conditions or workflow stage.

## Limitations
What this prompt does NOT handle well.
```

---

## Design Principles

1. **Specific over generic** — narrow prompts outperform broad ones. Each prompt here solves one well-defined task.
2. **Variables are explicit** — `[VARIABLE_NAME]` placeholders are always UPPERCASE and bracketed so they're easy to find and replace.
3. **Output format is specified** — every prompt tells the model what format to return (bullet list, table, paragraph, etc.) to make downstream use predictable.
4. **Role context is set** — prompts include a system-level role so the model calibrates tone and expertise appropriately.
