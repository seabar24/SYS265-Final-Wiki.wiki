# CentOS 7 DHCP Server 1 Setup:
- Snapshot

### Adding a new admin user:
- sudo adduser team
- sudo passwd team
- sudo usermod -aG wheel team

### Changing existing user password:
- sudo champuser passwd

### Networking/hostname:
- sudo -i
- nmtui
  - \*Press Enter On* **Edit a connection**
    - \*Press Enter On* **ens192**
      - Adapter settings:
        - Addresses: 172.16.1.10/24
        - Gateway: 172.16.1.2
        - DNS servers 172.16.1.12, 172.16.1.13
        - Search domains team.local

***
- In adapter settings, change DNS to 172.16.1.12 and then join the team.local domain
 
After redundancy:
- IP address: 172.16.1.100
- Subnet Mask: 255.255.255.0
- Gateway: 172.16.1.2
- DNS: 172.16.1.12, 172.16.1.13