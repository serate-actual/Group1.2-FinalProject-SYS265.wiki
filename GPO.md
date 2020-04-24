# Setting up a Distributed File System for Group Policy Use
## Create Shared Folder on DFS1
  - Open computer management
  - Go to Action -> Connect to another computer
  - Enter dfs1
  - Right click on shares and click on "New Share"
  - Computer name should be DFS1
  - Folder path should be C:\dfs1
## Create Shared Folder on DFS2
  - Open computer management
  - Go to Action -> Connect to another computer
  - Enter dfs2
  - Right click on shares and click on "New Share"
  - Computer name should be DFS2
  - Folder path should be C:\dfs2
## Installing DFS management tools 
* Install DFS Management Tools feature on mgmt01
* Add DFS Namespace and DFS Replication roles to mgmt01
* Using the  Add DFS Replication server role to DFS1 and DFS2
## Create a DFS
* Create a new DFS Names mgmt01 and click "DFS Management"
* Right click on "Namespaces" and select "New Namespace"
* Name it "dfsshare"
* Local path should be C:\DFSRoots\dfsshare
* All users should have read and write permissions
## Create replicated folder 
* Right click on your new namespace
* Click on "New Folder" and name it appropriately
* Add the 2 shares you made previously to the folder
* Create the replication group
* Replicated group name should be "yourdomain.local\dfsshare\whatever you named the folder"
* Under Replication Eligibility make sure to add both DFS1 and DFS2 to the replication group
* Primary member should be DFS1
## Firewall Configuration and Setup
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
* Create folder called "UsersProfiles" in the dfs1 network share
* Go to Group Policy Management on MGMT1
* Edit "Workstation Policy" To allow for roaming profiles
  - Go to Computer Configuration -> Policies -> Administrative Templates -> System -> User Profiles
  - Right click on "Set roaming profile path for all users logging onto this computer"
  - On the left hand side click enabled
  - The profile path should be \\dfs1\dfs1\UsersProfiles\%username%
  - Press Apply then OK
