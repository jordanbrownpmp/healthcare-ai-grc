# Impact Assessment: Behavioral Health Intake Chatbot

The tiering rubric rated this system High, which requires a full impact assessment. Its risks (R12 to R14) and its decision are in the [risk register and decisions](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/risk-register-and-decisions.md).

| Question | Answer |
| --- | --- |
| What decision does the model support, and what happens without it? | It asks people seeking behavioral health care intake questions and routes them to a level of care, such as a crisis line, an urgent appointment or a routine appointment. After hours, no staff member reviews its routing. Without it, intake staff screen people by phone during business hours. |
| Who benefits, and how? | People seeking care: intake at any hour, without a phone call, which some find easier. Intake staff: fewer routine screenings. Tallowmere: faster access and shorter waits. |
| Who could be harmed, and how? | Someone in crisis who is routed to a routine appointment, especially after hours. People routed to the wrong level of care because of their language or how they describe symptoms. People whose substance use information is handled without Part 2 protections. |
| Which groups could be affected unequally? | People with limited English. People who describe distress indirectly or in culturally specific terms. People with substance use disorders, whose records carry extra protections. |
| What laws apply? | Section 1557 (45 CFR § 92.210(a)) if routing differs by group. HIPAA. 42 CFR Part 2 if the program is covered. |
| Can affected people find out about the model or challenge its result? | Partly. Users know they are talking to a chatbot (Tallowmere discloses this). They may not know it decides their level of care, and after hours there is no way to ask a person to review the routing. |

## Sources

- 45 CFR § 92.210, Nondiscrimination in the use of patient care decision support tools. https://www.ecfr.gov/current/title-45/section-92.210
- U.S. Department of Health and Human Services. HIPAA for professionals. https://www.hhs.gov/hipaa/for-professionals/index.html
- 42 CFR Part 2, Confidentiality of substance use disorder patient records. https://www.ecfr.gov/current/title-42/part-2
- Tiering rubric (artifact 1). https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/01-ai-inventory/tiering-rubric.md
