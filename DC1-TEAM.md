# Domain Controller 1 Setup:
- Snapshot

using sconfig, configure network settings:
- IP: 172.16.1.12
- Subnet Mask: 255.255.255.0
- Gateway: 172.16.1.2
- Preferred DNS: 172.16.1.2
- Computer Name: dc1-team
- REBOOT

***

Installing AD on server core using powershell:
- _Install-WindowsFeature AD-Domain-Services -IncludeManagementTools_
- _Install-ADDSForest -DomainName team.local_