# Impact Assessment: Ambient AI Scribe

The tiering rubric rated this system High, which requires a full impact assessment. Its risks (R9 to R11) and its decision are in the [risk register and decisions](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/risk-register-and-decisions.md).

| Question | Answer |
| --- | --- |
| What decision does the model support, and what happens without it? | It drafts the clinical note from a recording of the visit. The clinician reviews, edits and signs it. Without it, clinicians type or dictate their own notes, often after clinic hours. |
| Who benefits, and how? | Clinicians: less time on documentation and more attention on the patient. Patients: more face-to-face time during the visit. Tallowmere: less clinician burnout and better retention. |
| Who could be harmed, and how? | Patients whose notes contain errors signed after a skim, such as a missed allergy or wrong medication. Anyone in the room recorded without consent. Patients whose audio or notes the vendor mishandles. Clinicians, who are responsible for errors in notes they didn't write. |
| Which groups could be affected unequally? | Patients who speak with an accent, speak a language other than English, or use an interpreter, where transcription errors are likely higher. Patients with speech differences. Visits with family members present, where getting everyone's consent is harder. |
| What laws apply? | Maryland's Wiretap Act (Courts and Judicial Proceedings § 10-402), which requires every party's consent to record. HIPAA, including a business associate agreement with the vendor. |
| Can affected people find out about the model or challenge its result? | Partly. Patients are asked for consent, so they know the tool is used. They can read their notes in the patient portal and request a correction under HIPAA's right to amend (45 CFR § 164.526). Most patients don't read their notes, so errors aren't likely to be caught this way. |

## Sources

- Maryland Code, Courts and Judicial Proceedings § 10-402. <https://mgaleg.maryland.gov/mgawebsite/laws/StatuteText?article=gcj&section=10-402>
- U.S. Department of Health and Human Services. Business associates. https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/index.html
- 45 CFR § 164.526, Amendment of protected health information. https://www.ecfr.gov/current/title-45/section-164.526
- Tiering rubric (artifact 1). https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/01-ai-inventory/tiering-rubric.md
