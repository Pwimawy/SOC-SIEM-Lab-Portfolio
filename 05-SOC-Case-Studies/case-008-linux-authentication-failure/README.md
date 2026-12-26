# Case 008 — Linux Authentication Failure Analysis

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | 008 |
| Case Name | Linux Authentication Failure Analysis |
| Category | Linux Authentication Monitoring |
| Platform | Parrot Security OS |
| SIEM | Wazuh |
| Log Source | Linux Journald / PAM |
| Authentication Application | KDE Screen Locker |
| Wazuh Rule ID | 5503 |
| Wazuh Rule Level | 5 |
| Investigation Type | Controlled Authentication Failure |
| Status | Wazuh Evidence Collected |
| Disposition | Benign — Controlled Lab Simulation |

## 2. Executive Summary

This case study examines Linux authentication failure monitoring through Pluggable Authentication Modules (PAM), system journal logs, and Wazuh SIEM.

A controlled authentication failure was generated on the Parrot Security OS endpoint by entering an intentionally incorrect password at the KDE screen lock.

The authentication failure was recorded by the KDE screen locker process `kscreenlocker_greet` and processed through the `pam_unix` authentication module.

Wazuh collected the event from the Linux journald log source and evaluated it under Rule ID 5503, titled **PAM: User login failed**, with a rule level of 5.

The event identified the local account `pwimawy` as the account involved in the unsuccessful authentication attempt.

The original log did not contain a remote host address (`rhost`), indicating that the observed event did not identify an external authentication source.

The investigation demonstrates how a SOC analyst can monitor Linux authentication failures, interpret PAM log entries, inspect authentication context, and distinguish local authentication failures from suspected remote attacks.

## 3. Detection Details

### Linux Authentication Event

| Field | Value |
|---|---|
| Hostname | parrot |
| Agent Name | parrot-endpoint |
| Agent ID | 001 |
| Log Source | journald |
| Authentication Service | PAM |
| Authentication Module | pam_unix(kde:auth) |
| Program Name | kscreenlocker_greet |
| Process ID | 13836 |
| Username | pwimawy |
| UID | 1000 |
| EUID | 1000 |
| Authentication Result | Failure |
| Original Log Timestamp (UTC) | December 26, 2026, 04:43:57 |
| Original Log Timestamp (PHT) | December 26, 2026, 12:43:57 PM |
| Remote Host | Not recorded |

### Wazuh Detection

| Field | Value |
|---|---|
| Agent Name | parrot-endpoint |
| Agent ID | 001 |
| Manager | wazuhserver |
| Wazuh Rule ID | 5503 |
| Rule Description | PAM: User login failed |
| Rule Level | 5 |
| Rule Groups | pam, syslog, authentication_failed |
| MITRE ATT&CK | T1110.001 |
| Technique | Password Guessing |
| Tactic | Credential Access |
| Wazuh Event Timestamp (UTC) | December 26, 2026, 04:44:00.258 |
| Wazuh Alert Timestamp (PHT) | December 26, 2026, 12:44:00.258 PM |
| Index | wazuh-alerts-4.x-2026.12.26 |
| Wazuh Alert ID | rHOpsKIBXwXW1VUW0kjq |

## 4. Event Timeline

| Date and Time (PHT) | Source | Observation |
|---|---|---|
| Dec 26, 2026, 12:43:57 PM | KDE Screen Locker | Controlled unsuccessful authentication recorded |
| Dec 26, 2026, 12:44:00 PM | Wazuh | Event evaluated under Rule ID 5503 |

Wazuh recorded the alert approximately 3 seconds after the original log timestamp.

The collected event demonstrates successful forwarding of Linux authentication telemetry from the Parrot endpoint to the Wazuh manager.

## 5. Investigation and Analysis

The investigation examined the unsuccessful authentication event, the application responsible for the authentication request, and the available source information.

### Authentication Failure Analysis

The original log message was:

`Dec 26 04:43:57 parrot kscreenlocker_greet[13836]: pam_unix(kde:auth): authentication failure; logname=pwimawy uid=1000 euid=1000 tty= ruser= rhost= user=pwimawy`

The log identifies:

| Field | Observed Value |
|---|---|
| Application | kscreenlocker_greet |
| Authentication Module | pam_unix |
| Service | kde:auth |
| Username | pwimawy |
| UID | 1000 |
| EUID | 1000 |
| Result | Authentication failure |
| Remote Host | Empty |

The event indicates that the KDE screen locker recorded an unsuccessful authentication attempt for the local account.

### PAM Analysis

PAM is the Linux authentication framework used by applications and services to perform authentication and account checks.

In this event, `pam_unix` handled the authentication request associated with the KDE screen locker.

The failure was recorded in the system journal and subsequently collected by the Wazuh agent.

