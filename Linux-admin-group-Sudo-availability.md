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
## Getting docker ready
* On the docker box, install the necessary packages as sudo 
  - `sudo apt -y install realmd libnss-sss libpam-sss sssd sssd-tools adcli samba-common-bin oddjob oddjob-mkhomedir packagekit`
* Search for domains
  - `sudo realm discover [domain]`
  - If the correct packages are not installed, this will throw errors
* Join the domain
  - `sudo realm join -U [domain admin] [domain]`
* Enable home directory creation
  ```sudo bash -c "cat > /usr/share/pam-configs/mkhomedir" <<EOF
Name: activate mkhomedir
Default: yes
Priority: 900
Session-Type: Additional
Session:
required                        pam_mkhomedir.so umask=0022 skel=/etc/skel
EOF
```
* Activate the PAM authorization 
  - `sudo pam auth-update`
* Restart sssd service
  - `sudo systemctl restart sssd`
  - `id user@group11.local`
## Enable sudo permissions for the linux_admin group
* Edit the sudoers file
  - `visudo`
* Add the following line
  - `%linux_admins@group11.local ALL=(ALL) ALL`
* Save and exit the file
* Use the su command to test sudo functionality in your new account. 
