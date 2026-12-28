# Tallowmere’s Minimum Requirements for AI Vendors

Tallowmere sets these minimum requirements for any vendor whose AI product handles protected health information. The evidence review judges each answer against the requirement with the same number.

Each requirement names its source:

- Law: a legal minimum.
- Artifact 2: a control that Tallowmere’s own risk register relies on.
- Tallowmere policy: a standard set above the legal minimum, with the reason for it.

## 1. Data handling and retention

- Requirement: The vendor provides a written retention schedule covering every type of data, including backups. Audio is deleted once the note is complete, and transcripts and drafts are deleted within 7 days.
- Source: Tallowmere policy, following the Health Sector Coordinating Council’s due diligence questions on how data is stored and kept.
- Why: Seven days is long enough to fix a note error found at signing, and short enough to limit what a breach could expose.

## 2. Training and secondary use

- Requirement: The vendor doesn’t use Tallowmere data, including de-identified data, to train or improve any product without Tallowmere’s written approval.
- Source: Law and Tallowmere policy. Under HIPAA, a business associate may use protected health information only as its business associate agreement allows. Tallowmere’s policy is to allow no training use by default.
- Why: Patients consented to care, not to product development, and de-identified data can sometimes be traced back to the patient.

## 3. Outside companies

- Requirement: The vendor lists every outside company that receives Tallowmere data, has a business associate agreement with each one, and gives 30 days’ notice before adding or changing one.
- Source: Law and Tallowmere policy. HIPAA requires a business associate to get the same protections from any subcontractor that handles protected health information. The 30-day notice is Tallowmere policy.
- Why: Tallowmere can’t assess a company it doesn’t know about, and notice gives it time to object.

## 4. Security evidence

- Requirement: The vendor provides an independent security assessment, such as a SOC 2 Type II report, covering a period that ended within the last 12 months, or a bridge letter covering the gap. The assessment covers every feature Tallowmere uses. The vendor also provides a summary of its most recent HIPAA security risk analysis, including when it was done and the status of the risks it found.
- Source: Law and Tallowmere policy. HIPAA requires every business associate to conduct a security risk analysis, but doesn’t require a particular outside audit; the independent assessment is Tallowmere policy.
- Why: An independent assessment is evidence; a vendor’s statement that it is “HIPAA compliant” is not, because no official HIPAA certification exists.

## 5. Accuracy and made-up content

- Requirement: The vendor discloses error rates from a documented evaluation, including content left out and content the model added that wasn’t said, and supports Tallowmere’s own testing on its visits.
- Source: Artifact 2 (R10’s control) and the Joint Commission and Coalition for Health AI guidance, which recommends reviewing a vendor’s testing and validating tools locally.
- Why: A vendor’s own study shows how the product works on the vendor’s chosen visits, not on Tallowmere’s.

## 6. Accuracy across accents and languages

- Requirement: The vendor reports error rates by language, accent and interpreter use.
- Source: Artifact 2 (the scribe’s impact assessment) and the Joint Commission and Coalition for Health AI guidance, which recommends requesting vendor bias data.
- Why: The impact assessment identified patients with accents, other languages or interpreters as most likely to get inaccurate notes.

## 7. Consent support

- Requirement: The product blocks recording until consent from everyone present is documented.
- Source: Law and artifact 2. Maryland’s Wiretap Act requires every party’s consent to record, and artifact 2’s rating for R9 after controls assumes this block exists.
- Why: A reminder depends on a busy clinician remembering every time; a required step doesn’t.

## 8. Model updates

- Requirement: The vendor defines a material change to cover any change to the speech recognition, the drafting model or the note templates, including a new model version from an outside provider. It gives 30 days’ written notice before each one, lets Tallowmere test the change on sample visits before it reaches clinicians, lets Tallowmere stay on or return to the previous version if accuracy drops, and records which model version drafted each note.
- Source: Tallowmere policy, following NIST AI RMF Govern 6 on risks from third-party software.
- Why: A model update can change accuracy without any change on Tallowmere’s side, and without a version record Tallowmere can’t trace an error to the update that caused it.

## 9. Incidents and breaches

- Requirement: The vendor reports suspected security incidents within 72 hours of discovery and breaches no later than HIPAA’s 60-day limit, and both sides report note errors that could harm patients.
- Source: Law and Tallowmere policy. HIPAA sets 60 days as the latest a business associate may report a breach; 72 hours and error reporting are Tallowmere policy.
- Why: Sixty days is a legal ceiling, not a target. Tallowmere may have its own notice duties to patients, and it can’t start on them until it knows.

## 10. FDA status

- Requirement: The vendor provides a written analysis of each feature’s FDA status and notifies Tallowmere if that status changes.
- Source: Tallowmere policy, based on FDA’s administrative support exclusion and its clinical decision support guidance.
- Why: Features that go beyond drafting notes may not fall under the same exclusion, as findings-and-decision.md explains.

## 11. Exit and deletion

- Requirement: When the contract ends, the vendor deletes all Tallowmere data, including backups, within 90 days and certifies the deletion.
- Source: Law and Tallowmere policy. HIPAA requires a business associate agreement to provide for returning or destroying protected health information at the end of the contract. The 90-day window and certificate are Tallowmere policy.
- Why: Without a deadline and proof, Tallowmere can’t confirm its patients’ data is gone.

## 12. Financial stability and change of control

- Requirement: The vendor provides evidence of financial stability, such as audited financial statements or a summary of its funding and how long it can operate on it. The contract gives Tallowmere notice of any acquisition, the right to end the contract if the new owner won’t keep its terms, and deletion of Tallowmere’s data, with a certificate, if the vendor stops operating.
- Source: Tallowmere policy.
- Why: A venture-funded vendor can be sold or shut down mid-contract. Ferncastle holds recordings and transcripts of patient visits, and a new owner could have different data practices, including training models on them.

## Sources

- 45 CFR § 164.502(e), Disclosures to business associates. https://www.ecfr.gov/current/title-45/section-164.502
- 45 CFR § 164.504(e), Business associate contracts. https://www.ecfr.gov/current/title-45/section-164.504
- 45 CFR § 164.410, Notification by a business associate. https://www.ecfr.gov/current/title-45/section-164.410
- Maryland Code, Courts and Judicial Proceedings § 10-402. https://mgaleg.maryland.gov/mgawebsite/laws/StatuteText?article=gcj&section=10-402
- Health Sector Coordinating Council (2026). Third-Party AI Risk and Supply Chain Transparency Guide. https://healthsectorcouncil.org/wp-content/uploads/2026/04/AI-Third-Party-Risk-Guide.pdf
- The Joint Commission and Coalition for Health AI (2025). Guidance on the Responsible Use of AI in Healthcare. https://digitalassets.jointcommission.org/api/public/content/dcfcf4f1a0cc45cdb526b3cb034c68c2
- National Institute of Standards and Technology. AI RMF Core, Govern 6. https://airc.nist.gov/airmf-resources/airmf/5-sec-core/
- U.S. Food and Drug Administration. Is the software function intended for administrative support of a health care facility? https://www.fda.gov/medical-devices/digital-health-center-excellence/step-2-software-function-intended-administrative-support-health-care-facility
- U.S. Food and Drug Administration (2026). Clinical Decision Support Software. https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software
- 45 CFR § 164.308(a)(1)(ii)(A), Risk analysis. https://www.ecfr.gov/current/title-45/section-164.308
