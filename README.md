# AI Privacy Risk Pack

A ready-to-adapt risk management pack for one fast-growing problem: **AI systems inside organisations that collect, infer and keep personal information without anyone noticing.**

It's designed to help Australian organisations get ahead of the next tranche of Privacy Act reform. That tranche is expected to focus on data minimisation, deleting data that's no longer needed, and reducing harm from breaches, and the exposure draft would treat AI-generated inferences as "collection". You can't minimise or delete what you don't know you hold, so this pack starts by making the risk visible.

The pack follows a standard IT risk management structure: risk scenarios, a risk register with response plans, a control library, a risk appetite statement, a worked assessment and a responsibility matrix.

## What's inside

| File | What it is |
|---|---|
| [`risk-scenarios/AI-S01-shadow-ai.md`](risk-scenarios/AI-S01-shadow-ai.md) | Risk scenario: staff enter personal information into unapproved AI tools |
| [`risk-scenarios/AI-S02-ai-meeting-transcription.md`](risk-scenarios/AI-S02-ai-meeting-transcription.md) | Risk scenario: AI note-takers capture and keep sensitive conversations |
| [`register/ai-privacy-risk-register.md`](register/ai-privacy-risk-register.md) | Seven AI privacy risks, with owners, controls, control strength, gaps, frequency, loss estimates and response plans ([CSV](register/ai-privacy-risk-register.csv)) |
| [`register/ai-privacy-control-library.md`](register/ai-privacy-control-library.md) | 14 controls linked to risks, threat scenarios, control objectives and obligations ([CSV](register/ai-privacy-control-library.csv)) |
| [`risk-appetite-statement.md`](risk-appetite-statement.md) | Example appetite statement for AI privacy risk, with measurable thresholds and escalation rules |
| [`examples/risk-assessment-AI-R01.md`](examples/risk-assessment-AI-R01.md) | Worked risk assessment for shadow AI at a fictional care provider |
| [`rasci.md`](rasci.md) | Who does what in managing AI privacy risk |
| [`workbook/ai-privacy-risk-pack.xlsx`](workbook/ai-privacy-risk-pack.xlsx) | Register, control library and rating scales in one Excel workbook, with dropdowns |

## The seven risks

| ID | Risk |
|---|---|
| AI-R01 | Personal information entered into unapproved AI tools |
| AI-R02 | AI features switched on by default create new personal information |
| AI-R03 | AI meeting transcription captures sensitive information |
| AI-R04 | AI vendors keep or train on personal information |
| AI-R05 | Inaccurate AI-generated information used in decisions about people |
| AI-R06 | Over-permissioned AI agents access or move personal information |
| AI-R07 | AI data stores increase breach impact |

## Rating scales

| Frequency | Definition |
|---|---|
| Rare | Less than once in 10 years |
| Unlikely | Once in 3 to 10 years |
| Occasional | Once in 1 to 3 years |
| Regular | 1 to 5 times a year |
| Frequent | More than 5 times a year |

| Impact (one-time loss) | Definition |
|---|---|
| Minor | Under $50k; no external reporting |
| Moderate | $50k to $500k; complaints; internal escalation |
| Major | $500k to $5m; notifiable breach; regulator enquiry |
| Severe | Over $5m; regulator action; media coverage; harm to individuals |

| Control strength | Definition |
|---|---|
| Weaker | Key controls are missing, or exist but don't operate reliably |
| Average | Key controls exist and mostly operate, with known gaps |
| Stronger | Key controls are well designed, tested and operating effectively |

Dollar bands suit a mid-sized organisation. Adjust them to your size and risk appetite.

## How to use it

1. **Start with the scenarios.** Run a one-hour workshop with operations, IT and privacy staff, and walk through each scenario. Ask: does this happen here? How often? What would it cost?
2. **Rate the register.** Replace the example values with your own. Assign a real owner to every risk.
3. **Check your controls** against the control library, and record gaps.
4. **Agree risk appetite** with your executive or board, using the example statement as a starting point.
5. **Act on the response plans,** and report progress against the appetite measures every quarter.

## Related legal and framework references

- Privacy Act 1988 (Cth): APP 1 (including the automated decision-making transparency obligations in force from 10 December 2026), APP 3, APP 8, APP 10, APP 11
- OAIC, *Guidance on privacy and the use of commercially available AI products* (October 2024)
- Attorney-General's Department, *Privacy Amendment (Personal Data Protection) Bill 2026* exposure draft (August 2026). This is a draft only and may change before it is introduced
- ISO/IEC 42001:2023 and ISO/IEC 27001:2022
- See also the [ITGC & ISO 27001 Audit Toolkit](https://github.com/ElishaNMakaza/itgc-iso27001-audit-toolkit). An AI governance control mapping and an AI acceptable use policy toolkit are coming soon on [my GitHub profile](https://github.com/ElishaNMakaza).

## Important notes

- All example ratings, names and dollar figures are **fictional** and for illustration only.
- This is general guidance, not legal advice. Check current obligations with the OAIC and your legal advisers.

## Author and licence

**Elisha Makaza** · IT audit, technology risk and AI assurance, Brisbane · [LinkedIn](https://www.linkedin.com/in/elishamakaza)

Licensed under [CC BY 4.0](LICENSE).
