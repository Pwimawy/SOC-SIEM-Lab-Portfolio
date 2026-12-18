# Case 008 — Linux Authentication Failure Analysis

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | 008 |
| Case Name | Linux Authentication Failure Analysis |
| Category | Linux Authentication Monitoring |
| Platform | Parrot Security OS |
| SIEM | Wazuh |
| Endpoint | parrot-endpoint (Agent ID 001) |
| Primary Evidence Source | Linux authentication logs |
| Investigation Focus | Failed SSH or other Linux authentication attempts |
| Status | Documentation Prepared — Evidence Collection Pending |

## 2. Executive Summary

This case study examines failed authentication activity on the Linux endpoint monitored by Wazuh. The investigation will review authentication log entries, identify the account and authentication service involved, and assess whether the failures represent isolated user error or a pattern requiring further investigation.

The primary focus is failed SSH authentication when the service and relevant logs are available. If SSH authentication evidence is not present in the lab, the case will use another distinct failed Linux authentication event source that can be verified in the system logs. It will not reuse the failed sudo scenario documented in Case 001 as if it were a separate event.

The collected Linux evidence will be compared with Wazuh telemetry. Actual rule identifiers, detection levels, timestamps, and source details will be populated from the captured records.

## 3. Detection Details

### Linux Authentication Evidence

| Field | Value |
|---|---|
| Endpoint | parrot-endpoint |
| Agent ID | 001 |
| Authentication Service | To be verified (preferably sshd) |
| Event Type | Failed authentication |
| Account / Username | To be collected |
| Source Address | To be collected, if recorded |
| Log Source | `/var/log/auth.log`, journal, or verified source |
| Timestamp | To be collected |

### Wazuh Detection

| Field | Value |
|---|---|
| Agent Name / ID | parrot-endpoint / 001 |
| Manager | To be verified |
| Wazuh Rule ID | To be verified |
| Rule Description / Level | To be verified |
| Event Groups | To be collected |
| Event and Alert Timestamps | To be collected |
| Alert Index / ID | To be collected |

## 4. Event Timeline

| Date and Time | Source | Observation |
|---|---|---|
| To be collected | Linux Authentication Log | Failed authentication recorded |
| To be collected | Wazuh SIEM | Linux event collected and evaluated, if available |
| To be collected | Investigation | Related attempts and account context reviewed |

Use the system's recorded timezone when documenting local time. Preserve the original timestamp and timezone in the evidence file.

## 5. Investigation and Analysis

### Authentication Service and Account

Identify which service generated the failure, such as SSH, and determine the username involved. Distinguish an invalid or unknown username from an incorrect password for an existing account when the log provides that detail.

### Source Context

Review the source address, source port, host, and authentication method when available. Determine whether the source is local, part of the lab network, or otherwise identifiable. Do not infer an external attacker from a private or loopback address alone.

### Pattern Analysis

Examine the number and frequency of failures, whether multiple usernames were targeted, and whether a successful authentication followed. A single failed attempt may be ordinary user error; repeated failures or broad username targeting may justify additional review.

### SIEM Analysis

Verify whether Wazuh collected the original Linux log entry and whether a rule generated an alert. Record the actual rule ID, description, level, and event groups from the evidence. Do not assume a rule ID based on a remembered or example configuration.

## 6. Severity Assessment

**Initial Assessment: Pending Event and Pattern Review**

Severity will depend on the authentication service, the number and frequency of failures, source context, targeted accounts, and whether successful access followed. One isolated failure should not automatically be classified as brute force or account compromise.

## 7. Recommended Response

1. Identify the authentication service and targeted account.
2. Validate whether the source address belongs to an expected lab system or user.
3. Review the frequency and distribution of failed attempts.
4. Check for successful logons associated with the same account or source.
5. Investigate unknown-user attempts and repeated failures for broader patterns.
6. Escalate only when the evidence indicates suspicious or unauthorized activity.
7. Preserve the relevant authentication log lines and Wazuh record.

## 8. Investigation Conclusion

This investigation will determine what Linux authentication failures were recorded, which account and service were involved, and whether Wazuh collected or detected the activity.

The conclusion will distinguish isolated authentication errors from repeated or otherwise suspicious patterns. The final disposition will be based on the actual endpoint and SIEM evidence.

## 9. Evidence Collected

### Linux Endpoint Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/linux-authentication-failure.log` | Sanitized authentication log excerpt | Pending collection |
| `screenshots/26-linux-authentication-failure-event.jpeg` | Terminal or log viewer showing the relevant authentication records | Planned |

### Wazuh Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/linux-authentication-failure-wazuh.json` | Sanitized Wazuh event or alert JSON | Pending collection |
| `screenshots/27-linux-authentication-failure-wazuh-details.jpeg` | Wazuh event and detection details | Planned |

Review usernames, private endpoint IP addresses, host-specific secrets, and any unrelated personal data before publication. Preserve useful lab identifiers consistently with the portfolio's evidence policy.

## 10. MITRE ATT&CK Mapping

Potentially relevant techniques depend on the observed authentication behavior. Repeated password guessing against SSH may be relevant to **Brute Force (T1110)**, including **Password Guessing (T1110.001)**, but a failed authentication event alone is not enough to confirm that technique.

Any Wazuh-provided mapping will be recorded as rule metadata and assessed separately from the investigation conclusion.

## 11. Skills Demonstrated

- Linux authentication log analysis
- SSH authentication monitoring, if present in collected evidence
- Linux account and service identification
- Source address interpretation
- Failed authentication pattern analysis
- Wazuh Linux endpoint monitoring
- Log and JSON evidence handling
- Event timeline construction
- Severity assessment and incident documentation
