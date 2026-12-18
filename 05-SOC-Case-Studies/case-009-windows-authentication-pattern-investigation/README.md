# Case 009 — Windows Authentication Pattern Investigation

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | 009 |
| Case Name | Windows Authentication Pattern Investigation |
| Category | Windows Authentication Analytics |
| Platform | Windows 11 Home |
| SIEM | Wazuh |
| Primary Event IDs | 4624 and 4625 |
| Event Focus | Successful and failed logon patterns |
| Status | Documentation Prepared — Evidence Collection Pending |

## 2. Executive Summary

This case study examines Windows authentication activity as a sequence of events rather than treating each successful or failed logon in isolation.

The investigation will review Event ID 4625 (failed logon) and Event ID 4624 (successful logon) across a defined time range. It will look for repeated failures, unusual source addresses, unexpected accounts or logon types, and any subsequent successful authentication that can be supported by matching account, host, source, and timing details.

The objective is to demonstrate how a SOC analyst moves from individual alerts to pattern-based analysis. A failed logon followed by a successful logon will not automatically be treated as a compromise or as a direct correlation; the relationship must be supported by the event data.

## 3. Detection Details

### Windows Security Events

| Field | Value |
|---|---|
| Failed Logon Event | 4625 |
| Successful Logon Event | 4624 |
| Log Name | Security |
| Computer | To be verified |
| Target Account(s) | To be collected |
| Logon Type(s) | To be collected |
| Source Address(es) | To be collected |
| Status / SubStatus | To be collected for failures |
| Event Record IDs | To be collected |
| Investigation Time Range | To be defined from available records |

### Wazuh Detection

| Field | Value |
|---|---|
| Agent Name / ID | To be verified |
| Manager | To be verified |
| Relevant Rule IDs | To be verified from actual records |
| Rule Descriptions / Levels | To be collected |
| Event Counts | To be calculated from search results |
| Alert Indexes / IDs | To be collected |

## 4. Event Timeline

| Date and Time | Source | Observation |
|---|---|---|
| To be collected | Windows Security / Wazuh | Failed authentication event(s) |
| To be collected | Windows Security / Wazuh | Successful authentication event(s), if present |
| To be collected | Investigation | Pattern and relationship assessment |

The timeline will include both event timestamps and the source from which each record was obtained. Timezone differences will be normalized before comparing events.

## 5. Investigation and Analysis

### Failed Authentication Review

Review Event ID 4625 records for the target account, logon type, source address, failure status, and substatus. Determine whether failures are isolated, repeated, distributed across accounts, or associated with a particular source.

### Successful Authentication Review

Review Event ID 4624 records for the target account, logon type, workstation, source address, and authentication context. Remember that a successful logon is not inherently suspicious and that different logon types represent different access contexts.

### Pattern and Correlation Analysis

Compare events using multiple attributes: endpoint, account, source address, logon type, and timestamps. State the correlation window used. A shared account name or endpoint alone is not sufficient to prove that a failure and success belong to the same activity.

### SIEM Analysis

Use Wazuh searches to identify relevant events across the selected period. Record the number of matching records, rule IDs, detection levels, and representative event IDs. If an event is indexed without a rule alert, document it as collected telemetry.

## 6. Severity Assessment

**Initial Assessment: Pending Pattern and Context Review**

Severity depends on the frequency and distribution of failures, whether a success followed, the account's privilege, source context, logon type, and whether the activity was expected. Do not label an event sequence as brute force, credential compromise, or unauthorized access without enough supporting evidence.

## 7. Recommended Response

1. Establish the normal authentication context for the endpoint and accounts.
2. Identify repeated failures and determine whether they share a source or target.
3. Review any successful logons that follow failures using account, source, host, and time.
4. Check the account's privilege and whether the logon type is expected.
5. Review surrounding endpoint and account-management events.
6. Escalate patterns that indicate possible credential guessing or unauthorized access.
7. Preserve the search criteria, event records, and analysis timeline.

## 8. Investigation Conclusion

This case will determine whether the Windows authentication records show isolated activity or a meaningful pattern of failed and successful logons.

The final conclusion will describe the observed event sequence, the attributes used to compare records, and the limits of any correlation. No compromise will be inferred solely because a failed logon and a successful logon both exist in the same time range.

## 9. Evidence Collected

### Windows Security Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/windows-authentication-pattern-events.json` | Sanitized Windows event data or structured event extracts for 4624/4625 | Pending collection |
| `screenshots/10-windows-system-information.jpeg` | Windows endpoint system information (shared evidence) | Existing |
| `screenshots/28-windows-authentication-pattern-events.jpeg` | Windows authentication event search or timeline | Planned |

### Wazuh Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/windows-authentication-pattern-wazuh.json` | Sanitized Wazuh records supporting the pattern analysis | Pending collection |
| `screenshots/29-windows-authentication-pattern-wazuh-analysis.jpeg` | Wazuh search results or event detail supporting the analysis | Planned |

Redact private agent IP addresses and unique account SIDs. Retain event IDs, rule metadata, logon types, relevant timestamps, and safe lab identifiers. The case should preserve the search window and query used so the analysis can be reproduced.

## 10. MITRE ATT&CK Mapping

Potentially relevant techniques may include **Brute Force (T1110)** when repeated failures support password-guessing behavior, or **Valid Accounts (T1078)** when evidence supports suspicious use of valid credentials. These are investigative possibilities, not automatic conclusions from Event IDs 4624 and 4625.

Any Wazuh-supplied ATT&CK mapping will be listed as rule metadata and evaluated against the full event pattern.

## 11. Skills Demonstrated

- Windows Security Event Log analysis
- Event ID 4624 and 4625 interpretation
- Authentication pattern analysis
- Logon type and source address review
- Time normalization and timeline construction
- Wazuh event searching and filtering
- Multi-event correlation methodology
- JSON evidence handling
- Severity assessment and incident documentation
