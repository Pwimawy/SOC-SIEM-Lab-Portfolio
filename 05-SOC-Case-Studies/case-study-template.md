# Case Study [NUMBER] — [INVESTIGATION TITLE]

## 1. Executive Summary

Provide a concise overview of the security event, affected endpoint, detection source, and investigation outcome.

## 2. Investigation Overview

| Field | Details |
|---|---|
| Case ID | [CASE NUMBER] |
| Investigation | [INVESTIGATION TITLE] |
| Platform | [Linux / Windows / Cross-Platform] |
| Endpoint | [HOSTNAME] |
| Detection Source | Wazuh SIEM |
| Event ID / Rule ID | [EVENT OR RULE ID] |
| Alert Severity | [WAZUH RULE LEVEL, IF APPLICABLE] |
| Analyst Disposition | [Benign / Suspicious / Malicious / Inconclusive] |

## 3. Detection Details

Describe how the event was identified.

Include:
- Alert or event description
- Detection rule or Windows Event ID
- Timestamp
- Affected endpoint
- Relevant user or account
- Other important event fields

## 4. Evidence Collected

Document the supporting evidence used during the investigation.

| Evidence | Description |
|---|---|
| JSON Alert | [Path to original or sanitized JSON evidence] |
| Dashboard Screenshot | [Link to screenshot in root screenshots directory] |
| Supporting Logs | [Relevant log or event records] |

Do not expose passwords, tokens, personal identifiers, or unnecessary sensitive system information in public evidence.

## 5. Event Timeline

| Timestamp | Event | Observation |
|---|---|---|
| [TIMESTAMP] | [EVENT] | [WHAT HAPPENED] |

Use timestamps consistently and identify the timezone where known.

## 6. Technical Analysis

Explain what the event indicates.

Consider:
- What activity triggered the alert?
- Which account and endpoint were involved?
- Was the activity expected or unexpected?
- Were there related events before or after the alert?
- Does the available evidence suggest normal administrative activity, user error, or suspicious behavior?

Distinguish observed facts from analyst interpretation.

## 7. Severity Assessment

| Assessment | Finding |
|---|---|
| SIEM Alert Severity | [WAZUH LEVEL, IF APPLICABLE] |
| Analyst-Determined Severity | [Informational / Low / Medium / High / Critical] |
| Disposition | [Benign / Suspicious / Malicious / Inconclusive] |
| Rationale | [Explain the assessment using evidence] |

A Wazuh rule level is a detection-system value and should not automatically be treated as the final incident severity.

## 8. Recommended Response

Document appropriate actions based on the investigation findings.

Examples:
- Validate whether the activity was authorized.
- Review related authentication or account-management events.
- Confirm the identity and privileges of the affected account.
- Investigate repeated or unusual activity.
- Escalate when evidence indicates possible compromise.
- Apply containment or remediation when justified.

## 9. Conclusion

Summarize:
- What was detected
- What the evidence established
- Whether the activity was benign or suspicious
- What actions or follow-up would be appropriate

## 10. MITRE ATT&CK Mapping

| Tactic | Technique | ID | Relevance |
|---|---|---|---|
| [TACTIC] | [TECHNIQUE] | [TECHNIQUE ID] | [EXPLAIN THE CONNECTION] |

Only include mappings supported by the observed activity. If no reliable mapping applies, state that no mapping was assigned.

## 11. Skills Demonstrated

- SIEM alert monitoring and triage
- Security event analysis
- Evidence collection
- Timeline reconstruction
- Severity assessment
- Incident documentation
- [Additional case-specific skills]

---

**Analyst Note:** This investigation was conducted in an authorized home SOC lab. Conclusions are based on the available event data and supporting evidence.
