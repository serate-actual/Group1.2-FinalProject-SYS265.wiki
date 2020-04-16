# Inital Setup
* Create two Centos 7 boxes
* Network them with nmtui and use these network settings for IPv4
  - Hostname/IP
    * dhcp1/10.0.5.20/24
    * dhcp2/10.0.5.21/24
  - Gateway
    * 10.0.5.2
  - DNS Serverssystem
    * 10.0.5.5
    * 10.0.5.6
  - Search Domains
    * group11.local
* Update the packages 
  - `yum -y update`
## Preparing for SSH Capabilities
* Install putty on mgmt1
* Enable and run sshd
  - `systemctl enable sshd`
  - `systemctl start sshd`
* Open firewall ports for sshd
  - `firewall-cmd --add-port=22/tcp --permanent`
  - `firewall-cmd --reload`
## Domain Join
* Pull down [this script](https://github.com/SirSertile/Group1.2-FinalProject-SYS265/raw/master/autojoin.sh) and run it
  - `wget https://github.com/SirSertile/Group1.2-FinalProject-SYS265/raw/master/autojoin.sh`
  - `wget -O autojoin.sh tiny.cc/djg11`
  - The tiny.cc link may have changed. 
  - The script accepts two flags `-d` and `-u`
     * `-d` specifies the domain
     * `-u` specifies the domain admin user
* What this script does:
  - Installs samba, samba-common, realmd, oddjob, oddjob-mkdhomedir, sssd
  - Uses the realm join command to join a domain 
## Adding DHCP capabilities
* Pull down [this script](https://raw.githubusercontent.com/SirSertile/Group1.2-FinalProject-SYS265/master/dhcp/dhcp.sh)
  - `wget https://raw.githubusercontent.com/SirSertile/Group1.2-FinalProject-SYS265/master/dhcp/dhcp.sh`
  - `wget -O dhcp.sh tiny.cc/dhg11`
  - The tiny.cc link may have changed. 
  - The script accepts two flags `-m` and `-s`
     * `-m` specifies the master dhcp server
     * `-s` specifies the slave dhcp server
* This installs dhcp, enables and starts the dhcpd service
* This also opens port 647/tcp and for the dhcp protocol, and then reload the firewall.
* -m uses the default [dhcp config file](https://github.com/SirSertile/Group1.2-FinalProject-SYS265/raw/master/dhcp/dhcpd.conf)
  - There are several entries that are new.
```
    pool { 
    	failover peer "failover-dhcp";
    	range 10.0.5.100 10.0.5.150;
    }
```
  - This specifies the pool that is used for distributing IPs
  - `failover peer "failover-dhcp"` specifies the entry "failover-dhcp" as the partner for the server. 
```
failover peer "failover-dhcp" {
  primary; 
  address SADDRESS;
  port 647;
  peer address PADDRESS;
  peer port 647;
  max-response-delay 60;
  max-unacked-updates 10;
  mclt 3600;
  split 128; 
  load balance max seconds 3;
}
```
  - `primary` specifies if it is primary or secondary. 
  - The address line takes the address of the box it is on
  - The peer address line has the address of the box that this is paired with for DHCP redundancy. 
  - `split 128` determines the load splitting. 256 = 100% usage on one box. 128 is a 50% split.  