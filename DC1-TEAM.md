# Domain Controller 1 Setup:
- snapshot
* using sconfig, configure network settings:
- IP: 172.16.1.12
- netmask: 255.255.255.0
- gateway: 172.16.1.2
- preferred dns: 172.16.1.2
- computer name: dc1-team
- REBOOT

***

Installing AD on server core using powershell:
- _Install-WindowsFeature AD-Domain-Services -IncludeManagementTools_
- _Install-ADDSForest -DomainName fatima.local_