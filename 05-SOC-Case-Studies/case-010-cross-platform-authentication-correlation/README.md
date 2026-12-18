# Case 010 — Cross-Platform Suspicious Authentication Correlation

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | 010 |
| Case Name | Cross-Platform Suspicious Authentication Correlation |
| Category | Cross-Platform Authentication Monitoring |
| Platforms | Parrot Security OS and Windows 11 Home |
| SIEM | Wazuh |
| Linux Endpoint | parrot-endpoint (Agent ID 001) |
| Windows Endpoint | Windows-SOC-Endpoint (Agent ID 002) |
| Primary Evidence | Linux authentication records and Windows Events 4624 / 4625 |
| Status | Documentation Prepared — Evidence Collection Pending |

## 2. Executive Summary

This case study examines authentication activity across the Linux and Windows endpoints monitored by the Wazuh home SOC lab.

The investigation will compare Linux authentication records with Windows successful and failed logon events. It will assess whether activity across the two platforms shares meaningful indicators, such as a common source address, similar target account context, close timestamps, or a related sequence of events.

The purpose is to demonstrate cross-platform telemetry review and disciplined correlation. Similar timestamps or the presence of failed authentication on two systems do not, by themselves, establish a common actor or coordinated attack. Any relationship must be supported by specific evidence, and the investigation may legitimately conclude that no reliable cross-platform link was found.

## 3. Detection Details

### Linux Authentication Evidence

| Field | Value |
|---|---|
| Endpoint | parrot-endpoint |
| Agent ID | 001 |
| Authentication Service | To be verified |
| Event Type | Failed or successful authentication, as observed |
| Account | To be collected |
| Source Address | To be collected, if available |
| Event Timestamp | To be collected |

### Windows Authentication Evidence

| Field | Value |
|---|---|
| Endpoint | Windows-SOC-Endpoint |
| Agent ID | 002 |
| Event IDs | 4624 and/or 4625 |
| Target Account | To be collected |
| Logon Type | To be collected |
| Source Address | To be collected |
| Event Timestamp | To be collected |

### Wazuh Detection

| Field | Value |
|---|---|
| Manager | To be verified |
| Linux Rule IDs / Levels | To be collected |
| Windows Rule IDs / Levels | To be collected |
| Event and Alert Timestamps | To be collected |
| Alert Indexes / IDs | To be collected |

## 4. Event Timeline

| Date and Time | Platform / Source | Observation |
|---|---|---|
| To be collected | Linux Endpoint | Authentication event identified |
| To be collected | Windows Endpoint | Authentication event identified |
| To be collected | Wazuh SIEM | Cross-platform records reviewed |
| To be collected | Investigation | Correlation result and limitations documented |

Normalize timestamps to a common timezone before comparing events. Retain the original timestamps and timezone information in the evidence files.

## 5. Investigation and Analysis

### Linux Event Review

Identify the Linux authentication service, account, result, source address, and timestamp. Distinguish local authentication from remote access when the event provides enough information.

### Windows Event Review

For Windows Event ID 4625, review the target account, logon type, failure status, workstation, and source address. For Event ID 4624, review the target account, logon type, workstation, source address, and successful authentication context.

### Cross-Platform Correlation

Compare the two platforms using multiple independent attributes:

- Source address, where recorded and comparable.
- Account or username context, without assuming that similarly named accounts are the same identity.
- Timestamp proximity after timezone normalization.
- Authentication service and logon type.
- Repeated behavior or a sequence that is independently supported by both endpoints.

A local loopback address, private lab IP, or endpoint's own address must be interpreted correctly. A shared timestamp or username alone is not enough to attribute activity to the same source or actor.

### SIEM Analysis

Review the Linux and Windows records in Wazuh and note whether they were collected, alerted, or both. Record actual rule IDs and levels only from the returned records. Document any telemetry gaps caused by endpoint availability or agent connectivity.

## 6. Severity Assessment

**Initial Assessment: Pending Cross-Platform Evidence Review**

Severity will depend on the strength of the relationship between events, the accounts involved, source context, timing, and whether the activity indicates unauthorized access. If the evidence does not support a common source or sequence, the report will state that correlation was inconclusive rather than force a link.

## 7. Recommended Response

1. Validate the original Linux and Windows records independently.
2. Normalize timestamps and establish a defensible comparison window.
3. Compare source addresses, accounts, endpoints, and authentication context.
4. Distinguish local, loopback, and remote authentication sources.
5. Review related failed and successful authentication events on each endpoint.
6. Investigate further only where multiple indicators support a meaningful relationship.
7. Preserve both platform records, Wazuh evidence, queries, and the correlation rationale.

## 8. Investigation Conclusion

This case will demonstrate how a SOC analyst evaluates authentication telemetry across Linux and Windows using Wazuh as the central monitoring platform.

The final conclusion will state whether the collected events support a cross-platform relationship, whether the evidence is inconclusive, or whether the events appear independent. It will identify the indicators used and explain any telemetry or attribution limitations.

No common attacker, coordinated activity, or compromise will be claimed without sufficient evidence.

## 9. Evidence Collected

### Linux Endpoint Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/linux-cross-platform-authentication.json` | Sanitized Linux authentication log records | Pending collection |
| `screenshots/30-cross-platform-linux-authentication.jpeg` | Linux authentication evidence | Planned |

### Windows Endpoint Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/windows-cross-platform-authentication.json` | Sanitized Windows authentication event extracts | Pending collection |
| `screenshots/31-cross-platform-windows-authentication.jpeg` | Windows authentication evidence | Planned |

### Wazuh Correlation Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/cross-platform-authentication-wazuh.json` | Sanitized Wazuh records from both endpoints | Pending collection |
| `screenshots/32-cross-platform-wazuh-correlation.jpeg` | Wazuh search results or comparison view showing the selected records | Planned |

Redact private endpoint IP addresses and unique account SIDs. Preserve safe hostnames, agent names, event IDs, timestamps, and rule metadata where useful. Document when source addresses are not comparable or when an event is missing from Wazuh.

## 10. MITRE ATT&CK Mapping

Potentially relevant techniques may include **Brute Force (T1110)** or **Valid Accounts (T1078)** when the underlying records support those behaviors. No ATT&CK technique is confirmed merely because Linux and Windows authentication events occur in the same investigation window.

Any Wazuh-provided mappings will be documented as detection metadata and evaluated against the combined evidence.

## 11. Skills Demonstrated

- Linux authentication log analysis
- Windows Security Event Log analysis
- Windows Event ID 4624 and 4625 interpretation
- Cross-platform SIEM monitoring
- Timestamp normalization
- Authentication source and account comparison
- Evidence-based event correlation
- Wazuh multi-agent investigation
- JSON and log evidence handling
- Severity assessment and incident documentation
