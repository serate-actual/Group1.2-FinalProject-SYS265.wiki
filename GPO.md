# Initial Firewall Configuration and Setup
* Go to W1 and enter the command prompt
* Allow port 3389 through the firewall to allow for RDP (This will be touched upon more later)
  - `netsh advfirewall firewall add rule name="Inbound Rule for RDP Port 3389" dir=in action=allow protocol=TCP localport==3389`
* Do the same thing on W2

## Creating OU's
* Go to Active Directory Users and Computers on MGMT1
* Create a new OU called "Workstations"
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
  - Name it "Workstation Policy"
* Edit GPO to allow RDP between W1 and W2
  - Right click on your new GPO
  - Click on "Edit..."
  - Go to Computer Configuration -> Policies -> Administrative Templates -> Windows Components -> Remote Desktop Services -> Remote Desktop Session Host -> Connections
  - Right click on "Allow users to connect remotely by using Remote Desktop Services" and click Edit
  - On the left hand side of the page click on Enabled and then press "Apply" and "OK".
* Go to the command prompt on W1 and W2 and run the command "gpupdate /force". Then reboot them

## Group Policy Management Editor for Corporate Wallpaper
* Download a background off of the internet and name it "Corporate.jpg". Save it to your file share. In this case, we will save it in "//dfs1/dfs1".
* Go to Active Directory Users and Computers on MGMT1
* Create a new OU called "Corporate Wallpaper"
  - Action -> New -> Organizational Unit
* Move MGMT1 into the OU
  - Click on Computers
  - Right click on MGMT1, click on Move, and move it to the new OU you just made
* Move "Workstations" OU into "Corporate Wallpaper" OU. This allows the Corporate wallpaper to be applied to MGMT1, W1, and W2, but prevents MGMT1 from having RDP enabled.
  - Right click on "Workstations" OU
  - Click on "Move" and move it into the "Corporate Wallpaper" OU
* Open Group Policy Management Editor
* Create a new GPO
  - Right click on the "Corporate Wallpaper" OU
  - Click on "Create a GPO in this domain, and Link it here"
  - Name it "Corporate Wallpaper"
* Edit GPO to apply the wallpaper
  - Right click on your new GPO
  - Click on "Edit..."
  - Go to User Configuration -> Policies -> Administrative Templates -> Desktop -> Desktop
  - Right click on Desktop Wallpaper and click on "Edit"
  - On the bottom left, under wallpaper name, enter the path "\\dfs1\dfs1\Corporate.jpg".
  - Press "Apply" then "OK"
* Since this normally will only apply to users we specify, we need to enable GPO Loopback Processing so it will apply to computers that we specify instead.
  - Go to Computer Configuration -> Policies > Administrative Templates > System > Group Policy
  - Right click on "Configure user Group Policy loopback processing mode" and click "Edit"
  - On the left hand side click "Enabled" and make sure the mode is Replace and not Merge
  - Click on "Apply" then "OK"
* Go to the command prompt on MGMT1, W1, and W2 and run the command "gpupdate /force". Then reboot them

## Group Policy Management Editor for setting user home directories
* Open Group Policy Management Editor
* Edit GPO to move home directory to DFS share
  - Right click on Workstation Policy
  - Click on "Edit..."
  - Go to Computer Configuration -> Policies -> Administrative Templates -> System -> User Profiles
  - Right click on "Set user home folder" and click on "Edit"
  - On the left hand side click "Enabled"
  - Change the location to "On the network" and the path to "\\dfs1\dfs1". The drive letter is up to you.

## Group Policy Management Editor for Roaming Profiles

