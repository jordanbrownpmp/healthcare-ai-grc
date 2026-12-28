# Third-Party AI Vendor Risk Assessment

*Tallowmere Health is a fictional organization. All data is synthetic or public. Last checked December 28, 2026*

## Problem

Tallowmere’s ambient AI scribe comes from an outside vendor, so three of its artifact 2 risks depend on what the vendor does: whether recording is blocked until consent is documented (R9), how accurate its notes are (R10), and how it handles patient data (R11). The review centers on R10, because it stays the highest of the three after controls. Tallowmere is using the scribe under a pilot signed before its AI governance committee existed, and the renewal decision is due. This review tests each answer provided by the vendor and its supporting evidence before Tallowmere signs again.

## Scenario assumptions

Tallowmere is a private Maryland health system that participates in Medicare. The vendor, Ferncastle Health, and its product, Ferncastle Notes, are fictional, and so are its answers and evidence. About 140 clinicians use the scribe in primary care and outpatient specialty clinics.

## Method

1. Profiled the vendor and product, and named the artifact 2 risks the review must resolve.
2. Set Tallowmere’s minimum requirements for 12 domains before reviewing vendor answers, each tied to law, to an artifact 2 control, or to a stated Tallowmere policy.
3. Sent the vendor 12 questions, drawn from the Health Sector Coordinating Council’s third-party AI guide and the three artifact 2 risks, with question 12 added under Tallowmere policy.
4. Rated each answer on two things: how well the evidence backs it, and whether what it describes meets the matching minimum requirement.
5. Turned the gaps into findings, contract terms required before renewal, and a decision using artifact 2’s categories.

## Framework alignment

- Health Sector Coordinating Council, Third-Party AI Risk and Supply Chain Transparency Guide: the source of the questionnaire’s domains.
- NIST AI Risk Management Framework, Govern 6: policies for risks from third-party software, data and supply chains.
- The Joint Commission and Coalition for Health AI, Responsible Use of AI in Healthcare: reviewing a vendor’s testing, validation and bias assessments before deployment.
- HIPAA’s business associate rules: the baseline for data handling, outside companies and breach notice.

## What I produced and found

- [Vendor profile and scope](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/03-vendor-risk-assessment/vendor-profile.md)
- [Minimum requirements](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/03-vendor-risk-assessment/minimum-requirements.md)
- [Questionnaire and vendor responses](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/03-vendor-risk-assessment/questionnaire.md)
- [Evidence review](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/03-vendor-risk-assessment/evidence-review.md)
- [Findings and decision](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/03-vendor-risk-assessment/findings-and-decision.md)

What I found: the primary risk is R10, the accuracy of everything Ferncastle writes into the patient record, and Ferncastle couldn’t show it is controlled. It offered no data on accuracy across accents and languages, and its only accuracy study is its own. Its two extra features widen the risk in different ways: billing code suggestions raise coding compliance questions, while problem-list suggestions put diagnoses in the record and fall outside FDA’s administrative support exclusion. Overall, only one of the vendor’s 12 answers meets Tallowmere’s requirement with evidence; the other 11 fall short. The consent gap also undercuts artifact 2: the product reminds clinicians to get consent but doesn’t require it, so R9 stays at 8 after controls instead of 4. Tallowmere should renew only with conditions: 13 contract terms, both extra features off until each is reviewed, and local testing within 90 days.

## What I added beyond the standard approach

- I rated every answer twice: for the strength of its evidence and for whether it meets the requirement. A vendor can prove an answer that still falls short, as with its consent reminder and its business associate agreement, which sets no deadline for reporting suspected security incidents.
- I tied the review back to artifact 2’s register instead of treating it as a separate checklist, so the vendor’s answers changed a rating there.
- I checked a claim the market repeats: that ambient scribes are excluded from FDA regulation. The statute’s administrative support exclusion covers billing information but not clinical records, so I separated the product’s two extra features: billing code suggestions are a coding compliance question, and problem-list suggestions are an FDA question.

## Limitations and what I would do with real access

- The vendor, its answers and its evidence are fictional. A real review would read the SOC 2 report, the business associate agreement and the accuracy study in full.
- The contract terms are positions to negotiate, not terms a vendor has accepted.
- Ratings after controls are estimates, as in artifact 2.
- With real access, I would test the scribe on Tallowmere’s own visits, including visits with interpreters, and have legal review the contract terms and the vendor’s regulatory analysis.

## Sources

- Health Sector Coordinating Council (2026). Third-Party AI Risk and Supply Chain Transparency Guide. https://healthsectorcouncil.org/wp-content/uploads/2026/04/AI-Third-Party-Risk-Guide.pdf
- National Institute of Standards and Technology. AI RMF Core, Govern 6. https://airc.nist.gov/airmf-resources/airmf/5-sec-core/
- The Joint Commission and Coalition for Health AI (2025). Guidance on the Responsible Use of AI in Healthcare. https://digitalassets.jointcommission.org/api/public/content/dcfcf4f1a0cc45cdb526b3cb034c68c2
- Artifact 2: impact assessments, risk register, and decisions. https://github.com/jordanbrownpmp/healthcare-ai-grc/tree/main/02-impact-assessment
- U.S. Food and Drug Administration. Is the software function intended for administrative support of a health care facility? (section 520(o)(1)(A) of the FD&C Act). https://www.fda.gov/medical-devices/digital-health-center-excellence/step-2-software-function-intended-administrative-support-health-care-facility
- U.S. Food and Drug Administration (2026). Clinical Decision Support Software: Guidance for Industry and FDA Staff. https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software

*Educational work, not an assurance opinion.*
