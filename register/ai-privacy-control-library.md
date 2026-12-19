# AI privacy control library

14 controls that respond to the risks in the [register](ai-privacy-risk-register.md). Full detail is in the [CSV](ai-privacy-control-library.csv).

| Control ID | Control name | Risk ID | Control description | Key | Operation | Type |
|---|---|---|---|---|---|---|
| CT-AI-01 | AI acceptable use policy | AI-R01 | An approved policy defines approved tools, information rules and prohibited uses, and is acknowledged by staff. | Key | Manual | Preventive |
| CT-AI-02 | Approved AI tools register | AI-R01 | A register lists each approved AI tool, its owner and the highest information classification it may handle. | Key | Manual | Preventive |
| CT-AI-03 | Shadow AI discovery | AI-R01 | Network, cloud app and browser-extension data is reviewed quarterly to identify AI tools in use; findings are triaged. | Key | Semi-automated | Detective |
| CT-AI-04 | Blocking high-risk AI tools | AI-R01 | Web filtering blocks AI tools assessed as high risk, with a message pointing to approved alternatives. | Non-key | Automated | Preventive |
| CT-AI-05 | AI feature check in change process | AI-R02 | Vendor release notes and configuration changes are checked for new AI features; any that process personal information are held until assessed. | Key | Manual | Preventive |
| CT-AI-06 | Privacy impact assessment for AI | AI-R02 | A privacy impact assessment is completed and approved before AI that processes personal information is enabled or deployed. | Key | Manual | Preventive |
| CT-AI-07 | Retention rules for AI artefacts | AI-R03; AI-R07 | The retention schedule covers prompts, transcripts, AI summaries, logs and vector stores, with automated deletion where possible. | Key | Automated | Preventive |
| CT-AI-08 | Meeting transcription settings | AI-R03 | Third-party note-taker bots are blocked; transcription shows a notice to attendees; transcripts expire by default. | Non-key | Automated | Preventive |
| CT-AI-09 | AI contract clauses | AI-R04 | Contracts with AI vendors prohibit training on organisational data, set retention limits, require deletion on exit and specify data location. | Key | Manual | Preventive |
| CT-AI-10 | AI vendor register and review | AI-R04 | AI vendors are recorded in the supplier register and reviewed annually, including changes to terms and models. | Non-key | Manual | Detective |
| CT-AI-11 | Evidenced human review | AI-R05 | Workflows require the author to confirm they have checked AI-assisted content before a report or decision is finalised. | Key | Manual | Preventive |
| CT-AI-12 | Automated decision-making disclosure review | AI-R05 | AI use in decisions is mapped annually and compared with the privacy policy disclosure; gaps are corrected. | Key | Manual | Detective |
| CT-AI-13 | Least privilege for AI agents | AI-R06 | Agent and copilot permissions are approved, limited to need and reviewed quarterly; over-shared content is fixed before rollout. | Key | Manual | Preventive |
| CT-AI-14 | AI assets in inventory and monitoring | AI-R06; AI-R07 | AI data stores and agents are recorded in the asset inventory and included in logging, monitoring and data loss prevention. | Key | Automated | Detective |
