# Risk Register and Decisions

## Risk register

This register covers 16 risks across the four High systems. The readmission model's risks come from the lifecycle map in artifact 1; the other three systems' risks come from the inventory's failure modes and the tiering rubric's rationales. Every risk's lifecycle stage uses the NIST AI RMF stage names, so all four systems can be compared on one scale; the readmission model's controls also cite their row in the lifecycle map. Each risk is rated on the [risk scales](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/risk-scales.md): probability times the highest of its three severities, from 1 to 16. A rating of 8 or higher requires action.

| ID | System | Risk | Lifecycle stage (NIST AI RMF) | Who it affects | Probability | Severity: patients | Severity: people outside patient care | Severity: legal and organizational | Severity (highest) | Rating (probability × severity) | Rating after controls (estimated) | Owner | Control | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | Readmission risk model | The model predicts readmission, not need, so groups with less access to care are under-flagged (label choice bias). | Plan and Design | Patients with less access to care | 4 | 3 | 1 | 3 | 3 | 12 | 3 × 3 = 9 | Model owner | Write down what the model predicts (readmission) and what it stands in for (need for follow-up care), and have the governance committee approve that choice. After launch, compare flagged patients with who later needed care, by group, to see whether some groups are under-flagged (lifecycle rows 1 and 8). | Open |
| R2 | Readmission risk model | Readmissions at other health systems aren't counted, so patients who go elsewhere look low-risk. | Collect and Process Data | Patients who use more than one health system | 4 | 3 | 1 | 2 | 3 | 12 | 2 × 3 = 6 | Model owner | Add readmissions at other hospitals from CRISP, under a use case CRISP approves. Before launch, compare readmission rates with and without the outside data, by group, to see who was being missed (lifecycle row 2). | Open |
| R3 | Readmission risk model | Data cleaning drops payer code and patients with missing race or diagnosis, so the model learns less about some groups. | Collect and Process Data | Patients with incomplete records | 4 | 2 | 1 | 2 | 2 | 8 | 2 × 2 = 4 | Model owner | Every field or record dropped during data cleaning goes in a decision log that the committee reviews and signs. Before launch, check how many readmitted patients the model misses in each group, including patients with missing race or diagnosis (lifecycle row 3). | Open |
| R4 | Readmission risk model | Testing overstates performance (the same patients appeared in training and test data, results weren't broken out by group, and it wasn't checked on recent patients). | Build and Use Model; Verify and Validate | Readmitted patients the model misses | 3 | 3 | 1 | 2 | 3 | 9 | 2 × 3 = 6 | Model owner | Before training, the committee approves how the model will be tested: split by patient, not by hospital stay; results reported by group; and a final test on the most recent records. Someone independent of the build team runs that final test before launch (lifecycle row 4). | Open |
| R5 | Readmission risk model | The cutoff is set by care manager capacity, so patients just below it get no call. | Verify and Validate | Patients just below the cutoff | 4 | 3 | 1 | 3 | 3 | 12 | 3 × 3 = 9 | Director of Care Management | Before setting the cutoff, show how many readmitted patients each option would miss, by group. If staff capacity sets it, a named leader signs off on the misses. Each month, review a sample of patients just below the cutoff (lifecycle row 5). | Open |
| R6 | Readmission risk model | A missing or wrong score looks the same as "not flagged." | Deploy and Use | Patients with incomplete records at discharge | 3 | 3 | 1 | 2 | 3 | 9 | 1 × 3 = 3 | Chief Medical Information Officer | Before go-live, run the model in the background, without acting on its scores, to confirm it scores every discharge. After go-live, the screen warns staff when a score is missing, and any discharge without a score goes to care management (lifecycle row 6). | Open |
| R7 | Readmission risk model | Flagged patients aren't reached, and care managers defer to the score over their own judgment. | Deploy and Use | Hard-to-reach flagged patients; unflagged patients a care manager worries about | 4 | 2 | 1 | 1 | 2 | 8 | 3 × 2 = 6 | Director of Care Management | Write a contact protocol for flagged patients that includes interpreter services and repeat attempts for hard-to-reach patients. Care managers can add patients the model didn't flag. Each month, report the share of flagged patients reached, by group (lifecycle row 7). | Open |
| R8 | Readmission risk model | Retraining on outcomes the model influenced teaches it to stop flagging the patients it helped. | Operate and Monitor | Future patients like those it helped | 2 | 3 | 1 | 2 | 3 | 6 | 1 × 3 = 3 | Model owner | Record outreach for every flagged patient. When the model is retrained, use those records so patients whose readmission outreach prevented aren't treated as low-risk (lifecycle row 8). | Open |
| R9 | Ambient AI scribe | A visit is recorded without every party's consent, a felony under Maryland's Wiretap Act. | Deploy and Use | Patients and anyone else in the room; Tallowmere | 3 | 2 | 4 | 4 | 4 | 12 | 2 × 4 = 8 (was 1 × 4 = 4; revised by the [vendor review](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/03-vendor-risk-assessment/findings-and-decision.md)) | Chief Medical Information Officer | Clinicians get and document consent from everyone in the room before each recording. The vendor must add a step that blocks recording until consent is recorded, within 90 days of renewal (artifact 3, contract term 1). Each quarter, audit a sample of visits to confirm consent was documented. | Open |
| R10 | Ambient AI scribe | A note error, such as a missed allergy, is signed after a skim and enters the record. | Deploy and Use | Patients; clinicians who sign the notes | 4 | 3 | 3 | 3 | 3 | 12 | 3 × 3 = 9 | Chief Medical Information Officer | Each month, compare a sample of AI-drafted notes with the visit recordings to catch errors that clinicians signed. Within 90 days of renewal, test the scribe on Tallowmere's own visits, including visits with interpreters and visits in Spanish. The vendor reports error rates each quarter, separately for left-out and added content and by language, accent and interpreter use; reports error patterns it sees across its customers; and gives notice and a test window before model updates ([artifact 3](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/03-vendor-risk-assessment/findings-and-decision.md), contract terms 5, 7 and 8). | Open |
| R11 | Ambient AI scribe | The vendor's handling of audio and notes doesn't meet HIPAA requirements. | Collect and Process Data | Patients; Tallowmere | 2 | 3 | 1 | 3 | 3 | 6 | 1 × 3 = 3 | Chief Medical Information Officer | Review the business associate agreement before use to confirm the vendor's HIPAA obligations, including how long audio is kept. The vendor contract bars training on Tallowmere data without written approval; deletes audio once the note is complete and transcripts within 7 days; lists every outside company with its business associate agreement; requires notice of suspected security incidents within 72 hours; requires security evidence covering every feature in use; confirms deletion at exit covers outside companies; and protects Tallowmere if the vendor is sold or shuts down ([artifact 3](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/03-vendor-risk-assessment/findings-and-decision.md), contract terms 2–4, 6, 9, 12 and 13). | Open |
| R12 | Behavioral health intake chatbot | Someone in crisis is routed to the wrong level of care after hours, when no one reviews it. | Deploy and Use | People seeking behavioral health care | 3 | 4 | 1 | 3 | 4 | 12 | 2 × 4 = 8 | Director of Behavioral Health Access | When someone uses crisis language, the chatbot immediately connects them to a crisis line or a staff member, at any hour. Each week, staff review a sample of after-hours conversations to check where people were routed. | Open |
| R13 | Behavioral health intake chatbot | Routing differs by language or demographics, a possible Section 1557 violation. | Verify and Validate | Patients who speak other languages or belong to protected groups | 3 | 3 | 1 | 3 | 3 | 9 | 2 × 3 = 6 | Director of Behavioral Health Access | Before launch and each quarter, test whether the chatbot routes people differently by language or demographic group. Ask the vendor for its fairness testing results in the vendor risk assessment. | Open |
| R14 | Behavioral health intake chatbot | Substance use disorder records are handled without 42 CFR Part 2 protections. | Collect and Process Data | Patients with substance use disorder records | 2 | 3 | 1 | 3 | 3 | 6 | 1 × 3 = 3 | Director of Behavioral Health Access | Determine whether Part 2 applies to the chatbot's intake data. If it does, set up separate consent and handling rules for substance use records before the chatbot goes live. | Open |
| R15 | Resume-screening tool | Qualified applicants in protected groups are screened out (disparate impact). | Verify and Validate | Job applicants in protected groups | 4 | 1 | 4 | 3 | 4 | 16 | 2 × 4 = 8 | Chief Human Resources Officer | Before use and each quarter, compare the share of applicants advanced in each group to detect disparate impact. Ask the vendor for its bias testing results in the vendor risk assessment. | Open |
| R16 | Resume-screening tool | Rejected applicants are never reviewed and can't appeal. | Deploy and Use | Rejected applicants | 4 | 1 | 3 | 2 | 3 | 12 | 2 × 3 = 6 | Chief Human Resources Officer | Each month, a recruiter reviews a random sample of rejected applications to catch qualified people the tool screened out. Applicants are told AI is used and can request human review. | Open |

