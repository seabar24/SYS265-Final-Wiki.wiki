# Domain Controller 2 Setup:
* Snapshot

using sconfig, configure network settings:
- IP: 172.16.1.13
- Subnet Mask: 255.255.255.0
- Gateway: 172.16.1.2
- Preferred DNS: 172.16.1.12
- Alt DNS: 172.16.1.2
- Computer Name: dc2-team

Installing AD on server core using powershell:
- `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

## Redundancy Setup:
* on [[MGMT1-TEAM]]
