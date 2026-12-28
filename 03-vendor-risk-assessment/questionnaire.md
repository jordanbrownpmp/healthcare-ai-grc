# Questionnaire and Vendor Responses

*The vendor and its answers are fictional.*

Tallowmere sent Ferncastle 12 questions, drawn from the Health Sector Coordinating Council’s third-party AI guide and the three artifact 2 risks, with question 12 added under Tallowmere policy. Each question tests the requirement with the same number in [Tallowmere's minimum requirements](https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/03-vendor-risk-assessment/minimum-requirements.md). Ferncastle’s answers and the evidence it offered are recorded as given.

| # | Domain | Question | Ferncastle’s response | Evidence offered |
| --- | --- | --- | --- | --- |
| 1 | Data handling and retention | What data does the product create, where is it stored, and how long is each type kept, including backups? | Audio is deleted after the note is generated. Transcripts and draft notes are kept for 30 days for quality review and troubleshooting. Signed notes live in the electronic health record. | Data flow diagram; retention policy |
| 2 | Training and secondary use | Is any customer data, including audio, transcripts, drafts or signed notes, used to train or improve your models? | Ferncastle does not use customer PHI to train its models. De-identified data may be used to improve product quality. | Privacy policy excerpt |
| 3 | Outside companies | Which outside companies receive or process customer data, and do they have business associate agreements? | Our cloud host and our AI model provider. Both are covered by business associate agreements, and the model provider does not train on customer data. | List of outside companies (names the cloud host and AI model provider) |
| 4 | Security evidence | What independent evidence shows your security controls work? | Ferncastle is HIPAA compliant, holds a SOC 2 Type II report, and has an outside penetration test each year. | SOC 2 Type II report for the period ending March 2026, which excludes the billing code feature launched afterward; penetration test summary letter |
| 5 | Accuracy and made-up content | What are the product’s error rates, how were they measured, and how can a clinician check a draft against the visit? | In an internal evaluation of 2,000 visits, 97% of notes needed no clinically significant edits. Each sentence in a draft links to the part of the transcript it came from. | Vendor white paper (internal, not peer reviewed) |
| 6 | Accuracy across accents and languages | How does accuracy differ by speaker accent, language, and visits with an interpreter? | The product supports English and Spanish. Our model is trained on diverse speech data, and performance is consistent across accents. | None |
| 7 | Consent support | Can the product prevent recording until consent is documented? | The app shows a consent reminder before recording starts. A required consent step is on our product roadmap. | Screenshots of the consent reminder |
| 8 | Model updates | How are model updates tested, announced and, if needed, reversed? | We improve the product continuously and release updates every two weeks. Customers are notified in release notes, and major changes are announced 30 days ahead. | Sample release notes |
| 9 | Incidents and breaches | How quickly do you report security incidents, breaches, and errors that could harm patients? | We report breaches within the timeframes HIPAA requires. | Ferncastle’s standard business associate agreement, which sets breach notice at no later than 60 days |
| 10 | FDA status | What is your FDA regulatory position, and what does the product do beyond drafting notes? | Ferncastle Notes is administrative documentation software, not a medical device. | None |
| 11 | Exit and deletion | What happens to Tallowmere’s data when the contract ends? | All customer data, including backups, is deleted within 90 days of termination, and we provide a certificate of deletion. | Master services agreement clause |
| 12 | Financial stability and change of control | How is Ferncastle funded, and what happens to Tallowmere’s contract and data if Ferncastle is acquired or stops operating? | Ferncastle is venture-funded and well capitalized. If we are acquired, our obligations would pass to the new owner. | None |

## Sources

- Health Sector Coordinating Council (2026). Third-Party AI Risk and Supply Chain Transparency Guide, Phase 1: Due Diligence and Vendor Evaluation. https://healthsectorcouncil.org/wp-content/uploads/2026/04/AI-Third-Party-Risk-Guide.pdf
- Vendor profile and scope. https://github.com/jordanbrownpmp/healthcare-ai-grc/blob/main/03-vendor-risk-assessment/vendor-profile.md
