We setup docker with the application Redmine which is a project management software.
I configured the docker box with the following cofnigurations:
* Hostname: Docker
* IP: 10.0.5.50/24
* DNS Servers: 10.0.5.5, 10.0.5.6
* Search Domain: group11.local
# Networking:
I used the following commands to network
* sudo hostnamectl set-hostname [name] 
* sudo vi /etc/cloud/cloud.cfg ( preserve hostname : true)
* sudo vi /etc/netplan/50-cloud-init.yaml (Input configs here)

Then I installed Docker via the commands:
* sudo apt install apt-transport-https ca-certificates curl software-properties-common
* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
* sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
* sudo apt update
* apt-cache policy docker-ce
* sudo apt install docker-ce
* sudo usermod -aG docker 
* sudo ufw allow 32768/tcp
* sudo apt install docker-compose
* sudo docker-compose up
* sudo dockerd
# Setting Up the Redmine Application
For this I first made a directory called "APP" to store my docker file in. Then I wrote a file called docker-compose.yml.
I then ran it with the command
* docker-compose up -d
[File Found Here](https://github.com/SirSertile/Group1.2-FinalProject-SYS265/blob/master/Docker_Files/docker-compose.yml_1)

I then accessed the redmine system with the internet explorer application on mgmt01.
