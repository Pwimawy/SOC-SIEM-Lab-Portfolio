# Case 001 — Linux Failed Sudo Attempts

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | SOC-001 |
| Investigation | Linux Failed Sudo Attempts |
| Platform | Parrot Security OS |
| SIEM | Wazuh |
| Endpoint | parrot-endpoint |
| Log Source | Linux sudo authentication events |
| Detection Rule | 5404 |
| Alert Description | Three failed attempts to run sudo |
| Wazuh Alert Level | 10 |
| Investigation Type | Controlled Lab Simulation |
| MITRE ATT&CK | T1548.003 — Sudo and Sudo Caching |

## 2. Executive Summary

A controlled authentication test was conducted on a monitored Linux endpoint to evaluate Wazuh's ability to detect repeated failed sudo authentication attempts.

Wazuh generated a Level 10 alert after three incorrect sudo password attempts. A subsequent event recorded successful sudo execution targeting the root account.

Both events were reviewed and correlated using their timestamps, endpoint, source account, terminal, working directory, and executed command.

The investigation demonstrates the detection and analysis of repeated privileged authentication failures, followed by successful privileged command execution.

## 3. Detection Details

### Initial Alert — Failed Sudo Authentication

| Field | Value |
|---|---|
| Wazuh Rule ID | 5404 |
| Description | Three failed attempts to run sudo |
| Alert Level | 10 |
| Source User | LAB_USER |
| Target User | root |
| Terminal | `pts/2` |
| Working Directory | `/home/LAB_USER` |
| Command | `/usr/bin/whoami` |
| Endpoint | parrot-endpoint |
| Event Time (UTC) | 2026-11-30 02:46:01 |

The alert's full log recorded three incorrect password attempts while executing a sudo command.

### Correlated Event — Successful Sudo Execution

| Field | Value |
|---|---|
| Wazuh Rule ID | 5402 |
| Description | Successful sudo to ROOT executed |
| Alert Level | 3 |
| Source User | LAB_USER |
| Target User | root |
| Terminal | `pts/2` |
| Working Directory | `/home/LAB_USER` |
| Command | `/usr/bin/whoami` |
| Endpoint | parrot-endpoint |
| Event Time (UTC) | 2026-11-30 02:46:39 |

The second event recorded successful execution of the same command through sudo.

Both events involved the same endpoint, source account, target account, terminal, working directory, and command.

## 4. Event Timeline

| Time (UTC) | Rule ID | Event | Level |
|---|---:|---|---:|
| 02:46:01 | 5404 | Three failed sudo authentication attempts | 10 |
| 02:46:39 | 5402 | Successful sudo execution as root | 3 |

The successful execution occurred approximately 38 seconds after the failed authentication alert.

## 5. Investigation and Analysis

The initial alert identified repeated authentication failures during an attempt to execute a privileged command through sudo.

The subsequent successful event shared the same endpoint, source account, target account, terminal, working directory, and command.

The correlation established the following:

1. Three incorrect sudo password attempts were recorded.
2. Wazuh generated Rule 5404 to identify the repeated failures.
3. A subsequent event recorded successful sudo execution.
4. The executed command was `/usr/bin/whoami`, targeting the root account.
5. Both events shared consistent contextual fields, supporting their correlation as part of the same controlled test.

The successful event provides important context, but does not independently establish malicious activity or unauthorized access.

## 6. Severity Assessment

**Wazuh Alert Level:** 10

**Analyst Disposition:** Benign — Controlled Lab Simulation

The Wazuh rule assigned Level 10 to the repeated failed sudo attempts. This represents the detection rule's alert severity and is not, by itself, a confirmed high-severity security incident or measure of actual compromise.

The events were intentionally generated as part of a controlled lab exercise. There is no evidence from this simulation of an actual compromise.

In a production environment, repeated sudo failures followed by successful privileged execution would warrant further investigation to establish whether the activity was authorized.

## 7. Recommended Response

For a similar alert in a production environment:

1. Identify the affected endpoint and initiating account.
2. Review surrounding authentication and sudo events.
3. Correlate failed authentication attempts with subsequent successful privileged activity.
4. Verify whether the privileged command was authorized.
5. Review related process and system activity for additional indicators.
6. Escalate and apply appropriate containment measures if unauthorized access is suspected.

## 8. Investigation Conclusion

Wazuh successfully detected three failed sudo authentication attempts through Rule 5404.

Correlation with Rule 5402 established that a successful sudo execution targeting root occurred approximately 38 seconds later.

The controlled test validated Wazuh's ability to detect repeated sudo authentication failures and provided an opportunity to practice event correlation and contextual severity assessment.

## 9. Evidence

### Structured Evidence

- `evidence/sudo-failed-attempt.json` — Sanitized Wazuh Rule 5404 event.
- `evidence/sudo-successful-execution.json` — Sanitized Wazuh Rule 5402 event.

### Visual Evidence

Screenshots are maintained in the repository's central `screenshots/` directory.

- [08-linux-sudo-events.jpeg](../../screenshots/08-linux-sudo-events.jpeg) — Wazuh event overview showing related Linux sudo activity.
- [09-linux-sudo-alert-details.jpeg](../../screenshots/09-linux-sudo-alert-details.jpeg) — Detailed Rule 5404 alert information.

## 10. MITRE ATT&CK Mapping

| Technique ID | Technique | Relevance |
|---|---|---|
| T1548.003 | Sudo and Sudo Caching | The events concern attempted and successful privilege escalation through sudo. |

## 11. Skills Demonstrated

- SIEM alert monitoring and triage
- Linux authentication event analysis
- Privileged command monitoring
- Wazuh detection rule interpretation
- Event correlation and timeline reconstruction
- Contextual severity assessment
- Evidence collection and documentation
- MITRE ATT&CK mapping

---

**Analyst Note:** This investigation was conducted in an authorized home SOC lab. Conclusions are based on the available event data and supporting evidence.
