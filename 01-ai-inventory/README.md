## AI Inventory, Tiering Rubric, and Lifecycle Map

*Tallowmere Health is a fictional organization. All data is synthetic or public. Last checked December 6, 2026*

## The problem

Tallowmere Health (fictional) uses six AI systems across care management, clinical documentation, behavioral health intake, hiring, operating room scheduler, and a supply forecaster:

1. Readmission risk model: flags recently discharged patients at high risk of readmission for care-management outreach.
2. Ambient AI scribe: drafts clinical notes from recorded visit audio for clinician review.
3. Behavioral health intake chatbot: collects intake answers and routes patients to a recommended level of care.
4. Resume-screening tool: scores job applicants against job descriptions.
5. Operating room scheduling optimizer: proposes how operating room time is allocated
6. Supply demand forecaster: forecasts how much of each medical-surgical supply to order

No one has a single view of what these systems do, what data they touch, who reviews their outputs, or who gets hurt when they fail. An organization can't govern AI it hasn't inventoried, so this is a critical first step. Once systems are inventoried, they need to be rated, so the riskiest get attention first.

## Scenario assumptions

Tallowmere is a private Maryland health system that participates in Medicare, so Section 1557 and Maryland's all-party consent law apply. Each rating also depends on how the system is actually used, for example who reviews which outputs. These facts are listed in the rubric's scenario assumptions. If one changes, the rating may change.

## Method
1. Inventory each system: its type, owner, purpose, data, the decision it supports, who acts on it, whether a person reviews it, the laws that apply, and how it fails.
2. Rate each system Low, Medium or High on five criteria: clinical impact, autonomy, vulnerability of the people affected, reversibility and regulatory exposure. A system's tier is its highest rating, so one serious risk can't be averaged away.
3. Justify every rating with a one-line rationale for transparency.
4. Map the highest-risk system Tallowmere builds itself, the readmission model, through its lifecycle, to find where risk enters and which controls would catch it.

## Framework alignment

Each criterion is anchored to an existing framework, and the binding laws are kept separate from benchmarks. Full list with links in the rubric.

- Clinical impact: IMDRF's software risk framework (N12, N81)
- Autonomy: human-in-, on- and out-of-the-loop, as defined by Australia's Digital Transformation Agency
- Vulnerability: Section 1557's protected characteristics
- Reversibility: Canada's Algorithmic Impact Assessment and AHRQ's harm scale
- Regulatory exposure: HIPAA, Section 1557, FDA clinical decision support guidance, 42 CFR Part 2, Maryland's Wiretap Act and Title VII, with OMB M-25-21 and the EU AI Act as benchmarks only
- Lifecycle: NIST AI Risk Management Framework, AI lifecycle (Figure 2)

## What I produced and found

- [inventory.csv](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/01-ai-inventory/inventory.csv): for each AI system, I documented its type, source, owner, purpose, data used, whether it handles protected health information (PHI), the decision it supports, who acts on it, human review, who is affected, applicable requirements, main failure mode, and its risk tier with the criteria that set it.
- [tiering-rubric.md](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/01-ai-inventory/tiering-rubric.md): the rubric, ratings for all six systems, and a rationale for every rating.
- [lifecycle-map.md](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/01-ai-inventory/lifecycle-map.md): the readmission model followed through nine stages based on NIST's AI lifecycle, with where risk enters, who it reaches, and preventive and detective controls at each stage.

What I found: four of the six inventory systems rate High, but for different reasons. The reason, not the tier, determines the fix. The readmission model and the resume screener are High mainly because the people they miss are never reviewed. The scribe is High because note errors can cause serious harm and recording patients requires every party's consent. The chatbot is High on every criterion because it routes people who may be in crisis, with no human review after hours, so a wrong route can cause lasting harm. The operating room scheduler and supply forecaster rated Medium and Low because they don't make clinical decisions and their outputs are reviewed before anyone acts on them; the operating room scheduler is Medium only because patients can't see why their surgery is delayed. That spread shows the rubric separates systems.

## What I added beyond the standard approach

- I added a "main failure mode" column, borrowing from failure mode analysis. Basic inventories often record whether a system is risky, not how it fails. The four systems here fail in different ways (missing people who need help, recording things inaccurately, routing people wrong), which is necessary information for determining risk, who has the potential to be affected, and an appropriate solution.
- I recorded how each system really works, not how it's supposed to. Every system has an intended process and a real one, shaped by staffing, workplace culture and workload. My answers reflect the real implementation. For example, the readmission model's outputs are reviewed only for flagged patients, so patients the model misses are never seen by anyone, and the review covers the wrong side of the risk.
- I didn't treat human review as a complete safeguard. Clinicians sign every AI-drafted note, but review weakens when drafts look finished (automation bias), and reviewers can't catch errors that match their own blind spots.The rubric builds this in: review that's skimmed or rubber-stamped counts as Medium, not Low, and autonomy is rated by the part of the system that gets the least review.
- I checked that the rubric separates systems, not just flags them: Tallowmere's six systems range from High to Low, and I recorded which criteria set each tier so two High systems can still be compared.

## Limitations and what I would do with real access

- Reversibility combines permanence, severity and detection, so it pushes systems to High more often than the other criteria.
- The vulnerability rule, which raises the rating for groups with documented unequal outcomes, didn't change any rating here and is untested.
- I come from healthcare programs and grants, not clinical practice. The clinical ratings need a clinician's review.
- Some sources are still marked "to verify" in the rubric.
- Interview each system's business owner to confirm actual system utilization.
- Request vendor documentation (model cards, validation studies, bias testing results) for the three vendor tools.
- Check whether any other AI tools are in use without an owner or a record.

## Sources

Full source lists are in each file: the rubric's [framework anchors](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/01-ai-inventory/tiering-rubric.md#framework-anchors) and [regulatory exposure sources](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/01-ai-inventory/tiering-rubric.md#regulatory-exposure-sources), and the [lifecycle map's sources](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/01-ai-inventory/lifecycle-map.md#sources). Key sources:

- IMDRF, Software as a Medical Device risk categorization framework (N12, 2014; N81, 2025): the basis for rating clinical impact.
- National Institute of Standards and Technology (2023), AI Risk Management Framework (AI RMF 1.0), Figure 2: the lifecycle stages in the lifecycle map.
- Obermeyer, Z., Powers, B., Vogeli, C., & Mullainathan, S. (2019). Dissecting racial bias in an algorithm used to manage the health of populations. Science, 366(6464), 447–453: evidence for the vulnerability rule and the lifecycle map's label choice risk.
- Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014). Diabetes 130-US Hospitals for Years 1999–2008 [Dataset]. UCI Machine Learning Repository: the stand-in training data for the lifecycle map.

*Educational work, not an assurance opinion.*
