# Risk Register — Home SOC Lab

Rating scale: Low, Medium, High.

## R-001 — Unauthorized access through password guessing

| Field | Entry |
|---|---|
| Asset | Windows 11 endpoint and its local accounts |
| Preventive control | Lockout after 10 failures within 10 minutes, for 10 minutes (configured, not yet tested) |
| Detective control | Wazuh rule 60122 on failed logons |
| Gaps | Minimum password length is 0; no password history |
| Likelihood | Low: lab VM, assumed not reachable from outside networks |
| Impact | Medium: access to a local account and its data; reassess as High if the account is an administrator |
| Recommendation | Require at least 14 characters; test the lockout; consider MFA |
| Related observation | Passwords expire every 42 days; NIST SP 800-63B advises against forced periodic changes without evidence of compromise |
| Status | Open |
| NIST CSF 2.0 | PR.AA-01, PR.AA-03, DE.CM-03, DE.CM-09 |

## Evidence

- [Case 002 — Windows Failed Logon](../../05-SOC-Case-Studies/case-002-windows-failed-logon/README.md)
- [Sigma rule: wrong-password logon failure](https://github.com/Pwimawy/sigma-rules-home-lab/blob/main/rules/windows/win_security_failed_logon_wrong_password.yml) (not yet tested)
- `net accounts` output: lockout threshold 10, duration 10 minutes, observation window 10 minutes, minimum password length 0, maximum password age 42 days, password history none
