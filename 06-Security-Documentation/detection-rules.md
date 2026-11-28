# Detection Rules and Event Reference

## Overview
This document tracks Wazuh alerts and Windows Security Event IDs relevant to the lab's detection and investigation exercises.

## Linux — Wazuh Events

| Wazuh Rule ID | Observed Activity | Investigation Focus |
|---|---|---|
| 5401 | Failed sudo authentication | Determine whether the failure was accidental or suspicious |
| 5404 | Multiple failed sudo attempts | Review frequency, surrounding activity, and subsequent successful authentication |

## Windows — Security Event IDs

| Event ID | Activity | Investigation Focus |
|---|---|---|
| 4624 | Successful logon | Identify account, logon type, and source |
| 4625 | Failed logon | Review account, failure reason, and logon type |
| 4720 | User account created | Verify whether the creation was authorized |
| 4726 | User account deleted | Determine who deleted the account and why |
| 4732 | Member added to a security-enabled local group | Check for unauthorized privilege changes |
| 4733 | Member removed from a security-enabled local group | Verify whether the removal was authorized |

## Validation Notes
- Wazuh Rule IDs and Windows Event IDs are different identifiers.
- Event descriptions are investigation references, not proof of malicious activity.
- Record the actual alert details and supporting evidence for each case.
- Confirm rule IDs and event details against the observed lab data before drawing conclusions.

Status: Initial detection reference created.
