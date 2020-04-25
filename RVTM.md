| Requirement/POC  |Test   |Expected Results   |Actual Results   |Pass/fail   |
|---|---|---|---|---|
| 1/Michael Verdi  | Turn off DC1 and flushdns from the mgmt system then retry DNS when dc1 is disconnected  | Domain join working on both wks  |  Expected | Pass  |
| 5/Lucas Kaine  | Using Powershell, I will list out all domain joined computers sorted by operating system  | All windows machines are listed as well as both DHCP machines and Util  |  [Expected](https://user-images.githubusercontent.com/54637271/79075901-a6f89f80-7cc3-11ea-9552-8bf5574c9c47.png) | Pass  |
| 2 / David Serate | Turn off DHCP2 and ipconfig/release and /renew from W1. |  I should be able to ping dhcp2 and have no return. I should then ipconfig /release and ipconfig /renew. I should then have an IP address | [Expected](https://github.com/SirSertile/Group1.2-FinalProject-SYS265/blob/master/images/milestone%202/2.png?raw=true) | Pass |
| 3a / David Serate | Use ansible to ping all your systems | I should be able to get a response from all systems except the Windows systems, which will give errors. | [Expected](https://github.com/SirSertile/Group1.2-FinalProject-SYS265/wiki/RVTM---Milestone-2---Requirement-3) | Pass |
| 3b / David Serate | Use ansible win_ping module to ping the domain controllers | I should get a response from both domain controllers | [Expected](https://github.com/SirSertile/Group1.2-FinalProject-SYS265/blob/master/images/milestone%202/3b.png?raw=true) | Pass |
| 4 / David Serate | Visit util box to demonstrate nginx setup | I should be able to curl the util box and get a default NGINX config page. | [Expected](https://github.com/SirSertile/Group1.2-FinalProject-SYS265/blob/master/images/milestone%202/4.png?raw=true) | Pass |
|6/Michael Verdi|sudo from docker g11adm and then run `sudo ls`|Expected|sudo works|Pass|
|7/Michael Verdi|Visit the redmine service page from mgmt01|Expected|Redmine page opened|Pass|
|8/Lucas Kaine|RDP from workstation 1 and vice versa|Successfully RDP|TBD|TBD|
|9/Lucas Kaine|Try and change wallpaper|Tells me it isn't allowed|TBD|TBD|
|10/Lucas Kaine|Check and see if home directory is there and that profiles are roaming|Users have access to home directory and their profiles are roaming|[Expected](https://user-images.githubusercontent.com/54637271/80155509-d646c080-858f-11ea-8850-f14862c634ef.JPG)|Pass|
| 11 / David Serate | Running ranger --version on my ubuntu box | Ranger should return a version number | [Expected](https://github.com/SirSertile/Group1.2-FinalProject-SYS265/blob/master/images/milestone%203/11.png?raw=true) | Pass |
| 12 / David Serate | Running git --version on a centos box | Git should return a version number | [Expected](https://github.com/SirSertile/Group1.2-FinalProject-SYS265/blob/master/images/milestone%203/12.png?raw=true) | Pass |
| 13 / David Serate | Run the command sudo grep Devin /etc/passwd on any centos box | I should get a result with Devin as a line | [Expected](https://github.com/SirSertile/Group1.2-FinalProject-SYS265/blob/master/images/milestone%203/13.png?raw=true) | Pass |
| 14 / David Serate | Check in the windows AD window to see if the Devin account exists in the AD domain | Devin should exist | [Expected](https://github.com/SirSertile/Group1.2-FinalProject-SYS265/blob/master/images/milestone%203/14.png?raw=true) | Pass |
