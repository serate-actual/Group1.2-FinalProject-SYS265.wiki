# Summary
Create a group called linux_admins on windows AD. Most of the work for this will be done on the mgmt01 domain management box and the docker box. 
## Network configuration on docker
* Make sure docker has matching network configuration
  - Hostname: Docker
  - IP: 10.0.5.50/24
  - DNS Servers: 10.0.5.5, 10.0.5.6
  - Search Domain: group11.local
## Network configuration on mgmt01
* Make sure mgmt01 has matching network configuration
  - Hostname: MGMT01
  - IP: 10.0.5.10/24
## Create the group
* Open Powershell
* Create a new group called linux_admins
  - `New-ADGroup -Name "linux_admins" -GroupCategory Security -GroupScope Global`
* Add a user to the linux_admins group
  - `Add-ADGroupMember -Identity "GroupNAME" -Member USERNAME`
  - The g11adm@group11.local account was used for this
# Getting docker ready
* On the docker box, install the necessary pack
load up the docker box

then as a sudo user install the necessary packages via the command

**sudo apt -y install realmd libnss-sss libpam-sss sssd sssd-tools adcli samba-common-bin oddjob oddjob-mkhomedir packagekit**

Next run the command to ensure everything was installed correctly

**sudo realm discover [domain]**

Next use the command as follows to actually officially join the domain

**sudo realm join -U [domain admin] [domain]**

Next I ran the following to enable home directory creation:

**sudo bash -c "cat > /usr/share/pam-configs/mkhomedir" <<EOF**

**Name: activate mkhomedir**

**Default: yes**

**Priority: 900**

**Session-Type: Additional**

**Session:**

**required                        pam_mkhomedir.so umask=0022 skel=/etc/skel**

**EOF**

then with the following command I activate the domain join and have to ensure that activate make homedir is enabled 

**sudo pam auth-update**

Then restart sssd service

**sudo systemctl restart sssd**

then run the command 

**id user@group11.local**

# Enable the linux admin group sudo permissions

run the following command as root

**visudo**

add the following line

**%linux_admins@group11.local ALL=(ALL) ALL**

Save and Exit

You can now sudo as your domain users in Linux_admins group!
