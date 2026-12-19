# Risk scenario AI-S02: AI meeting transcription captures sensitive information

> Example completed for a fictional mid-sized care provider. Adapt every section to your organisation.

## 1. Scenario description

| | |
|---|---|
| **Scenario title** | AI note-takers record, transcribe and keep sensitive conversations without notice or retention limits |
| **Risk type** | 3 – Data and system protection; 4 – Legal and regulatory compliance |
| **Scenario category** | Unplanned collection of personal information through technology features |
| **Linked register risk** | [AI-R03](../register/ai-privacy-risk-register.md) |
| **Risk statement** | An AI note-taker joins a case review meeting through one attendee's calendar. It transcribes discussion of a participant's mental health and family circumstances, emails a summary to all invitees including an external party, and keeps the transcript indefinitely in the vendor's cloud. |
| **Risk owner** | Chief Operating Officer |
| **Risk oversight** | Privacy Officer; Head of IT |

## 2. Scenario components

| Component | Description |
|---|---|
| **Actor** | Staff who enable note-takers; third-party note-taker vendors; meeting platform defaults |
| **Intent / motivation** | Convenience and better minutes. No intent to collect sensitive information |
| **Threat event** | Sensitive personal information is collected, generated (summaries, action items) and disclosed without assessment, notice or consent |
| **Assets / resources** | Meeting recordings, transcripts, AI summaries, and the vendor accounts that store them |
| **Consequence** | Collection of sensitive information without a lawful basis; disclosure to unintended recipients; indefinite retention; larger breach exposure |

### Impact dimensions

| Form of loss | Description |
|---|---|
| Fines and judgments | Collection of sensitive information without consent may breach APP 3; indefinite retention conflicts with APP 11 |
| Cost of response | Locating and deleting transcripts across vendor accounts; notifying affected people |
| Reputation | Participants and staff lose trust when they learn they were recorded |
| Workplace relations | Staff feel monitored; possible conflict with workplace surveillance laws in some states and territories, such as NSW |

### Timing

Risk grows steadily as more meetings are held online and more staff connect note-takers. A vendor breach could expose years of accumulated transcripts at once.

## 3. Scope and extent

| Case | Description |
|---|---|
| **Worst case** | A note-taker vendor is breached, exposing thousands of transcripts containing health and family information. Notifiable data breach; regulator investigation. |
| **Most likely case** | Several staff use note-takers. A participant complains after receiving an AI summary. Review finds transcripts with sensitive information but no wider exposure. |
| **Best case** | Only the approved platform's built-in transcription is allowed, with attendee notice and automatic deletion after 90 days. |

**Assumptions:** staff can connect third-party apps to their calendars; the records retention policy doesn't mention transcripts.

## 4. Controls and contribution to the risk response

| # | Control | Type | Reduces impact | Reduces frequency | Essential | Reference |
|---|---|---|---|---|---|---|
| 1 | Block third-party note-taker bots and require admin consent for calendar apps (CT-AI-08) | Preventive | No | Yes | Yes | ISO/IEC 27001 5.15, 8.19 |
| 2 | Transcription notice to all attendees, with an option to object | Preventive | Yes | No | Yes | APP 3, APP 5 |
| 3 | Retention rules for transcripts and summaries, with automated deletion (CT-AI-07) | Preventive | Yes | No | Yes | APP 11 |
| 4 | Privacy impact assessment before enabling transcription (CT-AI-06) | Preventive | Yes | Yes | Yes | ISO/IEC 42001 A.5 |
| 5 | Guidance on when not to transcribe (for example, clinical or HR meetings) | Preventive | Yes | Yes | No | ISO/IEC 27001 5.10 |

## 5. Key risk indicators

| # | KRI | Source | Lead / lag |
|---|---|---|---|
| 1 | Number of third-party note-taker apps connected to calendars | Identity platform app consents | Lead |
| 2 | Percentage of transcripts older than the retention period | Meeting platform reports | Lead |
| 3 | Number of meetings transcribed that were tagged as sensitive | Meeting platform reports | Lead |
| 4 | Complaints about recording or transcription | Complaints register | Lag |
