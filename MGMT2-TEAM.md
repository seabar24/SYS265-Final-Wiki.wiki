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
- `sudo apt install ansible sshpass python3-paramiko`
- Go within each Ansible node and add the file `team` to `/etc/sudoers.d`. Add the within the file:

![image](https://user-images.githubusercontent.com/71162295/234950249-45ebd21c-7a8c-458e-bb4d-228e99213069.png)

- From there, generate an RSA Key Pair and copy over the public key from MGMT2 to the nodes.
- Then, for passwordless ssh. Run these commands:

![image](https://user-images.githubusercontent.com/71162295/234952876-e17b943a-0830-47d5-b95b-8a3002bbbd36.png)

- Test it out by using the command `ssh <user>@<hostname>` and you should be able to ssh without needing the password or passphrase.

### Ansible Setup
- Make a directory called `ansible/roles`. Add the hostnames of the nodes into a file called `inventory.txt` and put each ones into groups for what OS they are running.

![image](https://user-images.githubusercontent.com/71162295/234952083-b6085ec0-a2f9-4f47-b1e4-86a535284ef9.png)

From there it's setting up the ansible playbooks to automate the different processes.


