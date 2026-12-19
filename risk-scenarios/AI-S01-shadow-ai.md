# Risk scenario AI-S01: Personal information entered into unapproved AI tools

> Example completed for a fictional mid-sized care provider. Adapt every section to your organisation.

## 1. Scenario description

| | |
|---|---|
| **Scenario title** | Staff enter personal information into AI tools the organisation hasn't approved |
| **Risk type** | 3 – Data and system protection; 4 – Legal and regulatory compliance |
| **Scenario category** | Information misuse: unauthorised disclosure of personal information to a third party |
| **Linked register risk** | [AI-R01](../register/ai-privacy-risk-register.md) |
| **Risk statement** | A support coordinator pastes a participant's assessment notes into a free AI chatbot to draft a plan review report. The information is disclosed to the AI provider, may be kept or used for training, and the report contains an inaccurate statement about the participant. |
| **Risk owner** | Chief Operating Officer |
| **Risk oversight** | Privacy Officer; Risk and Audit Committee |

## 2. Scenario components

| Component | Description |
|---|---|
| **Actor** | Well-meaning employees and contractors under time pressure |
| **Intent / motivation** | Not malicious. Staff want to save time on writing tasks |
| **Threat event** | Personal or sensitive information is entered into a public or personal AI tool, outside approved systems and contracts |
| **Assets / resources** | Participant assessments, health information, staff records, case notes, and the reports produced from them |
| **Consequence** | Loss of control over personal information; a possible notifiable data breach; inaccurate records; loss of participant trust |

### Impact dimensions

| Form of loss | Description |
|---|---|
| Productivity | Staff time spent investigating, notifying and re-writing affected reports |
| Cost of response | Forensic review, legal advice, notification to affected people and the OAIC |
| Fines and judgments | Exposure to civil penalties for serious interferences with privacy, and to claims under the statutory tort for serious invasions of privacy |
| Reputation | Loss of trust from participants, families, funders and the NDIS Commission |
| Quality of service | Decisions based on inaccurate AI-generated content |

### Timing

Highest during busy reporting periods, such as end-of-quarter plan reviews, when staff are most likely to look for shortcuts. Detection is often delayed by months, because nothing in normal monitoring flags the activity.

## 3. Scope and extent

| Case | Description |
|---|---|
| **Worst case** | Many staff have used several unapproved tools for over a year with sensitive information. A provider breach or a published investigation exposes the practice. Notifiable data breach to the OAIC, regulator investigation and media coverage. |
| **Most likely case** | A small number of staff regularly use a free tool. It's discovered through a survey or web logs. Assessment finds limited sensitive data; some reports need correcting; no notification required. |
| **Best case** | An approved enterprise AI tool is available and widely used. Discovery finds isolated use of unapproved tools, which is quickly stopped. |

**Assumptions:** staff have internet access on work devices; no enterprise AI tool is yet approved; the AI acceptable use policy is new and not yet well known.

## 4. Controls and contribution to the risk response

| # | Control | Type | Reduces impact | Reduces frequency | Essential | Reference |
|---|---|---|---|---|---|---|
| 1 | AI acceptable use policy with clear information rules (CT-AI-01) | Preventive | No | Yes | Yes | APP 3, APP 11; ISO/IEC 42001 A.2 |
| 2 | Approved enterprise AI tool with no training on organisational data (CT-AI-02) | Preventive | Yes | Yes | Yes | APP 8, APP 11 |
| 3 | Quarterly shadow AI discovery (CT-AI-03) | Detective | Yes | No | Yes | ISO/IEC 27001 5.9, 8.16 |
| 4 | Web filtering of high-risk AI tools (CT-AI-04) | Preventive | No | Yes | No | ISO/IEC 27001 8.23 |
| 5 | Awareness training with care-sector examples | Preventive | No | Yes | Yes | ISO/IEC 27001 6.3 |
| 6 | Evidenced human review of AI-assisted reports (CT-AI-11) | Preventive | Yes | No | Yes | APP 10 |
| 7 | Data breach response plan covering AI incidents | Corrective | Yes | No | Yes | Notifiable Data Breaches scheme |

## 5. Key risk indicators

| # | KRI | Source | Lead / lag |
|---|---|---|---|
| 1 | Number of unapproved AI tools detected per quarter | Shadow AI discovery | Lead |
| 2 | Percentage of staff who completed AI awareness training | Learning system | Lead |
| 3 | Percentage of AI tools in use that appear in the approved register | AI inventory vs discovery results | Lead |
| 4 | Volume of uploads to unapproved AI services | Web proxy / cloud app logs | Lead |
| 5 | Number of AI-related privacy incidents reported | Incident register | Lag |
