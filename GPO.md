- Open group policy and right click on the domain and click create GPO in this domain/link it here
- Go to Computer configuration > windows settings > security settings > windows firewall with advanced security > windows firewall with advanced security, to inbound rules, and create a new rule
- Select Port in the New Inbound Rule and choose TCP and specific local port: 3389 
- Allow the connection
- Name The Rule
    > After this do:
        > Go to computer configuration, then policies, then administrative templates, then windows components, then remote desktop services, then remote desktop session host, and then connections
        > Select All users to connect remotely by using Remote Desktop Services to Enable
        > Go to computer configuration --> Policies --> Administrative Templates --> windows components --> Remote Desktop Services --> Remote Desktop Session Host --> Security and set require user authentication for remote connections by using network-level authentication to enable
> Close out of the GPO and run a gpupdate /force