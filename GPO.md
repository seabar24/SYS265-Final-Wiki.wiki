### Allowing RDP between W1 & W2
- Open Group Policy Management
- Right-click on your domain and select "Create a GPO in this domain and link it here"
- Name the GPO something relevant ("Enable Remote Desktop")
- In the Group policy management editor, navigate to Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections and enable "Allow users to connect remotely by using Remote Desktop Services" 
- In the Group policy management editor, navigate to Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Security, enable "Require user authentication connections by using Network Level Authentication  
- In the Group Policy Management Editor, go to Computer Configuration > Windows Settings > Security Settings > Windows Defender Firewall with Advanced Security. Right-click the Inbound Rules section and select New Rule. Allow Port 3389/TCP through Windows Firewall.

in cmd, `gpupdate /force` to update the policy

### Corporate wallpaper to W1, W2, & MGMT1