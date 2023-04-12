# CentOS 7 DHCP Server 1 Setup:
- Snapshot

### Adding a new admin user:
- sudo adduser team
- sudo passwd team
- sudo usermod -aG wheel team

### Changing existing user password:
- sudo champuser passwd

### Networking/hostname:
- sudo nmtui
  - \*Press Enter On* **Edit a connection**
    - \*Press Enter On* **ens192**
      - Adapter settings:
        - Addresses: 172.16.1.10/24
        - Gateway: 172.16.1.2
        - DNS servers 172.16.1.12, 172.16.1.13
        - Search domains team.local
    - \*Press Enter On* **\<OK>**
    - \*Press Enter On* **\<Back>**
    - \*Press Enter On* **Set system hostname**
      - dhcp1-team
      - \*Press Enter On* **\<OK>**
    - \*Press Enter On* **Quit**
***
### DHCP Config:
- sudo -i
- yum install dhcpd -y
- vi /etc/dhcp/dhcpd.conf  
![image](https://user-images.githubusercontent.com/39593578/231317437-c640b076-cb52-4499-8c83-953b221f010f.png)  
- systemctl start dhcpd  
- systemctl enable dhcpd
- systemctl status dhcpd
- firewall-cmd --add-service=dhcp --permanent
- firewall-cmd --reload
- firewall-cmd --list-all