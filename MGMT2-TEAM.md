# Ubuntu Management 2 Server Setup
- Snapshot

### Adding a new admin user:
- `sudo useradd team-adm`
- `sudo passwd team-adm`
- `sudo usermod -aG sudo team-adm`

### Netplan Install
- `apt-get netplan`
- `netplan generate`
- Edit the config file at `/etc/netplan/00-installer-config.yaml`
- Config File:

![image](https://user-images.githubusercontent.com/71162295/234927881-aef92a52-7733-4ad3-9f81-116d984ba4c8.png)

- `netplan apply`
- `systemctl reboot`

## Ansible Install
- `apt-get install ansible`
