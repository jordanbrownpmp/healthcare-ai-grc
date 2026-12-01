# Artifact 1: AI Inventory

*Tallowmere Health is a fictional organization. All data is synthetic or public.*

## The problem

Tallowmere Health (fictional) uses four AI systems across care management, clinical documentation, behavioral health intake and hiring:

1. Readmission risk model: flags recently discharged patients at high risk of readmission for care-management outreach.
2. Ambient AI scribe: drafts clinical notes from recorded visit audio for clinician review.
3. Behavioral health intake chatbot: collects intake answers and routes patients to a recommended level of care.
4. Resume-screening tool: scores job applicants against job descriptions.

No one has a single view of what these systems do, what data they touch, who reviews their outputs, or who gets hurt when they fail. An organization can't govern AI it hasn't inventoried, so this is a critical first step.

## What I produced

- [inventory.csv](inventory.csv): for each AI system, I documented its source, owner, purpose, data used, whether it handles protected health information (PHI), the decision it supports, who acts on it, human review, who is affected, main failure mode and a risk tier with reasoning.
- Lifecycle map of the readmission model *(coming soon)*
- Model card for the readmission model *(coming soon)*

## What I added beyond the standard approach

- I added a "main failure mode" column. Standard inventories ask whether a system is risky, not how it fails. The four systems here fail in different ways (missing people who need help, recording things inaccurately, routing people wrong), which is necessary information for determining risk, who has the potential to be affected, and an appropriate solution.
- I recorded how each system really works, not how it's supposed to. Every system has an intended process and a real one, shaped by staffing, workplace culture and workload. My answers reflect the real implementation. For example, the readmission model's outputs are reviewed only for flagged patients, so patients the model misses are never seen by anyone, and the review covers the wrong side of the risk.
- I didn't treat human review as a complete safeguard. Clinicians sign every AI-drafted note, but review weakens when drafts look finished (automation bias), and reviewers can't catch errors that match their own blind spots.

## With real access, I would

- Interview each system's business owner to confirm actual system utilization.
- Request vendor documentation (model cards, validation studies, bias testing results) for the three vendor tools.
- Check whether any other AI tools are in use without an owner or a record.

*Educational work, not an assurance opinion.*
