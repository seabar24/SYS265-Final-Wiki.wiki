# CentOS 7 Util Box Setup:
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
        - Addresses: 172.16.1.15/24
        - Gateway: 172.16.1.2
        - DNS servers 172.16.1.12, 172.16.1.13
        - Search domains team.local
    - \*Press Enter On* **\<OK>**
    - \*Press Enter On* **\<Back>**
    - \*Press Enter On* **Set system hostname**
      - util-team
      - \*Press Enter On* **\<OK>**
    - \*Press Enter On* **Quit**

### Adding Util-Team to team.local domain
- `yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python`

- `realm join --user=team-adm team.local`

- `realm list` to verify you have joined domain.