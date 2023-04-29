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
- Go within Server Manager and add the DFS Management onto MGMT1
- Once installed, go within DFS Management and create the new namespace called `\\team.local\dfsshare`

![image](https://user-images.githubusercontent.com/71162295/235323367-e2846e50-46fa-4ec9-9402-46c870ac50e8.png)

- Go within `File Storage and Shares` >> `Shares` and create a new share named `dfsshare` for MGMT1-TEAM
- Within the `dfsshare` make a file called `SYS265` and add the Users Profiles and Home Directories within the respective folders

![image](https://user-images.githubusercontent.com/71162295/235323153-ce6d5026-fba8-4045-85d1-4a7e23057d0b.png)

- Now, go within the DFS Management and add the `SYS265` Folder to the namespace for dfs1 and dfs2

![image](https://user-images.githubusercontent.com/71162295/235323428-4c6278d0-8112-4bba-88f8-fcee4ceef462.png)
