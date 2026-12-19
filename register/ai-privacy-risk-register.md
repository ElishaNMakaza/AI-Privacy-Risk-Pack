# AI privacy risk register

Seven AI privacy risks with fictional example ratings for a mid-sized care provider. Re-assess every risk for your organisation. Scales are in the [README](../README.md#rating-scales).

Full detail, including response plans, is in the [CSV](ai-privacy-risk-register.csv) and the [workbook](../workbook/ai-privacy-risk-pack.xlsx).

| Risk ID | Risk name | Risk type | Risk owner | Control strength | Frequency | One-time maximum loss | Response plan |
|---|---|---|---|---|---|---|---|
| AI-R01 | Personal information entered into unapproved AI tools | 3 - Data and system protection; 4 - Legal and regulatory compliance | Chief Operating Officer | Weaker | Frequent | Major ($2m) | Approve an enterprise AI assistant with no training on our data; run shadow AI discovery; block high-risk unapproved tools. |
| AI-R02 | AI features switched on by default create new personal information | 4 - Legal and regulatory compliance | Privacy Officer | Weaker | Regular | Major ($1m) | Add an AI feature check to the change process; require a privacy impact assessment before enabling AI features that process personal information. |
| AI-R03 | AI meeting transcription captures sensitive information | 3 - Data and system protection; 4 - Legal and regulatory compliance | Chief Operating Officer | Average | Frequent | Major ($800k) | Block third-party note-taker bots; require notice and consent; set a 90-day retention period for transcripts unless saved to a record. |
| AI-R04 | AI vendors keep or train on personal information | 3 - Data and system protection; 4 - Legal and regulatory compliance | Procurement Manager | Weaker | Occasional | Severe ($6m) | Add AI clauses (no training, retention limits, deletion on exit, data location) to contracts; build an AI vendor register. |
| AI-R05 | Inaccurate AI-generated information used in decisions about people | 4 - Legal and regulatory compliance; 2 - Service quality | Chief Executive | Average | Occasional | Major ($1.5m) | Map AI use in decisions; test the privacy policy disclosure against it; add evidence of human review to case-note workflows. |
| AI-R06 | Over-permissioned AI agents access or move personal information | 3 - Data and system protection | Head of IT | Average | Occasional | Major ($5m) | Fix over-shared folders before wider copilot rollout; restrict agent permissions to least privilege; monitor agent activity logs. |
| AI-R07 | AI data stores increase breach impact | 3 - Data and system protection | Chief Information Security Officer | Weaker | Occasional | Severe ($8m) | Add AI data stores to the asset inventory, retention schedule and monitoring scope. |
