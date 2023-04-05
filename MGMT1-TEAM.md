# Management System Setup:
- Snapshot

Using sconfig from command prompt: make updates manual
- IP: 172.16.1.14
- gateway: 172.16.1.2
- dns: 172.16.1.12
- hostname: mgmt1-team
- Join it to team.local
- REBOOT and log in to domain, not local host

Install the following features: 
- Role administration tools -> AD DS and AD LDS Tools, DHCP Server tools, DNS Server Tools, & File Services Tools
- Using server manager, add ad to the list of managed servers.
- Using 'Active Directory Users and Computers' create a normal user, and a named domain admin user. 

DNS
- Create a Reverse Lookup Zone for the 172.16.1 network
- Create an A record and PTR record for fw-team
- Add A records for dc and mgmt
- Log out and log in as team@team.local account

## Redundant Domain Controller Setup:
* ...