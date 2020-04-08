Task 1:Mike Verdi
# Starting Setup
* Load up 2 AD Windows Server 2019 core boxes
* 1 Windows Server 2019 Gui Box
* 2 Windows 10 workstation boxes
* Network them for your desired Ipv4 and Hostnames:
## Specs:
### Windows Gui:
Hostname: MGMT01

IP: 10.0.5.10
### Server Core:
Hostname: DC01

IP: 10.0.5.5
### Server Core:
Hostname: DC02

IP: 10.0.5.6
### Windows 10:
Hostname: WKS01

IP: 10.0.5.100
### Windows 10:
Hostname: WKS02

IP: 10.0.5.101

DNS Primary: 10.0.5.5

DNS ALT: 10.0.5.6

# Prepping For Redundancy
* Set up DC01 using sconfig command
* Set up DC02 using sconfig command
* DC01 Primary DNS: 10.0.5.6
* DC01 Alternate DNS: 10.0.5.5
* DC02 Primary DNS: 10.0.5.5
* DC02 Alternate DNS: 10.0.5.6

Go into MGMT01 add DNS Management tools to MGMT01 and install.

Then Go and add DC01 and DC02 in the server finder to add to the mgmt box. 

Make the Domain on DC01 using the commands:

**Powershell**

**Add-WindowsFeature AD-Domain-Services(Installs ADDS)**

**Install-ADDSForest -DomainName group11.local -InstallDNS**

**Go through the options and run this through **

**This sets DC01 as the Domain Controller**

Add DNS Management tools to MGMT01.
 
MGMT01 Set DC02 as a Domain Controller:  
In this we would go to the server finder and click on add roles and features then add DNS Server Role.
DNS Server Tools

Then we install on MGMT01 the Remmote server administration tools.

After all this we set up a domain user and a domain Admin account in Users and Computers so we could then log into the wks when we joined them to the domain via there settings workgroup/domain join feature. 


