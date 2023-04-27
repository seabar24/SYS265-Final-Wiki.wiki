Create a GPO to enable remote desktop
- Open Group Policy Management
- Right-click on your domain and select "Create a GPO in this domain and link it here"
- Name the GPO something relevant ("Enable Remote Desktop")

- On the new GPO, navigate to Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections.
- Right-click the policy setting “Allow users to connect remotely by using Remote Desktop Services” and select Edit. Now enable this policy setting by selecting Enabled. Click Apply and OK.

