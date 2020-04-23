# Initial Firewall Configuration and Setup
* Go to W1 and enter the command prompt
* Allow port 3389 through the firewall to allow for RDP (This will be touched upon more later)
  - `netsh advfirewall firewall add rule name="Inbound Rule for RDP Port 3389" dir=in action=allow protocol=TCP localport==3389`
* Do the same thing on W2

## Creating OU's
* Go to Active Directory Users and Computers on MGMT1
* Create a new OU called "RDP Enabled"
  - Action -> New -> Organizational Unit
* Move W1 and W2 into the OU
  - Click on Computers
  - Right click on W1, click on Move, and move it to the new OU you just made
  - Do the same for W2

## Group Policy Management Editor for RDP
* Open Group Policy Management Editor
* Create a new GPO
  - Right click on your new OU
  - Click on "Create a GPO in this domain, and Link it here"
  - Name it "RDP"
* Edit GPO to allow RDP between W1 and W2
  - Right click on your new GPO
  - Click on "Edit..."
  - Go to Computer Configuration -> Policies -> Administrative Templates -> Windows Components -> Remote Desktop Services -> Remote Desktop Session Host -> Connections
  - Right click on "Allow users to connect remotely by using Remote Desktop Services" and click Edit
  - On the left hand side of the page click on Enabled and then press "Apply" and "OK".