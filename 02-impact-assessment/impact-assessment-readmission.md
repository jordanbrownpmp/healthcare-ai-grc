# Impact Assessment: Readmission Risk Model

The tiering rubric rated this model High, which requires a full impact assessment. Its risks (R1 to R8) and its decision are in the [risk register and decisions](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/risk-register-and-decisions.md).

| Question | Answer |
| --- | --- |
| What decision does the model support, and what happens without it? | It decides which recently discharged patients get a care management outreach call. Without it, care managers would choose patients by their own judgment or a simple checklist, such as diagnosis and prior admissions. This is a slower process without AI incorporation and lacks consistency when managed by different care managers. |
| Who benefits, and how? | Flagged patients: who get follow-up that can prevent a return to the hospital. Care managers: who get a ranked list instead of reviewing every discharge. Tallowmere: through fewer readmissions and lower readmission penalties under Medicare's Hospital Readmissions Reduction Program. |
| Who could be harmed, and how? | Patients the model misses (false negatives), who get no call and may be readmitted or worse. These patients could be missed because they fall just below the cutoff or have incomplete records. |
| Which groups could be affected unequally? | Patients with less access to care (uninsured or underinsured, no transportation, rural), patients who use more than one health system, and patients whose race or diagnosis is missing from their record. Because the model predicts readmission rather than need, groups with less access to care are likely under-flagged (label choice bias; analogous to Obermeyer et al., 2019). |
| What laws apply? | Section 1557 (45 CFR § 92.210(a)) and HIPAA; CRISP's permitted-use rules and Maryland's health information exchange regulations if outside data is used. The rubric rates regulatory exposure High. |
| Can affected people find out about the model or challenge its result? | No. Patients aren't told a model helps decide who gets a call, and an unflagged patient has no way to know they were passed over or to ask for review. The rubric rates vulnerability High. |

## Sources

- Obermeyer, Z., Powers, B., Vogeli, C., and Mullainathan, S. (2019). Dissecting racial bias in an algorithm used to manage the health of populations. Science, 366(6464), 447–453. https://www.science.org/doi/10.1126/science.aax2342
- 45 CFR § 92.210, Nondiscrimination in the use of patient care decision support tools. https://www.ecfr.gov/current/title-45/section-92.210
- U.S. Department of Health and Human Services. HIPAA for professionals. https://www.hhs.gov/hipaa/for-professionals/index.html
- Centers for Medicare & Medicaid Services. Hospital Readmissions Reduction Program. <https://www.cms.gov/medicare/payment/prospective-payment-systems/acute-inpatient-pps/hospital-readmissions-reduction-program-hrrp>
- CRISP permitted-use policies and Maryland's health information exchange regulations (COMAR 10.25.18), as cited in the lifecycle map. https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/01-ai-inventory/lifecycle-map.md
- Tiering rubric (artifact 1). https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/01-ai-inventory/tiering-rubric.md
