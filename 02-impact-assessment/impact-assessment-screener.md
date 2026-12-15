# Impact Assessment: Resume-Screening Tool

The tiering rubric rated this system High, which requires a full impact assessment. Its risks (R15 and R16) and its decision are in the [risk register and decisions](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/02-impact-assessment/risk-register-and-decisions.md).

| Question | Answer |
| --- | --- |
| What decision does the model support, and what happens without it? | It scores and ranks applications and screens out those below a cutoff before a recruiter sees them. Without it, recruiters review every application or use basic filters, such as a required license. |
| Who benefits, and how? | Recruiters: fewer applications to read for high-volume roles. Hiring managers: faster shortlists. Tallowmere: faster hiring for hard-to-fill roles. |
| Who could be harmed, and how? | Qualified applicants screened out without a person ever seeing their application. Tallowmere, if it loses good candidates or faces discrimination claims. |
| Which groups could be affected unequally? | Applicants in protected groups (race, sex, age, disability), if the tool learned from past hiring patterns. Applicants with employment gaps, such as caregivers and people with disabilities. Applicants whose names, schools or zip codes act as stand-ins for race. |
| What laws apply? | Title VII of the Civil Rights Act, including disparate impact. The Age Discrimination in Employment Act and the Americans with Disabilities Act. Maryland's Fair Employment Practices Act. |
| Can affected people find out about the model or challenge its result? | No. Applicants aren't told AI screens their application, and a rejected applicant can't ask for a human review. |

## Sources

- Title VII of the Civil Rights Act of 1964. U.S. Equal Employment Opportunity Commission. https://www.eeoc.gov/statutes/title-vii-civil-rights-act-1964
- Age Discrimination in Employment Act of 1967. U.S. Equal Employment Opportunity Commission. https://www.eeoc.gov/statutes/age-discrimination-employment-act-1967
- Americans with Disabilities Act of 1990, Title I. U.S. Equal Employment Opportunity Commission. <https://www.eeoc.gov/statutes/titles-i-and-v-americans-disabilities-act-1990-ada>
- Maryland Fair Employment Practices Act, Maryland Code, State Government Title 20. <https://law.justia.com/codes/maryland/state-government/title-20/subtitle-6/>
- Tiering rubric (artifact 1). https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/01-ai-inventory/tiering-rubric.md
