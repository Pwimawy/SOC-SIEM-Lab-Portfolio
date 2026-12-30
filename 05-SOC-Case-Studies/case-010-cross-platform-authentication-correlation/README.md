# Case 010 — Cross-Platform Suspicious Authentication Correlation

## 1. Case Overview

| Field | Details |
|---|---|
| Case ID | 010 |
| Case Name | Cross-Platform Authentication Telemetry Analysis |
| Category | Cross-Platform Authentication Monitoring |
| Platforms | Parrot Security OS and Windows 11 Home |
| SIEM | Wazuh |
| Linux Endpoint | parrot-endpoint (Agent ID 001) |
| Windows Endpoint | Windows-SOC-Endpoint (Agent ID 002) |
| Primary Evidence | Linux PAM authentication failure and Windows Events 4624 / 4625 |
| Status | Finished |

## 2. Executive Summary

This case study examines authentication telemetry collected from Linux and Windows endpoints monitored by the Wazuh home SOC lab.

Three Wazuh records were reviewed:

- A Windows failed interactive logon (Event ID 4625).
- A Windows successful interactive logon (Event ID 4624).
- A Linux PAM authentication failure associated with the KDE screen-locker authentication process.

The investigation compares authentication outcomes, account context, source information, timestamps, and Wazuh detection metadata across both operating systems.

The records originate from different dates. Consequently, they do not establish a shared incident, common attacker, or coordinated authentication activity. The investigation demonstrates how a SOC analyst can compare telemetry across multiple endpoint platforms while maintaining appropriate evidentiary limitations.

## 3. Detection Details

### Linux Authentication Evidence

| Field | Value |
|---|---|
| Endpoint | parrot-endpoint |
| Agent ID | 001 |
| Hostname | parrot |
| Program | kscreenlocker_greet |
| Authentication Service | PAM (pam_unix) |
| Event Type | Authentication failure |
| Account | pwimawy |
| Source Address | Not recorded in the selected event |
| Syslog Timestamp | December 26, 2026, 04:43:57 |
| Wazuh Alert Timestamp | December 26, 2026, 04:44:00.258 UTC |
| Wazuh Rule ID | 5503 |
| Wazuh Rule Level | 5 |
| Wazuh Alert ID | rHOpsKIBXwXW1VUW0kjq |
| Alert Index | wazuh-alerts-4.x-2026.12.26 |
| MITRE Mapping | T1110.001 — Password Guessing (Wazuh detection metadata) |

The selected Linux record reports a PAM authentication failure for `pwimawy`, associated with `kscreenlocker_greet`. The event does not provide a remote source address or establish that the failure originated from an external actor.

### Windows Authentication Evidence

| Field | Failed Logon | Successful Logon |
|---|---|---|
| Endpoint | Windows-SOC-Endpoint | Windows-SOC-Endpoint |
| Agent ID | 002 | 002 |
| Hostname | Windows-SOC-EP | Windows-SOC-EP |
| Windows Event ID | 4625 | 4624 |
| Event Record ID | 32453 | 32672 |
| Target Account | Windows-SOC-Endpoint | Windows-SOC-Endpoint |
| Logon Type | 2 | 2 |
| Source Address | 127.0.0.1 | 127.0.0.1 |
| Authentication Package | Negotiate | Negotiate |
| Event Result | Audit Failure | Audit Success |
| Wazuh Rule ID | 60122 | 60118 |
| Wazuh Rule Level | 5 | 3 |
| MITRE Mapping | T1531 (Wazuh metadata) | T1078 (Wazuh metadata) |

The Windows failed logon record contains:

- Status: `0xC000006D`
- Substatus: `0xC000006A`
- Failure reason: Unknown user name or bad password.
- Process: `C:\Windows\System32\svchost.exe`

The successful logon record identifies the same target account and an interactive logon type. Both records show `127.0.0.1` as the source address, indicating loopback context rather than evidence of an external network source.

### Wazuh Detection

| Field | Details |
|---|---|
| Manager | wazuhserver |
| Linux Agent | 001 — parrot-endpoint |
| Windows Agent | 002 — Windows-SOC-Endpoint |
| Linux Rule | 5503, Level 5 |
| Windows Failed Logon Rule | 60122, Level 5 |
| Windows Successful Logon Rule | 60118, Level 3 |
| Collection Location | journald and EventChannel |
| Detection Platform | Wazuh |

## 4. Event Timeline

The following timestamps are expressed in UTC for comparison. Original event timestamps are retained in the JSON evidence.

| Date and Time (UTC) | Platform | Observation |
|---|---|---|
| November 4, 2026, 13:15:50 | Windows | Failed logon, Event ID 4625 |
| November 4, 2026, 15:16:55 | Windows | Successful logon, Event ID 4624 |
| December 26, 2026, 04:43:57 | Linux | PAM authentication failure |

The two Windows events occurred approximately two hours and one minute apart.

The Linux event occurred more than seven weeks after the Windows events. These timestamps do not support a single cross-platform incident timeline.

## 5. Investigation and Analysis

### Linux Event Review

The Linux Wazuh record identified a PAM authentication failure associated with the KDE screen-locker process `kscreenlocker_greet`.

The event identifies:

- Account: `pwimawy`
- Authentication component: `pam_unix`
- Process: `kscreenlocker_greet`
- Result: Authentication failure
- Wazuh rule: 5503, Level 5

The available record does not identify a remote source address or demonstrate repeated authentication attempts. The event therefore establishes a failed local authentication observation, not confirmed malicious password guessing.

### Windows Event Review

The Windows endpoint produced two authentication records.

**Failed authentication — Event ID 4625**

The record shows a failed interactive logon for `Windows-SOC-Endpoint`. The failure status and substatus indicate an unknown user name or bad password, with the substatus identifying an incorrect password condition.

