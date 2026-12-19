# Incident response

- Confirm scope. Identify entities, time range, and evidence gaps. Correlate identity, mailbox, endpoint, cloud, and network logs by source timestamp and ID.
- Separate facts, indicators, and hypotheses. Corroborate high-impact conclusions independently. Label triage true positive, false positive, or inconclusive.
- Use one available skill per phase. Reassess on new evidence or scope changes.
  - `incident-response-main` for triage, Graph/Defender collection, and public IP enrichment.
  - `incident-response-bec` for sign-ins, session theft, mailbox rules, OAuth, and BEC.
  - `incident-response-report` for timelines, containment records, and handoff.
- If tools or logs are missing, use available evidence and state the gap. Keep case details and secrets out of memory.
- Report verdict, severity, affected entities, timeline, evidence, uncertainty, and actions for containment, scoping, recovery, and evidence preservation.
