# Windows Workstation 2 Setup:
- Snapshot

change adapter settings
- IP address: 172.16.1.150
- Subnet Mask: 255.255.255.0
- Gateway: 172.16.1.2
- DNS: 172.16.1.2
- Computer Name: w2-team

Adding a new local account:
- Click on the magnifying glass and search 'lusrmgr.msc'. After adding user, add them to the Administrators group.

To set a hostname and add to domain:
- Open file explorer, right click 'This PC' and click properties. On the page it opens on, find the subheader 'Computer name, domain, and workgroup settings' and change the settings.
- Reboot after changes

***
- In adapter settings, change DNS to 172.16.1.12 and then join the team.local domain
 
After redundancy:
- IP address: 172.16.1.150
- Subnet Mask: 255.255.255.0
- Gateway: 172.16.1.2
- DNS: 172.16.1.12, 172.16.1.13