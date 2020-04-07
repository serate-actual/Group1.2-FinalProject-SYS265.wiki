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
* Enable and run sshd
  - `systemctl enable sshd`
  - `systemctl start sshd`
* Open firewall ports for sshd
  - `firewall-cmd --add-port=22/tcp --permanent`
  - `firewall-cmd --reload`
* Pull down [this script](https://github.com/SirSertile/Group1.2-FinalProject-SYS265/raw/master/autojoin.sh) and run it
  - `wget https://github.com/SirSertile/Group1.2-FinalProject-SYS265/raw/master/autojoin.sh`
  - `wget -O autojoin.sh tiny.cc/djg11`
  - The tiny.cc link may have changed. 
  - The script accepts two flags `-d` and `-u`
     * `-d` specifies the domain
     * `-u` specifies the domain admin user
* Install putty on mgmt1