### Source Address Analysis

The original log contained an empty `rhost` field.

This means that the event did not identify a remote host responsible for the authentication request.

The available evidence supports a local graphical authentication failure rather than a confirmed remote login attempt.

### Wazuh Detection Analysis

Wazuh collected the authentication failure and generated the following detection:

- Rule ID: 5503
- Description: PAM: User login failed
- Rule Level: 5
- Rule Groups: pam, syslog, authentication_failed

The rule classified the event as an authentication failure and included a MITRE ATT&CK mapping for Password Guessing (T1110.001).

This mapping is detection-rule metadata. A single failed authentication event does not independently establish password guessing or brute-force activity.

### Related Authentication and Audit Events

Other authentication-related events were reviewed during the investigation.

A December 25 KDE authentication failure and a corresponding `unix_chkpwd` password-check failure were identified as separate historical observations.

Two additional Rule 2501 events were also examined. Their original messages came from Lynis security audit checks:

- `Logging failed login attempts [ DISABLED ]`
- A recommendation to install fail2ban.

These were not actual failed authentication attempts. They were excluded from the failed-login event count because their original log content represented security audit findings and hardening recommendations.

This demonstrates the importance of validating the original log message instead of relying exclusively on a Wazuh rule description.

## 6. Severity Assessment

**Assigned Severity: Informational / Low**

The investigation identified a controlled local authentication failure involving the KDE screen locker.

The available evidence establishes:

- An unsuccessful authentication attempt.
- The local account involved.
- The authentication application and PAM module.
- No recorded remote source host.
- Successful Wazuh collection and detection.

No evidence of unauthorized remote access, account compromise, or brute-force activity was established.

The Wazuh Rule Level 5 represents the configured detection priority, not automatic confirmation of a security incident.

## 7. Recommended Response

For Linux authentication failure events, a SOC analyst should:

1. Identify the account involved in the failed authentication.
2. Determine which application or service generated the event.
3. Examine the PAM module and original authentication message.
4. Identify whether the attempt originated locally or remotely.
5. Review surrounding authentication failures for repeated patterns.
6. Correlate related PAM, syslog, SSH, and system journal events.
7. Investigate repeated failures, unexpected accounts, or unfamiliar remote sources.
8. Escalate when evidence suggests credential guessing, brute-force activity, or unauthorized access.

For this controlled lab investigation, no remediation was required.

## 8. Investigation Conclusion

The investigation successfully identified and analyzed a Linux authentication failure recorded by the KDE screen locker on the Parrot Security OS endpoint.

The original log identified `pwimawy` as the account involved in the unsuccessful authentication attempt.

Wazuh collected the event from journald and evaluated it under Rule ID 5503 with a detection level of 5.

The event contained no recorded remote host address, and the available evidence supports a local graphical authentication failure.

Additional authentication-related and Lynis audit events were reviewed to distinguish genuine authentication failures from unrelated security audit findings.

No malicious activity, remote attack, or account compromise was established.

**Final Disposition: Benign — Controlled Lab Simulation.**

## 9. Evidence Collected

### Linux Endpoint Evidence

| Evidence | Description |
|---|---|
| `evidence/linux-authentication-failure-wazuh.json` | Sanitized Wazuh JSON record containing the original authentication failure log and detection metadata |
| `evidence/linux-authentication-failure.log` | Original Parrot journald entry, if separately exported |
| `screenshots/26-linux-authentication-failure-journal.jpeg` | Optional Parrot terminal capture showing the original journald authentication failure |

### Wazuh Evidence

| Evidence | Description |
|---|---|
| `screenshots/25-linux-authentication-failure-wazuh-details.jpeg` | Wazuh event details showing the authentication failure, agent, rule, and original log message |

The Wazuh JSON and screenshot preserve the event details required for the investigation.

The private agent IP address has been redacted from public evidence. The local username, hostname, UID, application name, and authentication details are retained for technical context.

## 10. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Brute Force: Password Guessing | T1110.001 | Referenced by the Wazuh authentication failure rule |

Wazuh Rule 5503 includes the MITRE ATT&CK mapping for T1110.001, associated with the Credential Access tactic.

The mapping is retained as detection-rule metadata.

The observed event represents one controlled unsuccessful authentication attempt. It does not independently establish adversarial password guessing or a brute-force attack.

## 11. Skills Demonstrated

- Linux authentication monitoring
- PAM authentication analysis
- KDE screen locker authentication investigation
- Journald log analysis
- Wazuh SIEM event monitoring
- Failed authentication detection
- Authentication source analysis
- Linux user and UID identification
- Original log message interpretation
- Detection false-positive assessment
- JSON evidence handling
- Security event timeline construction
- MITRE ATT&CK framework awareness
- Incident severity assessment
- SOC investigation documentation