Ratings after controls are estimates, made before any control is in place. Each re-rates probability, then multiplies it by the highest severity, assuming the control works as written. Severity stays the same in every estimate, because none of these controls makes a failure less harmful once it happens; they make it less likely.

Controls that prevent a failure lower probability more than controls that catch it afterward. For example, blocking recording until consent is documented (R9) would drop the rating from 12 to 4, while a monthly audit of signed notes (R10) only drops it from 12 to 9. A risk still rated 8 or higher after controls needs a stronger control or a signed risk acceptance (see Decisions).

## Decisions

The business owner proposes a decision and the AI governance committee approves it, as the tiering rubric requires. Each decision is one of three:

| Decision | Meaning | When it fits |
| --- | --- | --- |
| Go | The system may be used as it is. | No risk is rated 8 or higher, or every such risk already has its control in place. |
| Go with conditions | The system may be used only once named controls are in place, by a set date. Risks Tallowmere chooses to live with are accepted in writing by an accountable person. | Risks rated 8 or higher have workable controls that aren't in place yet. |
| No-go | The system may not be used until something fundamental changes. | A risk rated 8 or higher has no workable control, or a control can't be in place before harm is likely. |

For a system already in use, "go with conditions" means continue with conditions: the conditions must be met within 90 days, with added monitoring until they are, and "no-go" means pausing the system. Every decision is reviewed at least once a year, and again whenever the system changes significantly.

