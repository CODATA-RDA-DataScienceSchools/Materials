---
title: "Research AI Lab — Templates"
subtitle: "Task specification · Permission design · Adaptation proposal · Reflection"
author: "Applied AI for Research · CODATA–RDA RDS Summer School 2026"
date: "Tuesday 17 November 2026 · Version 1.0 · Also available as Markdown files in ~/ralab/templates/"
---

# 1. Task specification (Lab 1) — `task_spec.md`

| Slot | Your entry | What it lets you check |
|---|---|---|
| Role and context | | Appropriate terminology |
| Task (one checkable operation) | | A single operation you can verify |
| Inputs | | Whether outside information was used |
| Constraints (scope) | | Scope violations |
| Evidence requirement | | Claim-level verification |
| Output format | | Mechanical checks |
| Uncertainty rule (e.g., "write NOT REPORTED if absent") | | Abstention |

Can every slot be checked against the output? If not, the specification is incomplete.

# 2. Permission design (Lab 4) — `permissions.md`

| Question | Your answer |
|---|---|
| Research task the assistant would support | |
| Tools it may use (name, purpose) | |
| Which tools are read-only? | |
| Permissions never granted (e.g., internet, write to data, send email) | |
| Maximum number of steps, and why | |
| Approval point 1: before which actions? | |
| Approval point 2: before which claims are released? | |
| What must be logged for accountability? | |
| Who is accountable for the output? | |

*Rule of thumb: if you would not give a new research assistant that permission on day one, do not give it to an agent.*

# 3. Adaptation proposal (Lab 5) — `adaptation.md`

**Name, discipline:**

**1. Research question** (from your own work):

**2. Decomposition**

| AI-assisted task | Check for that task | Researcher task (judgement) |
|---|---|---|
| | | |
| | | |

**3. Corpus**

| Item | Your answer |
|---|---|
| Document types | |
| Inclusion criteria | |
| Exclusion criteria | |
| Licences and permissions | |
| Metadata you will record per document | |
| Known gaps and biases (geography, language, period) | |

**4. Test questions** (at least three; at least one the system should refuse)

| # | Question | Expected behaviour (answer / qualify / abstain / correct premise) | Why |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 (should refuse) | | | |

**5. Evaluation:** how will you apply the Trust Lens, how many questions, who scores, and what counts as failure?

**6. Oversight design:** tools and permissions, approval points, logging.

**7. Data and ethics:** personal or sensitive data? FAIR considerations (identifiers, metadata, licences, versioning)? Who is accountable?

**8. Biggest risk and how you would detect it:**

# 4. Reflection (end of lab) — `reflection.md`

1. Where was your assistant trustworthy, and what is your evidence (run IDs)?
2. Where was it not trustworthy, and what caused it (stage and run ID)?
3. Which of the three things you listed in Lab 0 can you now check, and how?
4. Fixed workflow or agent for your own question, and why?
5. One word: what will you check first the next time an AI gives you a citation?
