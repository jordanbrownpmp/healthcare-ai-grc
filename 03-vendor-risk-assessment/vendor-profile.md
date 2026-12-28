# Vendor Profile and Scope

*The vendor and its answers are fictional.*

Tallowmere’s ambient AI scribe comes from Ferncastle Health, a fictional vendor. Artifact 2 rated the scribe High and decided to continue it with conditions. Each of its three risks depends on Ferncastle: R9’s rating after controls assumes the product blocks recording until consent is documented, R10’s control needs Ferncastle’s error rates, and R11 is Ferncastle’s own HIPAA handling. R10 is the primary focus, because it stays the highest of the three after controls.

| Item | Detail |
| --- | --- |
| Vendor | Ferncastle Health (fictional). Founded 2021, about 180 staff, venture-funded. |
| Product | Ferncastle Notes, an ambient AI scribe. |
| What it does | Records the visit through an app on the clinician’s phone, transcribes it, and drafts a note in the electronic health record for the clinician to review, edit and sign. |
| Features beyond drafting | Suggests billing codes and updates to the patient’s problem list from the conversation. The two raise different questions. Billing code suggestions likely fall within FDA's exclusion for administrative support, which covers "claims or billing information" ([FDA, section 520(o)(1)(A)](https://www.fda.gov/medical-devices/digital-health-center-excellence/step-2-software-function-intended-administrative-support-health-care-facility)), so their main risk is coding compliance. Problem-list suggestions propose diagnoses for the medical record, which that exclusion doesn't cover, so whether they're regulated depends on FDA's clinical decision support criteria ([FDA, 2026](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software)). Findings-and-decision.md explains the difference. |
| Data it handles | Visit audio, transcripts, draft and signed notes, and patient identifiers, all protected health information. |
| Hosting | Ferncastle’s own cloud environment on a major cloud provider. The drafting model comes from an outside AI company. |
| Use at Tallowmere | About 140 clinicians in primary care and outpatient specialty clinics. |
| Contract status | In use under a 12-month pilot agreement signed before the AI governance committee existed. The renewal decision is due, which is when this review takes place. |
| Review level | Full review necessary. Ferncastle handles protected health information and supports a system artifact 2 rated High. |
| Health record access | Writes draft notes for clinician signature, and reads visit details and the patient’s problem list. It can propose billing codes and problem-list updates for a clinician to accept, but can’t file them itself. Expansive PHI access. |
| Business owner | Chief Medical Information Officer. |

## Scope

In scope means what this review examines and rates: the vendor’s own practices and the product Tallowmere uses. Out of scope means related risks this review doesn’t assess, either because another artifact already covers them or because they belong to a different vendor.

In scope:

- How the vendor handles, keeps, shares and secures data
- Whether customer data trains its models
- Outside companies that touch the data
- Note accuracy, including across accents and languages
- How the product supports consent
- How model updates are tested and released
- Reporting of security incidents, breaches and note errors
- FDA status
- What happens to the data if Tallowmere leaves
- The vendor’s financial stability, and what happens to the contract and data if it is sold or shuts down

Out of scope:

- Tallowmere’s own consent workflow and staff training
- The electronic health record vendor

## Artifact 2 risks this review must resolve

| Risk | Artifact 2 rating (now) → (after controls) | What this review must establish |
| --- | --- | --- |
| R9 Recording without consent | 12 → 4 | Whether the product can block recording until consent is documented. The artifact 2 rating after controls assumes it can. |
| R10 Note errors signed | 12 → 9 | The vendor’s error rates, how they differ across accents and languages, and what keeps the model from adding content that wasn’t said. |
| R11 Vendor HIPAA handling | 6 → 3 | Whether the business associate agreement, data retention, training use, outside companies and security evidence meet HIPAA. |

Ratings are artifact 2’s original estimates, the ones this review tests. Finding 2 in findings-and-decision.md revises R9’s rating after controls from 4 to 8.

## Sources

- Artifact 2: risk register and decisions. https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/risk-register-and-decisions.md
- U.S. Food and Drug Administration. Is the software function intended for administrative support of a health care facility? (section 520(o)(1)(A) of the FD&C Act). https://www.fda.gov/medical-devices/digital-health-center-excellence/step-2-software-function-intended-administrative-support-health-care-facility
- U.S. Food and Drug Administration (2026). Clinical Decision Support Software: Guidance for Industry and FDA Staff. https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software
