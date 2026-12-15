# Impact Assessments, Risk Register, and Decisions
*Tallowmere Health is a fictional organization. All data is synthetic or public. Last checked December 14, 2026*
## Problem

Artifact 1 rated four of Tallowmere's six AI systems High: the readmission risk model, the ambient AI scribe, the behavioral health intake chatbot, and the resume-screening tool. The tiering rubric requires a full impact assessment and a risk register entry for every High system, and an assessment within 90 days for a system already in use. A tier says how risky a system is. It doesn't say what could go wrong, how likely it is, who it would hurt, or what Tallowmere should do about it.

## Method

1. Built probability and severity scales adapted from Healthcare Failure Mode and Effect Analysis (HFMEA). In this scale, probability is based on how often a model is likely to impact a person or their privacy, and severity is rated separately for patients, people outside patient care, and legal and organizational exposure.
2. Wrote an impact assessment for each High system, answering six questions: what decision it supports, who benefits, who could be harmed, which groups could be affected unequally, what laws apply, and whether affected people can find out about it or challenge its result.
3. Logged 16 risks in a register. Each is rated probability times its highest severity, has an owner and a control, and has an estimated rating after controls.
4. Made a decision for each system (go, go with conditions, or no-go), with conditions, owners, and risks accepted in writing.

## Framework alignment

- NIST AI Risk Management Framework: the impact assessments carry out Map, the ratings carry out Measure, and the controls and decisions carry out Manage.
- HFMEA (VA National Center for Patient Safety): the source of the probability and severity scales and the action threshold of 8.
- The tiering rubric and lifecycle map from artifact 1: the source of each system's tier and of the readmission model's risks.

## What I produced

- [Risk scales](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/risk-scales.md): how likely and how severe, on a 1 to 4 scale each.
- Impact assessments for the [readmission risk model](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/impact-assessment-readmission.md), [ambient AI scribe](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/impact-assessment-scribe.md), [behavioral health intake chatbot](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/impact-assessment-chatbot.md), and [resume-screening tool](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/impact-assessment-screener.md).
- [Risk register and decisions](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/risk-register-and-decisions.md): 16 risks, their controls, and a decision for each system.

## Sources

- VHA National Center for Patient Safety (2021). Healthcare Failure Mode and Effect Analysis (HFMEA) Guidebook. https://patientsafety.va.gov/PATIENTSAFETY/docs/joe/HFMEA-Guidebook-January2021.pdf
- National Institute of Standards and Technology (2023). Artificial Intelligence Risk Management Framework (AI RMF 1.0). https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Artifact 1: AI inventory, tiering rubric, and lifecycle map. https://github.com/jordanbrownpmp/healthcare-ai-grc/tree/main/01-ai-inventory

Last checked: December 14, 2026
