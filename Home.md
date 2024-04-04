# Navigation 🗺️
* [Overview](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II-Final-Project/wiki#overview-)
* [Infrastructure ](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II-Final-Project/wiki#infrastructure-%EF%B8%8F)
    * [Overview of Infrastructure](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II-Final-Project/wiki#overview-of-infrastructure-)
    * [Network Diagram](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II-Final-Project/wiki#network-diagram-)
* [Milestones](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II-Final-Project/wiki#milestones-)
* [RVTM](https://github.com/Isaiah-River/SYS-265-02-SYS-Admin-II-Final-Project/wiki#rvtm-%EF%B8%8F)

# Overview ❓ 

Our final project involved building medium-sized enterprise from scratch for a client over the course of three weeks. 

# Infrastructure 🏘️  
## Overview of Infrastructure 📑 

| Hostname | LAN IP           | Description                                       | Notes                                                              |
|----------|------------------|---------------------------------------------------|--------------------------------------------------------------------|
| FW01     | 172.16.1.2       | PFSense Firewall between SYS265-WAN and GROUP-LAN | WAN on 10.0.17.10 LAN on 172.16.1.2 WAN Assignments                |
| DOCKER   | 172.16.1.5       | Ubuntu                                            | Docker Dockerized CMS                                              |
| DHCP01   | 172.16.1.10      | CentOS 7                                          | Redundant DHCP Controlled by Ansible via SSH/RSA Keys              |
| DHCP02   | 172.16.1.11      | CentOS 7                                          | Redundant DHCP  Controlled by Ansible via SSH/RSA Keys             |
| DC01     | 172.16.1.12      | Server 2019 Core                                  | Redundant ADDS and DNS Services                                    |
| DC02     | 172.16.1.13      | Server 2019 Core                                  | Redundant ADDS and DNS Services                                    |
| MGMT01   | 172.16.1.14      | Server 2019 GUI                                   | Management                                                         |
| MGMT02   | 172.16.1.20      | Ubuntu                                            | Ansible/Network Management                                         |
| WKS01    | 172.16.1.100-150 | Windows 10                                        | DHCP Client/Domain Joined .100-.150                                |
| WKS02    | 172.16.1.100-150 | Windows 10                                        | DHCP Client/Domain Joined .100-.150                                |
| DFS01    | 172.16.1.21      | Server 2019 Core                                  | Distributed File System that Stores Domain User Profiles & Desktop |
| DFS02    | 172.16.1.22      | Server 2019 Core                                  | Distributed File System that Stores Domain User Profiles & Desktop |
| UTIL01   | 172.16.1.15      | CentOS 7                                          | Domain Joined                                                      |

## Network Diagram 🌐 
# Milestones 📝 
# RVTM ☑️ 
