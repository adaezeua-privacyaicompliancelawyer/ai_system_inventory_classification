# AI System Inventory & Risk Classification

I'm glad to talk through any classification in this inventory, especially the ones that look wrong at first sight. Find me on [LinkedIn](https://www.linkedin.com/in/adaeze-udebuana-cipp-e-aigp-b4099316a).

## About this project

This is an AI system inventory for ZenithPay Technologies Ltd., a fictional Nigerian fintech operating across West Africa and the UK. It catalogs 10 AI systems and classifies each one across the EU AI Act, GDPR, and Nigeria's Data Protection Act 2023, then maps them to the NIST AI Risk Management Framework.

It is the first job in any AI governance programme: find out what AI a company actually runs, decide which tier each system falls into, and work out what follows in each country.

ZenithPay is fictional. The company profile is inspired by publicly known characteristics of real Nigerian fintechs, but it does not represent any real organization. All AI systems, personnel, and internal processes are invented. A real company's internal systems aren't public, and I didn't want to guess at them, so I built one.

## What's in the inventory

[Download the inventory spreadsheet](./ZenithPay%20AI%20System%20Inventory%20%26%20Risk%20Classification_NOV2026.xlsx). It contains five sheets:

- **Methodology & README**: Project scope, classification methodology, and frameworks referenced
- **AI System Inventory**: 10 AI systems with risk tier, department, AI type, data types, data subjects, deployment status, and regulatory classifications
- **Risk Classification Matrix**: Detailed regulatory basis for each classification under the EU AI Act, GDPR, and NDPA, with specific article and annex references and key compliance obligations
- **NIST AI RMF Mapping**: Each system mapped across the four NIST functions (Govern, Map, Measure, Manage) with specific controls, metrics, and governance structures
- **Company Profile**: ZenithPay's fictional company details, products, operating jurisdictions, and regulatory context

## Why these laws

ZenithPay is a Nigerian company, so the Nigeria Data Protection Act 2023 applies. It also has an Irish entity, ZenithPay Ireland, which serves customers in the EEA, and a UK entity. That brings in the GDPR, the UK GDPR and the EU AI Act. Where the company operates decides which laws apply. NIST AI RMF isn't law, but it is the framework most AI risk teams use, so I mapped to it as well.

The AI Act does not reach every system just because the group has an EU entity. It applies to systems put into service in the EU or whose output is used there (Art. 2). The Risk Classification Matrix has a column recording that test for each system. The credit scoring model, for example, is used only on Nigerian merchants today, and comes into scope with the planned Irish pilot.

## The hard calls

Not every classification in this inventory is straightforward. The Employee Attrition Predictor (ZP-AI-010) is one example. It's classified as High Risk under Annex III, Para 4(b) of the EU AI Act, which covers AI systems intended to be used to make decisions on promotion, termination and other terms of work-related relationships, or to monitor and evaluate workers' performance and behaviour. Someone might argue it should be Limited Risk because it's still in development and not influencing any decisions yet. But the EU AI Act classifies systems based on their intended purpose, not their current deployment status. This system was built to predict which employees are likely to leave, and any reasonable manager would use that to make retention or termination decisions. The compliance obligations attach from the design stage.

The opposite mistake is just as easy to make. Four systems in this inventory look high risk at first sight and are not:

- **Transaction Fraud Detection (ZP-AI-001).** It scores payments and can block them, which feels like a credit decision. But Annex III point 5(b) expressly excludes AI systems used to detect financial fraud.
- **KYC Document Verification (ZP-AI-003) and Voice Biometric Authentication (ZP-AI-008).** Both use biometrics. But Annex III point 1(a) excludes biometric verification whose only purpose is to confirm that a person is who they claim to be. Matching a selfie to an ID, or a caller's voice to their own enrolled voiceprint, is one-to-one verification.
- **AML Pattern Detection (ZP-AI-005).** It feeds suspicious transaction reports to the NFIU. But point 5(b) is about creditworthiness, and point 6 is about AI used by or for law enforcement authorities. A fintech filing reports as an obliged entity is not one.

None of this makes them low risk. The biometric systems process special category data under Art. 9 GDPR and sensitive personal data under s.30 NDPA, and the fraud engine makes automatic decisions caught by Art. 22. Their combined rating stays high. It is the AI Act obligations that don't attach, and a governance team that applied them anyway would spend its effort in the wrong place.

## Limitations

This is built from the regulatory text and a fictional company, so:

- A real fintech might have 30-50 AI systems, including shadow AI that nobody cataloged. This inventory covers 10.
- The NIST AI RMF mapping describes what controls should exist, not evidence that they've been tested.
- The company is fictional, so there's no real data quality, bias testing, or incident history to draw from.

## Sources

- EU AI Act (Regulation 2024/1689)
- General Data Protection Regulation (Regulation 2016/679)
- Nigeria Data Protection Act 2023
- NIST AI Risk Management Framework (AI RMF 1.0, January 2023)
- ISO/IEC 42001:2023 (AI Management System)

## Questions

If you read an Annex III line differently from me, I'd like to hear it. [LinkedIn](https://www.linkedin.com/in/adaeze-udebuana-cipp-e-aigp-b4099316a)

Adaeze Ann Udebuana, BL, CIPP/E, AIGP
