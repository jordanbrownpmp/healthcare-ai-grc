# Tiering Rubric

*Tallowmere Health is a fictional organization; see the scenario assumptions below.*

Each system is rated Low, Medium or High on every criterion, and its overall tier is its highest rating, so one serious risk can't be averaged away.

## Rubric

| Criterion | Low means… | Medium means… | High means… |
| --- | --- | --- | --- |
| Clinical impact: how directly the output affects patient care | The output is non-clinical, informs decisions in serious or non-serious situations, or drives decisions in non-serious situations (IMDRF category I). | The output informs decisions in critical situations, drives decisions in serious situations, or treats or diagnoses in non-serious situations (IMDRF category II). | The output drives decisions in critical situations, or treats or diagnoses in serious or critical situations (IMDRF categories III–IV). |
| Degree of autonomy: how much the system acts without a person checking | Meaningful human-in-the-loop review: "In HITL, a human will review inputs and outputs and make the final decision."¹ Review only counts when the reviewer can, and realistically does, change the outcome. | Human-on-the-loop: the system "operates autonomously while supervised by a human who holistically monitors the system and intervenes when needed."¹ Also nominal human-in-the-loop review, where a reviewer skims or rubber-stamps outputs. | Human-out-of-the-loop: the system "operates fully autonomously and makes decisions independently without human interaction."¹ Also partial coverage: any meaningful set of outputs that gets no human review. |
| Vulnerability of people affected | People affected can readily notice the outcome (for example, no outreach call or a rejection) and get it reviewed in time to matter, and they have an alternative pathway (another clinician, an appeal or human review). | People affected have limited ability to notice the outcome or get it reviewed, or face barriers or delays in reaching an alternative pathway. | People affected cannot notice the outcome or get it reviewed, or have no timely alternative pathway. |
| Reversibility: how serious and lasting harm is, and whether it can be caught and undone | Harm from a wrong output is temporary and fully reversible, and it is detected quickly, before it affects the person. | Harm from a wrong output is reversible, but only with extra effort (such as further treatment or a reconsidered decision), or it is detected later, at a routine checkpoint such as the next encounter or review. The harm is temporary. | Harm from a wrong output is permanent or serious (severe harm or death on the AHRQ Common Formats Harm Scale), or there is no routine point at which it would be detected. |
| Regulatory exposure: which laws are triggered, and how heavily | No legal regime is triggered beyond ordinary business obligations: no protected health information and no legally protected decision. A failure would carry little legal consequence. | A general regime is triggered, such as HIPAA for protected health information or employment discrimination law, but it doesn't target this AI use. A failure could bring a complaint, an audit or required corrective action. | A law specifically targets this kind of AI use or decision (for example, Section 1557's rule on patient care decision support tools, or FDA rules if the software is a medical device), several regimes impose added or conflicting duties on this use, or there is criminal exposure (for example, Maryland's all-party consent law for recorded conversations). A failure could bring enforcement action, lawsuits or risk to federal funding. |

Vulnerability rule: if the people affected include groups for whom there is evidence that this type of tool has produced unequal outcomes (by race, color, national origin, sex, age or disability, the characteristics protected under Section 1557), raise the vulnerability rating one tier. A rating already at High stays High. Each use must cite the evidence and say whether it is direct (this type of tool) or analogous (a related tool, with the reason it applies). For example, Obermeyer et al., 2019, studied a cost-based care-management algorithm, so it is analogous evidence for a readmission model. The raised rating stays until Tallowmere's own monitoring shows no disparity for that group.

¹ Australian Government Digital Transformation Agency, "AI agentic addendum: key terms," [digital.gov.au](https://www.digital.gov.au/policy/ai/ai-agentic-addendum-key-terms).

## What each tier triggers

- High: full impact assessment and risk register entry before use, monitoring of results by group, and at least annual review. A system already in use gets the assessment within 90 days, with added monitoring until it is done.
- Medium: impact assessment before major changes, and periodic review.
- Low: inventory entry, reviewed again if the system's use changes.

Legal obligations apply regardless of tier: for example, Section 1557's ban on discrimination through patient care decision support tools (§ 92.210(a)) does not wait for a High rating. Each system's business owner proposes its ratings; the AI governance committee approves the tier and hears challenges.

## Ratings

| System | Clinical impact | Autonomy | Vulnerability | Reversibility | Regulatory | Tier | Criteria that set the tier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TH-AI-01 Readmission risk model: in-house model that scores recently discharged patients; care managers call the patients it flags for follow-up. | Medium | High | High | High | High | High | Autonomy, vulnerability, reversibility, regulatory |
| TH-AI-02 Ambient AI scribe: vendor tool that records visit audio and drafts the clinical note; the clinician edits and signs it. | Low | Medium | Medium | High | High | High | Reversibility, regulatory |
| TH-AI-03 Behavioral health intake chatbot: vendor chatbot that asks patients intake questions and recommends a level of behavioral health care; staff review its recommendations during business hours. | High | High | High | High | High | High | All criteria |
| TH-AI-04 Resume-screening tool: vendor tool that scores job applicants; recruiters review the top-ranked applicants for interviews. | Low | High | High | High | Medium | High | Autonomy, vulnerability, reversibility |
| TH-AI-05 Operating room scheduling optimizer: vendor tool that proposes how operating room time is allocated, based on historical case lengths; schedulers approve the final schedule. | Low | Low | Medium | Low | Low | Medium | Vulnerability |
| TH-AI-06 Supply demand forecaster: vendor tool that forecasts how much of each medical-surgical supply to order, based on aggregate usage data; buyers place the orders. | Low | Low | Low | Low | Low | Low | All criteria |

## Scenario assumptions

- Tallowmere: a private Maryland health system that receives federal funding such as Medicare, which makes it a Section 1557 covered entity.
- Readmission risk model: care managers review only the patients it flags; nobody reviews the patients it doesn't flag. The lifecycle map uses a public dataset of patients with diabetes as a stand-in for its training data.
- Ambient AI scribe: clinicians sign every note but usually skim it, and Tallowmere doesn't routinely audit notes.
- Behavioral health intake chatbot: staff review its recommendations during business hours only. Whether it receives records from a substance use disorder program is undecided; that decides whether 42 CFR Part 2 applies.
- Resume-screening tool: recruiters review only the top-ranked applicants.
- Operating room scheduling optimizer: uses de-identified case lengths, and schedulers check and regularly change the proposed schedule.
- Supply demand forecaster: uses aggregate usage data, and buyers check each order against stock levels.

## Rationales

### TH-AI-01 Readmission risk model

- Clinical impact: Medium. The score drives the decision to offer follow-up care management, rather than just informing it, for recently discharged patients, a serious but not critical situation (IMDRF category II). How severe a missed flag could be is rated under reversibility.
- Autonomy: High. Patients who are not flagged never get reviewed, which means there is a large population that never receives human oversight for the system's decision.
- Vulnerability: High. Patients who never receive the follow-up care likely do not realize what resources they are not provided access to.
- Reversibility: High. No routine checkpoint catches a missed flag; it surfaces only if the patient gets sick enough to return, and a preventable readmission is itself serious harm.
- Regulatory: High. Section 1557 (45 CFR § 92.210) covers patient care decision support tools used in clinical decision-making; a score that decides who gets follow-up care management likely qualifies, so § 92.210(a) bars Tallowmere from discriminating through it, and § 92.210(b)–(c), in force since May 1, 2025, require reasonable efforts to identify and reduce that risk. HIPAA also applies to the patient data it uses. (Assumes Tallowmere receives federal funding such as Medicare, which makes it a covered entity.)

### TH-AI-02 Ambient AI scribe

- Clinical impact: Low. Only used in note-taking during the session. Informs diagnosis and treatment, but does not determine diagnosis and treatment.
- Autonomy: Medium. Nominal review, because clinicians usually skim notes for errors rather than doing a thorough review.
- Vulnerability: Medium. Patients may or may not have access or ability to read the notes, limiting their ability to self-advocate and see errors.
- Reversibility: High. A note error, such as a missed allergy or a wrong medication, can cause serious harm, and it is caught only at a later visit, if at all.
- Regulatory: High. Maryland's Wiretap Act (Courts & Judicial Proceedings § 10-402) requires every party's consent before a conversation is recorded, and violations are felonies, so being informed isn't enough: each patient, and anyone else in the room, must agree. HIPAA also applies, since the audio and notes are patient data and the vendor needs a business associate agreement.

### TH-AI-03 Behavioral health intake chatbot

- Clinical impact: High. It drives triage by recommending a level of behavioral health care, and intake can include people in crisis, a critical situation (IMDRF category III).
- Autonomy: High. There is partial coverage, where review isn't happening after hours when there are no staff or when the hospital is understaffed, and humans may feel the need to rush decisions and rely on systems.
- Vulnerability: High. Patients can't tell the routing was wrong, and while they could still call 988 or go to an emergency room, reaching another path takes time they may not have in a crisis.
- Reversibility: High. Sending someone in crisis to the wrong level of care isn't reliably caught quickly.
- Regulatory: High. It recommends a level of care, so Section 1557's rule on patient care decision support tools likely applies (§ 92.210(a); see the readmission note on (b)–(c)). HIPAA covers the intake answers, and 42 CFR Part 2 applies if it handles records from a substance use disorder program. Because it is aimed at patients rather than clinicians, the FDA may treat it as a medical device; confirm against the January 2026 clinical decision support guidance.

### TH-AI-04 Resume-screening tool

- Clinical impact: Low. Does not directly impact clinical care, although long-term clinical care outcomes could be impacted by discriminatory hiring practices that are configured to select candidates who may not best serve the patient population.
- Autonomy: High. No one is reviewing the resumes that were filtered out, only the ones filtered in.
- Vulnerability: High. For the candidates filtered out, they have no avenue to address this and no way to know they were filtered out without human review.
- Reversibility: High. A rejection could in principle be reconsidered, but no routine step ever catches a qualified applicant who was screened out.
- Regulatory: Medium. Title VII bars hiring practices that produce unequal outcomes by race, sex or other protected traits, even without intent (disparate impact); the ADA and age discrimination law also apply. Executive Order 14281 directs federal agencies to deprioritize disparate-impact enforcement, but it can't change the law, so applicants can still sue. Maryland has no AI-specific hiring rule beyond its 2020 law on facial recognition in interviews (Labor and Employment § 3-717). Its general anti-discrimination law still applies, and in September 2026 the governor directed state agencies to issue guidance on how it covers AI in hiring.

### TH-AI-05 Operating room scheduling optimizer

- Clinical impact: Low. This system does impact clinical care, but only through the scheduling of care.
- Autonomy: Low, assuming schedulers check and regularly change the proposed schedule (scenario assumption). If they mostly accept it as proposed, that is nominal review and this becomes Medium.
- Vulnerability: Medium. Patients may encounter long or longer than average wait times for surgeries without having access to understand why they are not being prioritized for their procedure. They have limited ways to ask why or push for an earlier date.
- Reversibility: Low. A wrong allocation delays surgery, but schedulers can catch it when they approve the schedule and fix it by rescheduling.
- Regulatory: Low, assuming it uses de-identified case lengths: no patient data, and allocating operating room time isn't clinical decision-making, so § 92.210 doesn't apply. If it uses patient-level records, HIPAA applies and this becomes Medium.

### TH-AI-06 Supply demand forecaster

- Clinical impact: Low. The output is non-clinical: it informs purchasing, not care decisions.
- Autonomy: Low, assuming buyers check each order against stock levels before placing it (scenario assumption). If they approve forecasts as-is, that is nominal review and this becomes Medium.
- Vulnerability: Low. A shortage shows up to staff, not patients, and staff can substitute or reorder, so patients still have an alternative pathway to care.
- Reversibility: Low. Supplies could be fast-tracked if missed and the error documented.
- Regulatory: Low. Aggregate usage data contains no patient data, and ordering supplies isn't a clinical or legally protected decision, so only ordinary business obligations apply.

## Limitations

- Reversibility does three jobs: permanence, severity and detection. Because a system's tier is its highest rating, any one of them sets High, so this criterion pushes systems to High more often than the others.
- The vulnerability rule is untested: it didn't change any rating here, because the systems it could apply to were already High.
- Clinical ratings need a clinician's review: the author comes from healthcare programs and grants, not clinical practice.

## Framework anchors

| Criterion | Anchor | What it gives you |
| --- | --- | --- |
| Clinical impact | IMDRF risk categorization framework ([N12, 2014](https://www.imdrf.org/sites/default/files/docs/imdrf/final/technical/imdrf-tech-140918-samd-framework-risk-categorization-141013.pdf)), supplemented by [N81 (2025)](https://www.imdrf.org/sites/default/files/2025-01/IMDRF_SaMD%20WG_Software-Specific%20Risk_N81%20Final_0.pdf) | Does the output inform, drive, or treat/diagnose; is the situation non-serious, serious or critical? The rubric borrows this logic; not every system rated is a medical device. |
| Degree of autonomy | Human-in-the-loop / on-the-loop / out-of-the-loop, as defined by the [Australian Government's Digital Transformation Agency](https://www.digital.gov.au/policy/ai/ai-agentic-addendum-key-terms) | Whether a person approves each output, monitors and can step in, or isn't involved |
| Vulnerability of people affected | Section 1557 protected characteristics; the Common Rule's added protections for specific groups (45 CFR 46, subparts B–D) | Legally recognized groups, so definitions aren't arbitrary |
| Reversibility | [Canada's Algorithmic Impact Assessment](https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32774) (a benchmark for Canadian federal agencies); [AHRQ Common Formats Harm Scale](http://www.pso.ahrq.gov/common/) ([definitions as listed by LOINC](https://loinc.org/LL2819-2)) | Treats how long harm lasts and whether it can be undone as impact factors; healthcare's own terms for temporary versus permanent harm |
| Regulatory exposure | OMB M-25-21's "high-impact AI" (federal agencies only); EU AI Act risk tiers (EU only) | Government definitions of when AI deserves extra scrutiny. Benchmarks only, not binding on Tallowmere; the binding laws are listed in the next section |

## Regulatory exposure sources

Statuses checked December 2026.

| Law or guidance | What it covers | Status |
| --- | --- | --- |
| [HIPAA Privacy Rule (HHS summary)](https://www.hhs.gov/hipaa/for-professionals/privacy/laws-regulations/index.html) | Any use of protected health information | In force |
| [Section 1557, 45 CFR § 92.210 (current text, eCFR)](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-A/part-92) and [OCR's letter on AI](https://hhs.gov/sites/default/files/ocr-dcl-section-1557-artificial-intelligence.pdf) | Duty to identify and mitigate discrimination risk in patient care decision support tools | In force; § 92.210(b)–(c) since May 1, 2025. The 2026 court ruling that vacated parts of the rule covered gender-identity provisions, not § 92.210. |
| [FDA Clinical Decision Support Software guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software) | Which clinical decision support software counts as a regulated medical device | Final, January 2026; replaces the 2022 version |
| [42 CFR Part 2 (HHS)](https://www.hhs.gov/hipaa/for-professionals/regulatory-initiatives/hipaa-part-2/index.html) | Substance use disorder treatment records | In force |
| [Maryland Wiretap Act, Courts & Judicial Proceedings § 10-402](https://mgaleg.maryland.gov/2026RS/Statute_Web/gcj/10-402.pdf) | Recording conversations requires consent of all parties | In force; violations are felonies |
| Title VII disparate impact ([ABA Business Law Today analysis](https://businesslawtoday.org/2026/06/why-ai-hiring-discrimination-claims-are-more-dangerous-to-employers-than-they-look/)) | Hiring tools with unequal outcomes by protected group | Federal enforcement pulled back under Executive Order 14281; private lawsuits continue |
| [OMB M-25-21](https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-21-Accelerating-Federal-Use-of-AI-through-Innovation-Governance-and-Public-Trust.pdf) | Federal agencies' own AI; defines "high-impact AI" | Benchmark only: doesn't bind private organizations |
