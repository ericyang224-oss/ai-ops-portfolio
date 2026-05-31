# Playbooks

End-to-end operational workflows for Customer Success and AI Operations teams. Each playbook includes a process diagram, step-by-step instructions, and success metrics.

| Playbook | Trigger | Primary Owner |
|---|---|---|
| [AI-Assisted Onboarding](./ai-onboarding-playbook.md) | New customer signed | CSM |
| [AI Incident Response](./ai-incident-response.md) | AI tool outage or failure | AI Ops |

---

## Reading the Diagrams

Process flows are written in [Mermaid](https://mermaid.js.org/) and render natively on GitHub. Each diagram shows:
- **Rectangles** — actions (something a person does)
- **Diamonds** — decisions (branching logic)
- **Rounded rectangles** — automated steps (AI or system does it)
- **Parallelograms** — inputs or outputs (data flowing in/out)

---

## Playbook vs. SOP

**SOPs** (in the prompt library) describe *how to perform a single task* — they're the step-by-step recipe.

**Playbooks** describe *how a complete workflow runs from trigger to resolution* — they connect multiple tasks, people, tools, and decision points into a coherent operational flow.

A playbook might reference multiple SOPs as individual steps.
