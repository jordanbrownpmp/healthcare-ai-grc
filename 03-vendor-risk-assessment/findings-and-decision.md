# Findings, Contract Terms, and Decision

*The vendor and its answers are fictional.*

## Findings

Findings are ordered by severity, then by the artifact 2 rating of the risk each affects. The primary risk is R10: the accuracy of everything Ferncastle writes into the patient record, including drafted notes, problem-list entries and billing codes. Findings 1 and 3 concern it, and so do the error reporting and model update gaps in Finding 4. Finding 2 covers consent (R9), which ties R10 before controls and has the most severe possible harm.

| # | Finding | Severity | Artifact 2 risk (rating after controls) | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| 1 | Note accuracy is unproven. Ferncastle’s only accuracy study is its own and counts clinician edits rather than errors, so it can’t show how often notes leave out content or add content that wasn’t said. It offered no data on accuracy across accents and languages, the gap the scribe’s impact assessment identified. This is the review’s primary risk: R10 stays at 9 after controls, the highest of the three. | High | R10 (9) | Chief Medical Information Officer | Local test within 90 days |
| 2 | The consent safeguard artifact 2 relies on doesn’t exist. Ferncastle Notes reminds clinicians to get consent but doesn’t require it. Artifact 2 estimated R9 at 4 after controls on the assumption that recording would be blocked until consent is documented. With only the consent script and quarterly audits, R9 is estimated at 8 (probability 2, severity 4), which still requires action. | High | R9 (8, revised from 4) | Chief Medical Information Officer | Required consent step within 90 days of renewal |
| 3 | The product does more than draft notes, and its two extra features raise different risks. Billing code suggestions likely fall within FDA’s administrative support exclusion, but can lead to inaccurate claims if clinicians accept them without review. Problem-list suggestions propose diagnoses for the medical record, fall outside that exclusion, and Ferncastle’s FDA position doesn’t address them. The next section explains the difference. | Medium | R10 (9) | Chief Compliance Officer (billing codes); Chief Medical Information Officer (problem list) | Both features off before renewal |
| 4 | Tallowmere would learn about problems late. The business associate agreement sets no deadline for reporting suspected security incidents, there is no process for reporting harmful note errors, and model updates go live with no testing window. | Medium | R10 (9); R11 (3) | Chief Medical Information Officer | Contract terms 6 to 8 signed before renewal |
| 5 | Tallowmere’s data may be used beyond its care. De-identified data may be used to improve the product, transcripts are kept 30 days, and one outside company handling audio wasn’t disclosed. If Ferncastle is acquired, its obligations pass to the new owner with no notice to Tallowmere and no way out if data practices change. | Medium | R11 (3) | Privacy Officer | Contract terms 2 to 4, 12 and 13 signed before renewal |
| 6 | The security evidence is incomplete. The SOC 2 report is current but doesn’t cover the billing code feature, and Ferncastle provided no summary of its HIPAA security risk analysis. | Low | R11 (3) | Chief Information Security Officer | Contract term 9 signed before renewal |

## Why the two extra features are treated differently

Ferncastle described its product as one thing: administrative documentation software. Its two extra features need separate answers, because federal law treats them differently.

