# Impact Assessments, Risk Register, and Decisions
*Tallowmere Health is a fictional organization. All data is synthetic or public. Last checked December 28, 2026*

## Problem

Artifact 1 rated four of Tallowmere's six AI systems High: the readmission risk model, the ambient AI scribe, the behavioral health intake chatbot, and the resume-screening tool. The tiering rubric requires a full impact assessment and a risk register entry for every High system, and an assessment within 90 days for a system already in use. The tiering document states how risky a system is. It doesn't say what could go wrong, how likely it is, who it would hurt, or what Tallowmere should do about it.

## Scenario assumptions
Tallowmere is a private Maryland health system that participates in Medicare. All four High systems are already in use, so the rubric's 90-day assessment deadline applies, and "go with conditions" means continuing with conditions. Ratings describe Tallowmere before any control is in place; ratings after controls are estimates. No vendor documentation was available for the three vendor tools.

## Method

1. Built probability and severity scales adapted from Healthcare Failure Mode and Effect Analysis (HFMEA). In this scale, probability is based on how often a model is likely to impact a person or their privacy, and severity is rated separately for patients, people outside patient care, and legal and organizational exposure.
2. Wrote an impact assessment for each High system, answering six questions: what decision it supports, who benefits, who could be harmed, which groups could be affected unequally, what laws apply, and whether affected people can find out about it or challenge its result.
3. Logged 16 risks in a register. Each is rated probability times its highest severity, has an owner and a control, and has an estimated rating after controls.
4. Made a decision for each system (go, go with conditions, or no-go), with conditions, owners, and risks accepted in writing.

## Framework alignment

- NIST AI Risk Management Framework: the impact assessments carry out Map, the ratings carry out Measure, and the controls and decisions carry out Manage.
- HFMEA (VA National Center for Patient Safety): the source of the probability and severity scales and the action threshold of 8.
- The tiering rubric and lifecycle map from artifact 1: the source of each system's tier and of the readmission model's risks.

## What I added beyond the standard approach
- I split severity three ways. HFMEA only rates harm to patients, so harm to job applicants and legal exposure would have dropped out. Each risk takes its highest severity, the same rule the tiering rubric uses.
- I rated probability by how often a failure reaches people at the model's real volume, not by its error rate. An AI model's errors are systematic, so one flaw repeats for everyone it affects.
- I added privacy harm to the patient severity scale, which HFMEA doesn't cover.
- I estimated each risk's rating after controls. That separates controls that prevent harm from controls that only catch it later, and shows whether a decision's conditions bring each risk below the action line.

## What I produced and found

- [Risk scales](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/risk-scales.md): how likely and how severe, on a 1 to 4 scale each.
- Impact assessments for the [readmission risk model](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/impact-assessment-readmission.md), [ambient AI scribe](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/impact-assessment-scribe.md), [behavioral health intake chatbot](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/impact-assessment-chatbot.md), and [resume-screening tool](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/impact-assessment-screener.md).
- [Risk register and decisions](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/risk-register-and-decisions.md): 16 risks, their controls, and a decision for each system.

What I found: Tallowmere's four High systems carry more risk than their controls can remove. Thirteen of sixteen risks require action, and five (R1, R5, R10, R12, R15) stay at that level with every control in place, so the organization must accept them in writing to proceed. The vendor review in [artifact 3](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/03-vendor-risk-assessment/findings-and-decision.md) later found the scribe can't block recording yet, so R9 stays at 8 until the vendor adds that step, and is also accepted in writing. Preventive controls can do most of the work. A recording block would cut the scribe's consent risk from 12 to 4, while a monthly note audit cuts note errors only from 12 to 9. Risk concentrates where staff act on a system's output, in Deploy and Use, which accounts for six of the sixteen risks. The resume screener is the only system that should stop immediately. Its disparate impact risk is the highest in the register at 16, and the undesirable outcome is likely occurring now, leaving applicants with no way to find out or appeal.

## Limitations and what I would do with real access
- Ratings after controls are estimates. They should be replaced with observed ratings once the controls have run.
- The probability and severity ratings are my judgment. In a real health system, consensus would require input from various departments at Tallowmere, such as Clinicians, HR, and Legal.
- Only the readmission model has a full lifecycle map. The other three systems' risks come from the inventory and rubric, so their lists are likely incomplete.
- The vendor tools were assessed without vendor documentation, such as error rates and bias testing. Artifact 3 will address this. Artifact 3 runs that review for the scribe's vendor, and its findings revise R9.
- Whether 42 CFR Part 2 applies to the chatbot is still open.
- With real access, I would compare past selection rates by group for the resume screener, check past readmissions by group, and confirm each rating with the system's business owner.

## Sources

- VHA National Center for Patient Safety (2021). Healthcare Failure Mode and Effect Analysis (HFMEA) Guidebook. https://patientsafety.va.gov/PATIENTSAFETY/docs/joe/HFMEA-Guidebook-January2021.pdf
- National Institute of Standards and Technology (2023). Artificial Intelligence Risk Management Framework (AI RMF 1.0). https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Artifact 1: AI inventory, tiering rubric, and lifecycle map. https://github.com/jordanbrownpmp/healthcare-ai-grc/tree/main/01-ai-inventory

*Educational work, not an assurance opinion.*
