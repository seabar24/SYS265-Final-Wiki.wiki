# Management System Setup:
- Snapshot

Using sconfig from command prompt: make updates manual
- IP address: 172.16.1.14
- Gateway: 172.16.1.2
- DNS: 172.16.1.12
- Computer Name: mgmt1-team
- Join it to team.local
- REBOOT and log in to domain, not local host

Install the following features: 
- Role administration tools -> AD DS and AD LDS Tools, DHCP Server tools, DNS Server Tools, & File Services Tools
- Using server manager, add dc1 to the list of managed servers.
- Using 'Active Directory Users and Computers' create a normal user, and a named domain admin user. 

DNS
- Create a Reverse Lookup Zone for the 172.16.1 network
- Create an A record and PTR record for fw-team
- Add A records for dc and mgmt
- Log out and log in as team@team.local account

***

## Redundant Domain Controller Setup:
- Using server manager, add dc2 to the list of managed servers.
- Make sure dc2 is configured with a computer name, static IP
- On server manager, on dc2, select role-based or featured-based installation and download "Active Directory Domain Services"
- Join dc2 to team.local
- Promote dc2 to a domain controller and select "Add a domain controller to an existing domain" and put team.local. DNS server and Global Catalog should be selected and enter the Directory Services Restore Mode password.
- Verify the completion by opening "Active Directory Users and Computers" on dc2 and you should see the same things as dc1 

***

## DFS Share Setup:
- ...