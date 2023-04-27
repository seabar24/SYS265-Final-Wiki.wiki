| Requirement | Description | Test |
| --- | --- | --- |
| 1 | Redundant AD infrastructure using [[DC1-TEAM]] + [[DC2-TEAM]]. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via [[W1-TEAM]] + [[W2-TEAM]] + [[MGMT1-TEAM]]. | [[1]], [[2]], [[3]]|
| 1.1 | [[W1-TEAM]] and [[W2-TEAM]] has connectivity to internet via Name and IP Address using  setup DNS server [[DC1-TEAM]]. | [[1]] |
| 2 | [[DHCP1-TEAM]] and [[DHCP2-TEAM]] should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from [[W1-TEAM]]. | [[4]] |
| 3 | [[MGMT2-TEAM]] will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | [[6]] |
| 4 | [[UTIL-TEAM]] will be a system that you can provision with a new application via [[MGMT2-TEAM]] and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook. | [[7]] |
| 5 | [[MGMT1-TEAM]], [[DC1-TEAM]], [[DC2-TEAM]], [[DFS1-TEAM]], [[DFS2-TEAM]] and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems. | [[8]] |
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). | [[9]] |
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!) | [[10]] |
| 8 | Create a Domain Group Policy that allows [[W1-TEAM]] + [[W2-TEAM]] to remote desktop between one another. | [[11]] |
| 9 | Create a Domain Group Policy that applies corporate wallpaper to [[W1-TEAM]] + [[W2-TEAM]] + [[MGMT1-TEAM]]. | [[12]] |
| 10 | Create a Domain group policy that moves [[W1-TEAM]] and [[W2-TEAM]] user profiles and home directories to a DFS share. | [[5]] |
| 11 | Use Ansible to install an apt-package. | [[13]] |
| 12 | Use Ansible to install a yum package. | [[14]] |
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. | [[15]] |
| 14 | Use Ansible to add a new Windows domain user. | [[16]] |