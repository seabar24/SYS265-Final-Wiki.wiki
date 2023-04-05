# PFsense Firewall Setup:
- Snapshot

* Setting up WAN/LAN
- Should VLANs be set up: no (n)
- Enter the WAN interface name: vmx0
- Enter the LAN interface name: vmx1
- Do you want to proceed?: y

Set interface(s) IP addresses (option 2)
Pick 1 - WAN (vmx0)
- Configure IPv4 address WAN interface via DHCP?: n
- Enter your new WAN IPv4 address: 10.0.17.24
- Enter your new WAN IPv4 subnet bit count: 24
- For WAN enter the new IPv4 upstream gateway address: 10.0.17.2
- Configure IPv6 address WAN interface via DHCP6?: n
- Enter the new WAN IPv6 address: <ENTER> for none
- Do you want to revert to HTTP as the webConfigurator protocol?: n

Pick 2 - LAN (vmx1)
- Enter the new LAN IPv4 address: 172.16.1.2
- Enter the new LAN IPv4 subnet bit count: 24
- For a LAN press <ENTER> for none: <ENTER>
- Enter the LAN IPv6 address: <ENTER>
- Do you want to enable DHCP server on LAN?: n
- Do you want to revert to HTTP as the webConfigurator protocol?: n

When wks is up, navigate to https://172.16.1.2 using admin/pfsense creds.
- hostname: fw-team
- domain: team.local
- primary dns server: 8.8.8.8
- uncheck block RFC1918 private networks