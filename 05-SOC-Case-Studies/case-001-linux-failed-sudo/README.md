# Case 001 — Linux Failed Sudo Attempts

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | SOC-001 |
| Investigation | Linux Failed Sudo Attempts |
| Platform | Parrot Security OS |
| SIEM | Wazuh |
| Log Source | Linux authentication and sudo events |
| Detection Rule | Wazuh Rule 5404 |
| Alert Description | Three failed attempts to run sudo |
| Wazuh Alert Level | 10 |
| Investigation Type | Controlled Lab Simulation |

## 2. Executive Summary

A controlled authentication test was conducted on a monitored Linux endpoint to evaluate Wazuh's ability to detect repeated failed sudo authentication attempts.

Wazuh generated an alert identifying three failed attempts to execute a sudo command. The event was followed by a successful sudo execution, allowing the authentication activity to be reviewed in context.

The investigation demonstrates how repeated privilege-escalation authentication failures can be identified, correlated, and assessed using SIEM-generated telemetry.

## 3. Detection Details

The Wazuh alert identified the following activity:

- **Rule ID:** 5404
- **Rule Description:** Three failed attempts to run sudo
- **Alert Level:** 10
- **Affected Endpoint:** parrot-endpoint
- **Source User:** pwimawy
- **Target User:** root
- **Command:** `/usr/bin/whoami`
- **MITRE ATT&CK:** T1548.003 — Sudo and Sudo Caching

## 4. Investigation and Analysis

The alert indicated repeated authentication failures during an attempt to execute a privileged command through sudo.

The event details showed:

1. Three unsuccessful sudo authentication attempts.
2. A subsequent successful sudo execution.
3. The privileged command was `/usr/bin/whoami`.
4. The target account was `root`.

The surrounding event sequence is important. Multiple failed authentication attempts can indicate a password-entry mistake, user error, or attempted unauthorized privilege escalation. The subsequent successful execution provides additional context and should be considered before determining the security impact.

## 5. Severity Assessment

**Observed SIEM Severity:** Wazuh Level 10

**Analyst Assessment:** Low — Controlled Lab Activity

The Wazuh alert level indicates that the detection rule considers repeated sudo failures significant. However, the analyst assessment must account for the controlled test conditions.

The activity was intentionally generated for security monitoring validation. There is no evidence from this test alone of unauthorized access or malicious intent.

In a production environment, repeated sudo failures would warrant investigation of the initiating user, endpoint activity, surrounding authentication events, and whether subsequent privileged access was authorized.

## 6. Recommended Response

For a similar alert in a production environment:

1. Review the affected endpoint and source account.
2. Examine surrounding authentication and sudo events.
3. Determine whether the failed attempts were user error or suspicious activity.
4. Verify whether subsequent privileged execution was authorized.
5. Investigate related commands and processes if unauthorized access is suspected.
6. Escalate or contain the activity when supporting evidence indicates compromise.

## 7. Investigation Conclusion

The investigation confirmed that Wazuh successfully detected repeated failed sudo authentication attempts on the monitored Linux endpoint.

Reviewing the surrounding events provided additional context, including a subsequent successful privileged command execution.

This case demonstrates practical use of Wazuh alert monitoring, Linux authentication event analysis, privilege-escalation detection, and contextual severity assessment.

## 8. Evidence

### Structured Evidence
- `evidence/sudo-failed-attempt.json` — Raw Wazuh alert data for Rule 5404.

### Visual Evidence
Screenshots are maintained in the repository's central `screenshots/` directory.

- [08-linux-sudo-events.jpeg](../../screenshots/08-linux-sudo-events.jpeg) — Wazuh event overview showing related Linux sudo activity.
- [09-linux-sudo-alert-details.jpeg](../../screenshots/09-linux-sudo-alert-details.jpeg) — Detailed Wazuh alert information.

## 9. MITRE ATT&CK Mapping

| Technique ID | Technique | Relevance |
|---|---|---|
| T1548.003 | Sudo and Sudo Caching | The alert concerns attempted privilege escalation through sudo. |

## 10. Skills Demonstrated

- SIEM alert monitoring and triage
- Linux authentication event analysis
- Privileged command monitoring
- Wazuh rule interpretation
- Event correlation and contextual investigation
- Severity assessment
- Evidence documentation
- MITRE ATT&CK mapping
