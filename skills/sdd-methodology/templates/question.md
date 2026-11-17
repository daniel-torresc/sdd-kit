---
artifact: question
feature: [feature ID]
status: [draft | approved | superseded]
version: [version]
upstream: []
---

# Question: <feature name>

> States the question a decision item must settle, why it must be settled now, and how the answer will be judged.
> Once approved, it is the contract of the decision: the research works from it, the write-up compares the options on its criteria, and the fairness review judges the write-up against it.
> It frames the question, never the answer. It favours no option.

---

## 1. Question

State the question in one sentence, and the decision it settles.

- **Question:** [The question, in one sentence]
- **Settles:** [The decision the answer settles, and where it will be recorded: an ADR, the stack, the constitution, the product or architecture description]

---

## 2. Why Now

- **Blocks:** [What waits for the answer: roadmap items, features, other decisions]
- **Context:** [What makes the question come up now, with references to the project's files]

---

## 3. What Answered Means

State what the answer must establish to be useful. Someone reading the research report must be able to tell whether it does.

- [What the answer must establish]

---

## 4. Criteria

List what every option will be judged on. Each criterion traces to the project's files (the constitution, the product or architecture description, the stack) or to the human's answers. Every option is judged on all of them, with the same depth.

### CR-01: [Criterion]

- **Source:** [Where it comes from]
- **Weight:** [Must | Important | Nice to have]

Repeat for each criterion.

---

## 5. Constraints

List what limits the choice: technologies the human has fixed in the stack, budget, regulation, contracts, deadlines. Only real ones, each traceable to its source.

### CON-01: [Constraint]

- **Source:** [The human, a project file, or a regulation]

Repeat for each constraint.

---

## 6. Known Options

List the options already known, without ranking them. The research may find others, and may find that some are not viable.

- [Option]

---

## 7. Assumptions and Open Questions

Record what is assumed about the question, and what is still open about it. A question that changes what is being asked goes to the human before the question is approved.

### ASM-01: [Assumption]

- **Basis:** [Reason or available evidence]
- **Status:** [Unverified | Confirmed | Rejected]

### OQ-01: [Question]

- **Proposed default:** [Recommended answer, or TBD]
- **Status:** [Open | Resolved | Deferred]

---

## 8. Maintenance Guidelines

This document MUST stay aligned with what the human wants settled.

Bump `version` on every change made after the first approval. A change to the question, its criteria or its constraints MUST be approved again by the human, and research or a write-up built on the older version is checked again.

### Source of Truth

- This document is the canonical reference for what the decision must settle and how the answer is judged.
- The research report holds the evidence and the comparison of options.
- The decisions record holds the write-up, its fairness review's outcome, and the human's choice.
- The ADR records the decision once made; the foundational files it affects are updated in Document.

When information changes, update its authoritative source rather than maintaining competing copies across documents.
