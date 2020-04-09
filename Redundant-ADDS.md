Task 1:Mike Verdi
# Starting Setup
* 2 AD Windows Server 2019 core boxes
  - Hostname: DC01
    * IP: 10.0.5.5
  - Hostname: DC02
    * IP: 10.0.5.6
* 1 Windows Server 2019 Gui Box
  - Hostname: MGMT01
    * IP: 10.0.5.10
* 2 Windows 10 workstation boxes
  - Hostname: WKS01
    * IP: 10.0.5.100
  - Hostname: WKS02
    * IP: 10.0.5.101
  - DNS Primary: 10.0.5.5
  - DNS ALT: 10.0.5.6
## Setting up Redundancy
* Set up DC01 using sconfig command

  - DC01 Primary DNS: 10.0.5.6
  - DC01 Alternate DNS: 10.0.5.5
* Set up DC02 using sconfig command
  - DC02 Primary DNS: 10.0.5.5
  - DC02 Alternate DNS: 10.0.5.6

* Select Add Roles and Features.
* Select the MGMT01 server.
* Select and install the DNS Management Tools feature. 
* Add DC01 and DC02 in the server finder to add to the mgmt box. 
* Make the Domain on DC01 using the commands:
  - `Add-WindowsFeature AD-Domain-Services(Installs ADDS)`
  - `Install-ADDSForest -DomainName group11.local -InstallDNS`
  - Go through the options and run this through
  - This sets DC01 as the Domain Controller
* Add DNS Management tools to MGMT01.
 
## MGMT01 Set DC02 as a Domain Controller:  
* In this we would go to the server finder and click on add roles and features then add DNS Server Role.
DNS Server Tools
* Install the Remote Server Administration Tools feature on MGMT01.
* Set up two domain users with a password. 
* Right click on one user and select Add to Group. 
* Add it to the Domain Admins group.


