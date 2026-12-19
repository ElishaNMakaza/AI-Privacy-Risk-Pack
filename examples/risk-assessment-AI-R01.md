# Risk assessment: AI-R01 Personal information entered into unapproved AI tools

> **Fictional example.** Riverbend Community Care Pty Ltd is an invented NDIS provider. All figures are illustrative.

| | |
|---|---|
| **Risk ID** | AI-R01 |
| **Risk name** | Personal information entered into unapproved AI tools |
| **Assessment status** | INITIAL |
| **Date of assessment** | December 2026 |
| **Prepared by** | Technology Risk Analyst, with the Privacy Officer |

## Risk description

Staff and contractors may use public or personal AI tools for work tasks such as drafting reports, summarising notes and writing emails. Personal and sensitive information about participants and staff could be entered into these tools. Once entered, it leaves Riverbend's control: the provider may keep it, use it to train models, or be breached. AI output may also contain inaccurate information about people, which could end up in records and decisions.

The assessment covers all staff with access to participant or staff information, on work and personal devices used for work.

## Approach

- Anonymous staff survey (142 responses, 79% response rate)
- Review of three months of web proxy logs for traffic to known AI services
- Review of app consents in the identity platform
- Interviews with four team leaders and the Privacy Officer
- Review of the AI acceptable use policy (approved November 2026) and training records

## Key controls

**Control strength: WEAKER**

- An AI acceptable use policy was approved in November 2026, but only 31% of staff have completed the related training.
- Web filtering blocks two well-known AI sites but not the many alternatives.
- There is no approved enterprise AI tool, so staff have no safe option for writing tasks.

## Gaps and weaknesses

- 46% of survey respondents said they had used an AI tool for work in the last three months, and 18% said they had entered information about a participant.
- Proxy logs showed regular traffic to nine AI services, including uploads of documents.
- No inventory of AI tools in use, and no regular discovery process.
- The data breach response plan doesn't mention AI-related incidents.

## Risk evaluation

**Frequency rationale:** Survey results and logs show that personal information is being entered into unapproved tools every week. Each instance is a potential unauthorised disclosure. **Frequency: Frequent.**

**Impact rationale:** Most instances involve small amounts of information, but some involve health and disability information, which is sensitive information under the Privacy Act. A single serious instance, especially if it led to an inaccurate report or became public, could require notification under the Notifiable Data Breaches scheme, trigger an OAIC enquiry and damage trust with participants and the NDIS Commission.

- **Most likely annual loss:** Moderate (about $200k: staff time, incident handling, report corrections)
- **One-time maximum loss:** Major (about $2m: breach response, legal costs, possible penalties, lost contracts)

**Business areas impacted:** support coordination, client services, HR, finance.

**Comparison with risk appetite:** Outside appetite. The organisation has *no appetite* for sensitive information being entered into unapproved AI tools, and the measure "AI tools in use that appear in the approved register" is estimated at below 30%, far below the 85% upper threshold.

## Risk response

**Response: Mitigate**

| Plan ID | Action | Owner | Target date |
|---|---|---|---|
| RRP-AI-01a | Approve and roll out an enterprise AI assistant with no training on Riverbend data | Head of IT | 31 March 2027 |
| RRP-AI-01b | Run quarterly shadow AI discovery and report results against the appetite measure | Head of IT | First report 28 February 2027 |
| RRP-AI-01c | Lift AI training completion to 95%, using real care-sector examples | HR Manager | 31 March 2027 |
| RRP-AI-01d | Block high-risk AI tools once the approved alternative is live | Head of IT | 30 April 2027 |
| RRP-AI-01e | Add AI incidents to the data breach response plan and assess past uploads found in the logs | Privacy Officer | 31 January 2027 |

**Target residual risk:** frequency Occasional, control strength Average, within appetite by June 2027.
