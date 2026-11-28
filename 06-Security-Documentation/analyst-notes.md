# SOC Analyst Notes

## Purpose
A working notebook for recording observations, troubleshooting results, and lessons learned during SOC lab activities.

## Note Template

### Date
[YYYY-MM-DD]

### Activity
[What was being investigated or configured?]

### Environment
[Endpoint, operating system, and relevant services]

### Observations
[What was directly observed?]

### Findings
[What do the observations indicate?]

### Outstanding Questions
[What still needs verification?]

### Next Action
[What should be checked or performed next?]

---

## Lab Notes

### Wazuh Manager Connectivity
- Wazuh Manager: `wazuhserver`
- Manager IP: `192.168.122.206`
- Manager service: Confirmed active during the latest verification
- Linux agent `parrot-endpoint`: Active during the latest verification
- Windows agent `Windows-SOC-Endpoint`: Disconnected while its VM was powered off
- Windows agent connectivity and event collection still require verification with the VM running

Status: Initial analyst notebook created.