### Readmission risk model

Decision: Continue with conditions.

Why: Seven of the model's eight risks are rated 8 or higher. Each has a workable control, but none is in place yet. Two risks stay at 9 even after controls (R1 and R5), so they also need written acceptance.

Conditions, to be met within 90 days:

| Risk | Rating now → after controls | Condition | Owner |
| --- | --- | --- | --- |
| R1 Label choice bias | 12 → 9 | Committee approves what the model stands in for; monitoring by group starts | Model owner |
| R2 Outside readmissions missing | 12 → 6 | CRISP data added under an approved use case | Model owner |
| R3 Records dropped in cleaning | 8 → 4 | Signed decision log; miss rate by group checked | Model owner |
| R4 Testing overstates performance | 9 → 6 | Testing rules approved; independent test on recent records | Model owner |
| R5 Cutoff set by capacity | 12 → 9 | Misses by group shown before the cutoff is set; monthly sample review | Director of Care Management |
| R6 Missing score looks like no flag | 9 → 3 | Missing-score warning and care management fallback live | Chief Medical Information Officer |
| R7 Flagged patients not reached | 8 → 6 | Contact protocol with interpreter services; monthly reach report by group | Director of Care Management |

Accepted at approval: R1 and R5, each estimated at 9 after controls, accepted in writing by the business owner with the committee's approval. R8 is rated 6, below the action line, so it needs no acceptance.

### Ambient AI scribe

Decision: Continue with conditions.

Why: Two of the scribe's three risks are rated 8 or higher. Recording without consent (R9) is a felony risk under Maryland law, and family members in the room make consent harder to get. Note errors (R10) stay at 9 after controls, because the audit catches errors only after they are signed and most patients don't read their notes.

Conditions, to be met within 90 days:

| Risk | Rating now → after controls | Condition | Owner |
| --- | --- | --- | --- |
| R9 Recording without consent | 12 → 8 (was 4; revised by the [vendor review](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/03-vendor-risk-assessment/findings-and-decision.md)) | Consent script and documented consent from everyone in the room before every recording, starting immediately; the vendor adds a step that blocks recording until consent is recorded, within 90 days of renewal | Chief Medical Information Officer |
| R10 Note errors signed | 12 → 9 | Monthly audit of AI-drafted notes against recordings, including visits with interpreters or patients who speak other languages; local test on Tallowmere's own visits within 90 days of renewal; vendor error rates reported each quarter under the vendor contract | Chief Medical Information Officer |

Accepted at approval: R10, estimated at 9 after controls, and R9, estimated at 8 until the vendor's required consent step is delivered, each accepted in writing by the business owner with the committee's approval.

### Behavioral health intake chatbot

Decision: Continue with conditions, during staffed hours only.

Why: A mishandled crisis (R12) is catastrophic, and after hours no one reviews the chatbot's routing or can be asked to. Routing may also differ by language or group (R13), a possible Section 1557 violation. R12 stays at 8 even after controls, because crisis detection can miss distress described indirectly.

Conditions, to be met within 90 days:

| Risk | Rating now → after controls | Condition | Owner |
| --- | --- | --- | --- |
| R12 Crisis misrouted | 12 → 8 | Crisis language routes immediately to a crisis line or staff member at any hour; weekly review of after-hours conversations | Director of Behavioral Health Access |
| R13 Routing differs by group | 9 → 6 | Routing tested by language and group before after-hours use resumes, then each quarter; vendor fairness results requested | Director of Behavioral Health Access |

Accepted at approval: R12, estimated at 8 after controls, accepted in writing by the business owner with the committee's approval.

### Resume-screening tool

Decision: No-go: pause.

Why: Disparate impact (R15) is rated 16, the highest in the register, and is likely happening now. Applicants can't find out AI is used or ask for a human review (R16), so harm will keep occurring before controls can be in place. That meets the No-go test.

Conditions to resume:

| Risk | Rating now → after controls | Condition | Owner |
| --- | --- | --- | --- |
| R15 Disparate impact | 16 → 8 | Past selection rates compared by group show no disparate impact; repeated each quarter; vendor bias results requested | Chief Human Resources Officer |
| R16 No review or appeal | 12 → 6 | Applicants told AI is used and able to request human review; monthly recruiter review of a sample of rejections | Chief Human Resources Officer |

Accepted at approval: none, because the tool is paused. Before it resumes, R15, estimated at 8 after controls, must be accepted in writing by the business owner with the committee's approval.

## Sources

- VHA National Center for Patient Safety (2021). Healthcare Failure Mode and Effect Analysis (HFMEA) Guidebook. https://patientsafety.va.gov/PATIENTSAFETY/docs/joe/HFMEA-Guidebook-January2021.pdf
- Tiering rubric (artifact 1). https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/01-ai-inventory/tiering-rubric.md
- Lifecycle map (artifact 1). https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/01-ai-inventory/lifecycle-map.md