The source address was `127.0.0.1`, and the associated process was `svchost.exe`.

**Successful authentication — Event ID 4624**

The second record shows a successful interactive logon for `Windows-SOC-Endpoint`.

The record also identifies `127.0.0.1` as the source address and `Negotiate` as the authentication package.

These events are separate observations. Their timestamps do not establish that the successful logon resolved or followed directly from the earlier failed attempt.

### Cross-Platform Comparison

The selected records were compared using their available authentication attributes.

| Comparison Attribute | Windows | Linux |
|---|---|---|
| Authentication mechanism | Windows Security authentication events | PAM |
| Failed authentication | Yes | Yes |
| Successful authentication | Yes | Not represented in selected evidence |
| Account context | Windows-SOC-Endpoint | pwimawy |
| Source address | 127.0.0.1 | Not recorded |
| Event dates | November 4, 2026 | December 26, 2026 |
| Endpoint | Windows-SOC-EP | parrot |

The comparison identifies authentication failures on both platforms, but the evidence does not establish a common account, source address, event sequence, or time window.

The Windows loopback address cannot be treated as an external source, and the Linux event contains no comparable source address.

**Correlation result: No reliable cross-platform relationship established.**

The records are useful for demonstrating how authentication telemetry differs between operating systems and how an analyst evaluates the limits of available evidence.

### SIEM Analysis

Wazuh successfully provided visibility into the selected authentication events from both endpoint agents.

The investigation reviewed:

- Linux authentication telemetry collected through journald.
- Windows Security events collected through EventChannel.
- Wazuh rule IDs, severity levels, timestamps, and MITRE metadata.
- Endpoint and account context contained in the original records.

The selected alerts demonstrate centralized monitoring across heterogeneous endpoints. However, alert co-occurrence in a SIEM does not independently establish a shared security incident.

## 6. Severity Assessment

**Assessment: Informational / Low — No confirmed cross-platform incident.**

The individual Wazuh alerts carry rule levels 3 and 5. These are detection-rule severity values, not proof of compromise.

The selected evidence establishes authentication failures and a separate successful Windows logon. It does not establish unauthorized access, repeated brute-force activity, a shared attacker, or coordinated behavior between the Linux and Windows endpoints.

No confirmed cross-platform incident was identified from the available records.

## 7. Recommended Response

1. Review failed authentication events in the context of the affected endpoint and authentication mechanism.
2. Investigate repeated failures when additional records establish a meaningful pattern.
3. Review successful logons for unexpected accounts, logon types, or source context.
4. Distinguish loopback, local, and remote authentication sources.
5. Normalize timestamps before performing cross-platform correlation.
6. Compare multiple independent indicators before attributing events to a common source.
7. Retain original Wazuh JSON records and endpoint evidence for future investigation.

## 8. Investigation Conclusion

This investigation demonstrated cross-platform authentication monitoring using Wazuh across a Linux and Windows home SOC environment.

Three authentication records were examined: one Linux PAM failure, one Windows failed logon, and one Windows successful logon.

Although both operating systems generated authentication-related alerts, the selected records occurred on different dates and contain no reliable shared source or identity context. The Windows events also use a loopback source address, while the Linux record does not provide a source address.

The investigation therefore concludes that **no reliable cross-platform correlation was established**.

The case demonstrates the importance of comparing endpoint telemetry, validating timestamps and source context, and avoiding unsupported conclusions when investigating authentication activity.

## 9. Evidence Collected

### Linux Endpoint Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/linux-pam-authentication-failure.json` | Wazuh JSON record for Linux PAM authentication failure | Collected |
| Root `screenshots/` directory | Linux authentication evidence screenshot, referenced from the repository root | Existing evidence |

### Windows Endpoint Evidence

| Evidence | Description | Status |
|---|---|---|
| `evidence/windows-failed-logon-event.json` | Wazuh JSON record for Windows Event ID 4625 | Collected |
| `evidence/windows-successful-logon-event.json` | Wazuh JSON record for Windows Event ID 4624 | Collected |
| `../../screenshots/28-windows-failed-logon-event.jpeg` | Windows failed logon evidence | Existing evidence |
| `../../screenshots/29-windows-successful-logon-event.jpeg` | Windows successful logon evidence | Existing evidence |

### Wazuh Investigation Evidence

The three JSON records above preserve the selected Wazuh alert data, including endpoint information, event details, timestamps, rule metadata, and alert identifiers.

The records were reviewed individually and compared using their available authentication attributes. No separate combined correlation alert was generated or claimed.

All public evidence should retain the existing sanitization of private endpoint IP addresses and unique account SIDs.

## 10. MITRE ATT&CK Mapping

The following mappings were present in the Wazuh detection records:

| Platform | Wazuh Rule | Technique | Interpretation |
|---|---|---|---|
| Linux | 5503 | T1110.001 — Password Guessing | Wazuh mapping for the PAM authentication failure |
| Windows Failed Logon | 60122 | T1531 — Account Access Removal | Wazuh detection metadata |
| Windows Successful Logon | 60118 | T1078 — Valid Accounts | Wazuh detection metadata |

These are mappings supplied by the detection rules. They do not independently confirm that the observed events involved the corresponding adversarial behavior.

## 11. Skills Demonstrated

- Linux PAM authentication log analysis
- Windows Security Event Log analysis
- Windows Event ID 4624 and 4625 interpretation
- Cross-platform SIEM monitoring
- Wazuh multi-agent investigation
- Timestamp normalization
- Authentication source and account comparison
- Evidence-based event correlation
- JSON evidence handling
- Detection metadata interpretation
- Severity assessment
- Incident investigation documentation
