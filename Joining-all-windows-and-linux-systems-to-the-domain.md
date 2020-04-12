DC1, DC2, MGMT1, MGMT2, W1, and W2 should already be joined to the domain.

Our domain name: **group11.local**

# Starting Setup
* 2 AD Windows Server 2019 core boxes
  - Hostname: DFS1
    * IP: 10.0.5.30
    * Primary DNS: 10.0.5.5
    * Alternate DNS: 10.0.5.6
  - Hostname: DFS2
    * IP: 10.0.5.31
    * Primary DNS: 10.0.5.5
    * Alternate DNS: 10.0.5.6
* 1 Centos 7 VM
  - Hostname: Util
    * IP: 10.0.5.40
    * Primary DNS: 10.0.5.5
    * Alternate DNS: 10.0.5.6