| Feature | What it does | FDA question | Main risk | What Tallowmere requires |
| --- | --- | --- | --- | --- |
| Billing code suggestions | Proposes billing codes from the visit for the clinician to accept | Likely excluded. FDA’s exclusion for administrative support of a health care facility covers “claims or billing information” ([FDA, section 520(o)(1)(A)](https://www.fda.gov/medical-devices/digital-health-center-excellence/step-2-software-function-intended-administrative-support-health-care-facility)). | Inaccurate claims if clinicians accept codes without checking them against the note. This is a coding compliance risk, not a device risk. | Evidence of how suggested codes are checked against coding rules, and a compliance review of a sample of suggestions before the feature is turned on |
| Problem-list suggestions | Proposes diagnoses for the patient’s problem list, which follows the patient into later care | Not covered by the administrative support exclusion. It can stay outside device rules if it meets FDA’s clinical decision support criteria, including that the clinician can independently review the basis for each suggestion ([FDA, 2026](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software)). Ferncastle links each drafted sentence to the transcript but hasn’t said whether problem-list suggestions show their basis. | A wrong diagnosis in the record shapes later care by clinicians who never heard the visit. | A written analysis of the feature against FDA’s clinical decision support criteria, reviewed by Tallowmere before the feature is turned on |

Drafting the note itself sits between the two. FDA hasn’t directly addressed ambient scribes, and its 2026 clinical decision support guidance applies enforcement discretion to certain clinical documentation tools whose output a clinician reviews. Because a clinician reviews and signs every draft, this review treats drafting as a lower regulatory concern and focuses the FDA question on problem-list suggestions.

## Contract terms required before renewal

| # | Term | Resolves |
| --- | --- | --- |
| 1 | A required consent step that blocks recording until consent is documented, delivered within 90 days, with Tallowmere’s right to end the contract if it isn’t | Finding 2; R9 |
| 2 | No use of Tallowmere data, including de-identified data, to train or improve products without written approval | Finding 5; R11 |
| 3 | Audio deleted when the note is complete; transcripts deleted within 7 days; backups included; deletion certified on request | Finding 5; R11 |
| 4 | A complete list of outside companies, including the speech recognition company; redacted copies of the business associate agreement with each, or a signed attestation where a copy can’t be shared; and 30 days’ notice before any change | Finding 5; R11 |
| 5 | Error rates reported each quarter, separately for left-out content and added content and by language, accent and interpreter use, and cooperation with Tallowmere’s local testing | Finding 1; R10 |
| 6 | Notice of suspected security incidents within 72 hours of discovery | Finding 4; R11 |
| 7 | A process for each side to report note errors that could harm patients, including error patterns Ferncastle sees across its customers, with joint review | Finding 4; R10 |
| 8 | A definition of material change covering speech recognition, the drafting model, note templates and new versions from the AI model provider; 30 days’ written notice before each; a test environment before release to clinicians; the option to stay on or return to the previous version; and a record of which version drafted each note | Finding 4; R10 |
| 9 | A current SOC 2 Type II report, or a bridge letter, each year, covering every feature in use, and a summary of the most recent HIPAA security risk analysis | Finding 6; R11 |
| 10 | A written analysis of the problem-list feature against FDA’s clinical decision support criteria, evidence that billing code suggestions are checked against coding rules, and notice if the product’s FDA status changes | Finding 3; R10 |
| 11 | Tallowmere’s right to audit, or to receive independent audit results on request | Findings 5 and 6; R11 |
| 12 | At contract end, written confirmation that the certificate of deletion covers copies held by every outside company, including the speech recognition company | Finding 5; R11 |
| 13 | A funding summary or financial statements; notice of any acquisition; the right to end the contract if a new owner won’t keep these terms; and certified deletion if Ferncastle stops operating | Finding 5; R11 |

## Vendor risk rating

Inherent risk: High. Ferncastle handles protected health information for about 140 clinicians and supports a system artifact 2 rated High.

Residual risk, once contract terms 1 to 13 and the conditions below are in place: Medium. R10 stays at 9, and R9 stays at 8 until the required consent step exists, so both remain above the action line and are accepted in writing.

## Decision

Decision: Continue with conditions, renewing the contract.

Why: Every finding has a workable fix, but none is in place yet. The primary risk is the accuracy of what Ferncastle writes into the record (R10). It stays at 9 even with every control in place, because audits catch errors only after a clinician signs them, so local testing and error reporting are the conditions that matter most. The consent gap (R9) has the worst possible harm, a felony under Maryland law, but a required consent step can be built, and the consent script lowers the risk until it is.

Conditions:

- Ferncastle signs contract terms 1 to 13 before renewal.
- The problem-list feature stays off until Tallowmere reviews Ferncastle’s analysis against FDA’s clinical decision support criteria. The billing code feature stays off until Tallowmere’s compliance office reviews a sample of its suggestions against the notes they came from.
- Tallowmere tests the product on its own visits within 90 days, including visits with interpreters and visits conducted in Spanish.
- The renewal term is 12 months, so the next decision follows the required consent step.

Accepted at approval: R10, estimated at 9 after controls, as already accepted in artifact 2’s scribe decision; and R9, estimated at 8 until the required consent step is delivered, accepted in writing by the business owner with the committee’s approval.

If Ferncastle won’t accept terms 1 to 3, the decision becomes no-go, and Tallowmere looks for another vendor before the pilot ends.

Changes to artifact 2: this review revises R9’s rating after controls from 4 to 8 until the required consent step exists, adds local testing to R10’s control, and adds contract terms 2 to 4, 6, 9, 12 and 13 to R11’s control.

## Sources

- Maryland Code, Courts and Judicial Proceedings § 10-402. https://mgaleg.maryland.gov/mgawebsite/laws/StatuteText?article=gcj&section=10-402
- 45 CFR § 164.410, Notification by a business associate. https://www.ecfr.gov/current/title-45/section-164.410
- U.S. Food and Drug Administration (2026). Clinical Decision Support Software: Guidance for Industry and FDA Staff. https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software
- Health Sector Coordinating Council (2026). Third-Party AI Risk and Supply Chain Transparency Guide. https://healthsectorcouncil.org/wp-content/uploads/2026/04/AI-Third-Party-Risk-Guide.pdf
- National Institute of Standards and Technology. AI RMF Core, Govern 6. https://airc.nist.gov/airmf-resources/airmf/5-sec-core/
- Artifact 2: risk register and decisions. https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/risk-register-and-decisions.md
- Evidence review. https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/03-vendor-risk-assessment/evidence-review.md
- U.S. Food and Drug Administration. Is the software function intended for administrative support of a health care facility? (section 520(o)(1)(A) of the FD&C Act). https://www.fda.gov/medical-devices/digital-health-center-excellence/step-2-software-function-intended-administrative-support-health-care-facility
