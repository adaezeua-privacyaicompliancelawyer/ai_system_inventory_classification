# AI System Inventory & Risk Classification

## About This Project

This is an AI system inventory for ZenithPay Technologies Ltd., a fictional Nigerian fintech operating across West Africa and the UK. It catalogs 10 AI systems and classifies each one across the EU AI Act, GDPR, and Nigeria's Data Protection Act 2023, then maps them to the NIST AI Risk Management Framework.

The point is to demonstrate a core AI governance capability: identifying what AI systems an organization is running, determining what risk tier each one falls under, and working out what compliance obligations follow from that across multiple jurisdictions.

ZenithPay is fictional. The company profile is inspired by publicly known characteristics of real Nigerian fintechs, but it does not represent any real organization. All AI systems, personnel, and internal processes are invented. I used a fictional company so I could design a realistic and comprehensive scenario without being limited by what's publicly available about any one real fintech, and without risking inaccuracy about a real company's internal systems.

## What's In The Inventory

[Download the inventory spreadsheet](./ZenithPay%20AI%20System%20Inventory%20%26%20Risk%20Classification_NOV2026.xlsx). It contains five sheets:

- **Methodology & README**: Project scope, classification methodology, and frameworks referenced
- **AI System Inventory**: 10 AI systems with risk tier, department, AI type, data types, data subjects, deployment status, and regulatory classifications
- **Risk Classification Matrix**: Detailed regulatory basis for each classification under the EU AI Act, GDPR, and NDPA, with specific article and annex references and key compliance obligations
- **NIST AI RMF Mapping**: Each system mapped across the four NIST functions (Govern, Map, Measure, Manage) with specific controls, metrics, and governance structures
- **Company Profile**: ZenithPay's fictional company details, products, operating jurisdictions, and regulatory context

## Why These Frameworks

ZenithPay is a Nigerian company, so the Nigeria Data Protection Act 2023 applies. It also has an Irish entity, ZenithPay Ireland, which serves customers in the EEA, and a UK entity. That brings in the GDPR, the UK GDPR and the EU AI Act. These aren't optional choices; they follow from the company's geographic footprint. A real compliance team at a company like this would have to deal with all of them simultaneously. NIST AI RMF is included because it's the leading risk management framework for AI systems, even though it's not a binding legal instrument.

The AI Act does not reach every system just because the group has an EU entity. It applies to systems put into service in the EU or whose output is used there (Art. 2). The Risk Classification Matrix has a column recording that test for each system. The credit scoring model, for example, is used only on Nigerian merchants today, and comes into scope with the planned Irish pilot.

## A Note on Classification Judgment

Not every classification in this inventory is straightforward. The Employee Attrition Predictor (ZP-AI-010) is one example. It's classified as High Risk under Annex III, Para 4(b) of the EU AI Act, which covers AI systems intended to be used to make decisions on promotion, termination and other terms of work-related relationships, or to monitor and evaluate workers' performance and behaviour. Someone might argue it should be Limited Risk because it's still in development and not influencing any decisions yet. But the EU AI Act classifies systems based on their intended purpose, not their current deployment status. This system was built to predict which employees are likely to leave, and any reasonable manager would use that to make retention or termination decisions. The compliance obligations attach from the design stage.

The opposite mistake is just as easy to make. Four systems in this inventory look high risk at first sight and are not:

- **Transaction Fraud Detection (ZP-AI-001).** It scores payments and can block them, which feels like a credit decision. But Annex III point 5(b) expressly excludes AI systems used to detect financial fraud.
- **KYC Document Verification (ZP-AI-003) and Voice Biometric Authentication (ZP-AI-008).** Both use biometrics. But Annex III point 1(a) excludes biometric verification whose only purpose is to confirm that a person is who they claim to be. Matching a selfie to an ID, or a caller's voice to their own enrolled voiceprint, is one-to-one verification.
- **AML Pattern Detection (ZP-AI-005).** It feeds suspicious transaction reports to the NFIU. But point 5(b) is about creditworthiness, and point 6 is about AI used by or for law enforcement authorities. A fintech filing reports as an obliged entity is not one.

None of this makes them low risk. The biometric systems process special category data under Art. 9 GDPR and sensitive personal data under s.30 NDPA, and the fraud engine makes automatic decisions caught by Art. 22. Their combined rating stays high. It is the AI Act obligations that don't attach, and a governance team that applied them anyway would spend its effort in the wrong place.

That's the kind of reasoning this inventory is built on: not just slotting systems into categories, but thinking about where the lines are and why.

## Limitations

This project is built from regulatory text & on a fictional company. 

- A real fintech might have 30-50 AI systems, including shadow AI that nobody cataloged. This inventory covers 10.
- The NIST AI RMF mapping describes what controls should exist, not evidence that they've been tested.
- The company is fictional, so there's no real data quality, bias testing, or incident history to draw from.

## Frameworks Referenced

- EU AI Act (Regulation 2024/1689)
- General Data Protection Regulation (Regulation 2016/679)
- Nigeria Data Protection Act 2023
- NIST AI Risk Management Framework (AI RMF 1.0, January 2023)
- ISO/IEC 42001:2023 (AI Management System)

## Let's talk

Disagree with a classification, or reading the Annex III lines differently? I'd enjoy walking you through the reasoning on a call. Reach out on [LinkedIn](https://www.linkedin.com/in/adaeze-udebuana-cipp-e-aigp-b4099316a).

Adaeze Ann Udebuana, BL, CIPP/E, AIGP
