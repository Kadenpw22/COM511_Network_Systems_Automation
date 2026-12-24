# Proof of Concept

## 1.0 Introduction
The purpose of the proof of concept is to test the feasibility of the proposed infrastructure for Sirius. The primary areas tested include infrastructure automation, network services, automated provisioning, containers and security and management technologies, all implemented and tested in a controlled environment. Use of screenshots, command outputs and configurations help establish and prove if the technology functioned as intended. This is a smaller scale representation of the infrastructure rather than a complete deployment.

## 2.0 Practical Testing
Practical testing was conducted using a virtual environment hosted on a windows machine. VirtualBox helped create and run multiple VM's at the same time, which allowed client and server infrastructure to be simulated without the need for physical hardware. Vagrant automated the creation and configuration of the VMs to provide a repeatable testing environment. Rocky Linux and Ubuntu were prominent in the testing, hosting and testing several services. 

Powershell and SSH were used to access and administer VMs, along with Git and Github for storing config files, scripts and playbooks. The environment enabled for testing individually before considering if and how the technologies could be integrated into Sirius' infrastructure. The environment does not replicate the scale, resources or distribution of Sirius' infrastructure and is only a simulation to support the proposition.

<img width="353" height="107" alt="Screenshot 2026-11-23 144629" src="https://github.com/user-attachments/assets/2f4ad77a-be3a-4bca-9a90-7cdd4fdf9ed1" />


*Figure 1 - Vagrant files*

## 3.0 Infrastructure as Code
The objective was to demonstrate how Ansible could be used to automate configuration and deployment of software across the servers. I used inventories, yaml playbooks, reusable roles and SSH communication across Ubuntu and Rocky Linux. Successful testing showed consistent deployment and repeatable configurations. 
3 virtual machines were provisioned, with an Ansible controller and 2 servers. The inventory was configured to identify the servers and allow configurations to be remotely targeted. Separate yaml playbooks were used to automate apache installations across ubuntu and rocky. To reduce duplication and improve maintainability, I progressed towards a combined playbook using reusable ansible roles. Following a pxe installation, I used ansible to deploy apache onto a newly provisioned ubuntu server.
The ansible playbooks were executed against the 2 linux servers and successful execution was verified through the play recap output. I also accessed the apache webpages, demonstrating that the software was properly installed and functional. I then re-executed the playbooks to assess if any coniguration changes were performed unnecessarily. Apache was deployed on the PXE ubuntu server, showing how automated provisioning and config management can be combined.

<img width="470" height="104" alt="Screenshot 2026-11-23 151456" src="https://github.com/user-attachments/assets/9e6a70ac-31f2-4e0c-b867-41cd4fb5bd26" />

*Figure 2 - Servers and controller running together*

<img width="464" height="389" alt="Screenshot 2026-11-23 153902" src="https://github.com/user-attachments/assets/ccbbadfa-4b79-4195-825c-c271eb7153ee" />

*Figure 3 - Successful Apache web page verification*

<img width="462" height="497" alt="Screenshot 2026-11-23 155146" src="https://github.com/user-attachments/assets/b30504fc-000a-43ed-a307-41028475bc61" />

*Figure 4 - Successful Playbook execution*

Reusable playbooks can support Sirius to support their plan to open one new regional office per week. Standardised configurations can reduce the discrepancies between servers located in different offices. Executing playbooks against several servers can reduce the manual administrative work as the infrastructure expands. Combining ansible with pxe can support automated installation and configuration of newly deployed servers.
Practical testing involved a small number of VMs rather than a whole enterprise infrastructure, so the scale may provide inaccuracies compared to the real infrastructure. Ansible depends on network connection, SSH to be authenticated properly and correctly configured nodes, adding a little admin workload. Larger scale testing would be needed to appropriately assess performance, reliability and behaviour when servers encounter issues or are unavailable.



## 4.0 Networks

The objective of networking was to demonstrate the implementation of automated IP address allocation and DNS resolution in a network environment within Linux. Dnsmasq is the technology used for DHCP and BIND9 is used for DNS. Successful testing showed that client devices could receive network configurations automatically and resolve domain names. 
DHCP and DNS services were within the virtual environment during early practical sessions. Dnsmasq was configured to allocate automatic IP addresses within a defined range to client devices and reservations allowed specific devices to receive constant IP addresses based in their MAC address. BIND9 was configured to provide DNS resolution through defined DNS zones and records, like A records for hostname to address resolution or PTR records for reverse resolution. By using ansible, these configurations could be deployed, showing that network services can be managed through IaC.
Client devices were tested to verify IP addresses could be successfully allocated using dnsmasq. Reservations were configured to assign consistent ip addresses to specific devices. Named-checkconf was executed to valudate the BIND9 configuration syntax. Nslookup was used to verify the hostnames could be resolved to the appropriate IP addresses. Reverse lookups help resolve IP addresses back to the hostnames. Successful testing showed the possibility of implementing network services automatically within the proposed infrastructure.

<img width="463" height="159" alt="Screenshot 2026-11-23 173324" src="https://github.com/user-attachments/assets/aedc1ff8-b0e2-40d5-b70c-af78e3ac4f73" />

*Figure 5 - dnsmasq status*

<img width="448" height="25" alt="Screenshot 2026-11-23 173433" src="https://github.com/user-attachments/assets/09f53226-0bcf-4422-8477-8dcceafd7c32" />

*Figure 6 - IP leases*

<img width="388" height="355" alt="Screenshot 2026-11-23 173511" src="https://github.com/user-attachments/assets/544af7ab-1764-43ee-b32a-7b9031f4abba" />

*Figure 7 - Network configurations with IP ranges*

<img width="380" height="185" alt="Screenshot 2026-11-23 174950" src="https://github.com/user-attachments/assets/6470f778-a5fc-4a0e-87f7-967f23163085" />

*Figure 8 - BIND9 status*

<img width="289" height="317" alt="Screenshot 2026-11-23 175203" src="https://github.com/user-attachments/assets/a9e7bbb2-db69-4d07-8334-44a1aa066c34" />

*Figure 9 - nslookup used to verify hostnames for resolution*

Local DHCP services could allocate network configurations automatically to the 20 hot desks within each office, whilst reservations could provide consistent IP addresses for specific infrastructure when needed. BIND9 can support hostname resolution across Sirius' entire company. DHCP and DNs configurations that use ansible could be reused and altered for each new office that opens, reducing the need for manual configuration.
Practical testing was conducted in a small contained virtual network, not across several offices. The practical environment didn't demonstrate redundant DHCP or DNS servers, meaning further tests would need to be done to see how services are affected by server unavailability. There would be a need for protection against threats like rogue DHCP servers, unauthorized modifications to DNS or any other network threats, and to see how they would react to these situations in a simulation. Further testing would also need to be done to see server resilience and the effect of performance when multiple offices are operating at the same time in real time.


## 5.0 Server Provisioning

The objective was to demonstrate how new servers could be provisioned automatically over the network to reduce manual intervention for OS installation. The main technologies used were PXE, DHCP, TFTP, NFS and Ubuntu autoinstall. Successful testing would involve an unattended OS installation and then ansible deploying remote software.
An ubuntu based pxe server and a client running rocky linux were used for the simulation. DHCP assigned the client machine network configuration settings and TFTP transferred the initial bootloader and files to start the network configuration. NFS provided access to resources and Nginx supported the delivery of web based provisioning. Ubuntu Autoinstall enabled the OS installation without need for manual intervention. The SSH keys allowed for a passwordless authentication between the pxe server and the client. Apache was installed on the client automatically by using the ansible inventory and the playbooks.
DHCP, TFTP, NFS and Nginx were checked before initiating the pxe to make sure they were all operational. The client was successful in accessing the pxe biit menu and initiated the unattended ubuntu network installation, which was successful, leading to the client automatically shutting down. The ubuntu OS and network configurations were verified by checking the infrastructure works on the boot files and everything was deployed on the client machine cleanly. A passwordless authentication showed that the new server could be accessed remotely. The apache playbook was executed against the client and the infrastructure was checked to have been provisioned correctly with the right capacities. PXE and ansible show the possibility of integrating OS provisioning with automated configurations.

<img width="470" height="527" alt="Screenshot 2026-11-29 214854" src="https://github.com/user-attachments/assets/70ee1127-6a83-4b5a-a505-4f0d93c7000c" />

*Figure 10 - PXE configuration and service verification*

<img width="455" height="293" alt="Screenshot 2026-11-29 231451" src="https://github.com/user-attachments/assets/455730a8-1dd1-4816-9712-fc34be56addf" />

*Figure 11 - Apache playbook automatic deployment*

<img width="469" height="389" alt="Screenshot 2026-11-29 231038" src="https://github.com/user-attachments/assets/09b29d4f-029b-4a74-a5a5-b3fd55337744" />

*Figure 12 - Successful Apache deployment*

<img width="460" height="395" alt="Screenshot 2026-11-29 223504" src="https://github.com/user-attachments/assets/8503be45-ffd5-43e2-983f-f28b683324fd" />

*Figure 13 - Passwordless SSH*

Automated provisioning could support Sirius' office expansion by helping preconfigure hardware with limited manual intervention. PXE can reduce the manual workload of configuring the two proxy servers and two head office servers per regional office. Unattended installations can help provide consistent OS deployment across newly provisioned infrastructure. Ansible can then apply specific configurations for each office and deploy the required services more efficiently.
PXE relies on multiple services that interconnect, so individual errors in components can prevent installation. Traditional TFTP doesn't provide encryption or authentication, meaning isolated provisioning and access controls are required to maintain security. Network configurations and SSH key distribution still require manual intervention, so the entire workflow isn't completely zero-touch and does still add some administrative work as this will have to be done for every office. Simultaneous server provisioning, deployment between real sites and the performance under actual enterprise workload would still need to be tested.


## 6.0 Virtualisation and Containers

The objective was to demonstrate how virtualisation and containerisation could support infrastructure management and repeatable deployment of applications. Docker, Docker Compose and Kubernetes were the main focus of this testing for container deployment, orchestration and management. Successful tests showed accessible containerised applications, repeatable deployments and being able to to recover application instances and scale them.
Docker was used to build and deploy containerised apache web servers. A dockerfile defined the application image and the required dependencies to allow for repeatable image creation. 2 apache containers were created using the same image, which demonstrates being able to deploy multiple application instances. Different host ports were mapped to port 80 in the containers to allow both apache instances to operate at the same time.
Docker Compose extended the Docker testing by defining container configurations within YAML files. Application services, images, networking and port mapping can all be defined within the configuration file for Compose. Defined application services can be deployed simultaneously to reduce any need for individual Docker commands. Compose configurations were stored as code to support reusable deployment and version control.
Kubernetes was used to investigate more advances container management and orchestration. A node.js application that was containerised was deployed within the kubernetes environment and YAMl manifests defined the namespaces, ConfigMap and deployment and service resources. A kubernetes service provided network access to the deployed application by acting as an entry point to route incoming traffic to a group of pods. Kubernetes can maintain a number of applications, replicas, scale deployment and replaced failed or deleted pods automatically.
The docker image was built and verified before deploying the apache containers and docker ps showed that both containers ran at the same time. The apache instances were accessed through their mapped ports to show independent application instances. Compose configurations were executed with docker-compose.yml and the servers were validated using docker compose config. Kubernetes manifests were successfully applied and the node.js application was accessible. The number of application replicas was increased and verified to show how kubernetes scales successfully and a pod was deleted to demonstrate how kubernetes creates a replacement automatically to maintain the replica count needed.

<img width="455" height="305" alt="Screenshot 2026-11-25 155325" src="https://github.com/user-attachments/assets/97ee121c-4513-48e2-a522-83ea86a35379" />

*Figure 14 - Docker Images*

<img width="722" height="203" alt="Screenshot 2026-11-25 155250" src="https://github.com/user-attachments/assets/1d09d33f-7d97-4180-a888-08d5b4841c6c" />

*Figure 15 - Apache servers run simultaneously*

<img width="468" height="314" alt="Screenshot 2026-12-21 163143" src="https://github.com/user-attachments/assets/aab91ef8-6444-4fcc-b25b-d26bf72598b5" />

*Figure 16 - Successful Wordpress Connection using Compose*

<img width="470" height="202" alt="Screenshot 2026-12-21 163358" src="https://github.com/user-attachments/assets/59785930-b841-4d37-9eb3-90402473cb89" />

*Figure 17 - Image successfully built with compose command*

<img width="422" height="431" alt="Screenshot 2026-12-22 102029" src="https://github.com/user-attachments/assets/8205822c-d3b7-44fd-aa9e-70c0bdf7b48b" />

*Figure 18 - Successful website connection using Kubernetes*

<img width="454" height="122" alt="Screenshot 2026-12-22 103416" src="https://github.com/user-attachments/assets/40184c40-a38c-4565-8d2f-8a3e321191ae" />

*Figure 19 - Pods running simultaneously after scaling to 6*

Containerisation could support the rising number of applications and services that Sirius will require as they expand. Multiple containers can operate on a single host, sharing the host kernel, which could reduce infrastructure overhead in comparison with separate VMs. Docker images and Compose configurations could support consistent application deployments across the offices as they open. Kubernetes can provide resilience and scalability if Sirius begins to grow enough, justifying the added complexity of Kubernetes.
The containerised applications were only tested in a small lab environment instead of within an enterprise. The containers share the host operating system kernel, which adds potential security issues in terms of host vulnerabilities. Docker Compose doesn't provide multi host orchestration and automated failover like Kubernetes does natively. Kubernetes adds addition complexity, resource requirements and dependencies for configurations. Further testing would need to be done for application performance, recovery from host failure and security under the enterprise conditions.
## 7.0 Network Security

The objective of this testing was to look at how network security controls and encrypted communications could be implemented to the infrastructure. OPNsense, OpenVPN and authentication using SSH keys support secure administration and connection. Successful testing would include network traffic being controlled, successful VPN connectivity and secure remote admin access. 
OPNsense was tested and deployed as a virtual firewall in the lab. WAN and LAN interfaces were configured to separate internal and external traffic. Firewall rules were configured to control which traffic could pass between the network interfaces. Restricting any unnecessary traffic helps principle of least privilege.
OpenVPN was configured with OPNsense to investigate encryption on network connection. A certificate authority was configured to help support authentication, with the VPN being configured alongside the firewall rules to permit authorised connection. An encrypted VPN tunnel protects information that travels across any untrusted networks.
ED25519 SSH keys were generated and given to the Ubuntu client. Passwordless SSH authentication allowed ansible to communicate with the managed server. Previously in Section 5.0, non interactive SSH authentication was successfully demonstrated, and this section shows how SSH works in line with security more than automation.
Configured firewall rules were tested to ascertain if permitted traffic could pass through. VPN connection status and tests were used to verify if the tunnel establishment was successful. In session 4, ssh -o BatchMode=yes was successfully executed to show non interactive authentication.

<img width="755" height="127" alt="Screenshot 2026-12-22 140119" src="https://github.com/user-attachments/assets/b11bab27-3535-479a-a255-7e801e9dcb11" />

*Figure 20 - Certificate authority and certificates*

<img width="473" height="425" alt="Screenshot 2026-12-22 133919" src="https://github.com/user-attachments/assets/deb26553-7d95-41af-80ac-d412edebe6a0" />

*Figure 21 - OPNsense dashboard*

<img width="257" height="353" alt="Screenshot 2026-12-22 143720" src="https://github.com/user-attachments/assets/d829b5af-de58-4a6b-b45c-dbfd971f6eba" />

*Figure 22 - OpenVPN connection*

<img width="460" height="367" alt="Screenshot 2026-12-22 143734" src="https://github.com/user-attachments/assets/a74ddcfa-1e48-4e9c-b8dc-4056619de499" />

*Figure 23 - Test of VPN disconnection and reconnection*

The firewalls could help protect the head and regional offices infrastructure during expansion. Encrypted VPN tunnels can enable the offices to communicate securely with central services. SSH key authentication could support secure remote administration without the need for constantly entering passwords. A reusable network and firewall configurations can reduce the admin workload and any inconsistencies with configurations as a new office opens every week.
The security technologies were tested in a limited virtual environment rather than across offices. There was manual configuration needed with some firewall, certificate and VPN configurations, which can increase administrative workload. The SSH keys don't establish a zero trust policy just by themselves, meaning additional access controls and key management is needed. There is further testing required for automated firewall deployment, VPN provisioning and access restrictions on the network.

## 8.0 Monitoring and Centralised Management

The objective was to demonstrate how network infrastructure could be monitored and managed centrally, reducing the need for manual device interaction by administrators. OpenNMS and SemaphoreUI were the main technologies investigated for network monitoring and centralised management for automation. Successful testing would show network device discovery, monitoring capabilities and centrally managed ansible playbook execution.
OpenNMS Horizon was deployed within the virtual environment to examine network monitoring. PostgreSQL supported the storage of monitoring information and network device data. Minion helped monitor devices on remote networks, helping extend the monitoring further than just the local network. SNMP enabled OpenNMS to discover and collect monitoring information from devices on the network. In the practical configuration, there were 4 net snmp devices configured across local and remote networks, showing distributed monitoring.
SemaphoreUI was deployed to provide a centralised web interface for managing ansible automation. A git repository was integrated into semaphoreUI, which allowed ansible playbooks to be accessed and executed whilst being version controlled. Inventories, authentication credentials and task templates were configured to determine which playbooks would be executed. Using SemaphoreUI, apache was able to be installed and removed successfully with password and ssh key based authentication. Scheduled task execution could support automated maintenance and software updates without requiring admin to manually execute the playbooks.
The OpenNMS web interface was successfully accessed, showing that the monitoring platform was operational. Local devices enabled by snmp were able to be discovered using OpenNMS. Using the OpenNMS minion, remote devices could be discovered and monitored through the central horizon instance. The git repository and task templates for ansible were able to be configured using SemaphoreUI. As previously mentioned, Apache was able to be installed and removed suing SemaphoreUI, with the play recap and task history as evidence of this. The results of this show how feasible centrally monitored infrastructure could be for Sirius, along with being able to execute tasks without having to access each server individually.

<img width="947" height="356" alt="Screenshot 2026-12-21 170733" src="https://github.com/user-attachments/assets/239fe4c3-3f14-4a37-a145-7ddd7bee1975" />

*Figure 24 - Minion on OpenNMS dashboard*

<img width="426" height="77" alt="Screenshot 2026-12-21 180806" src="https://github.com/user-attachments/assets/d091053c-51e9-41f0-a708-77ea8ba03cd3" />

*Figure 25 - Example of Play Recap for SemaphoreUI*

<img width="431" height="215" alt="Screenshot 2026-12-21 170549" src="https://github.com/user-attachments/assets/8156df81-646b-429b-aabd-5b810af2eb9d" />

*Figure 27 - Nodes and locations on OpenNMS*

OpenNMS Horizon could be deployed at Sirius' head office to provide centralised visibility of expanding infrastructure. OpenNMS minion can be support distributed monitoring across newly opened offices. SemaphoreUI can reduce manual admin work by enabling administrators to execute and schedule the ansible playbooks. Git integration and scheduled executions from ansible can support consistent sotware updates and config changes across Sirius.
OpenNMS was tested using four monitored devices instead of a large network. Monitoring can identify issues with the infrastructure but cannot automatically resolve them. Centralised management shows dependencies for the availability of OpenNMS, network connection and SemaphoreUI. The manual initialisation and config troubleshooting required during session 7 shows the management platforms require administration. There is additional need for testing of scheduled software updates, alert accuracy and configuration rollbacks along with the availability of the service

## 9.0 Evaluation

Practical implementation addressed a major amount of Sirius' automation and technical requirements. Overall, there are several strong areas of the practical implementation, including infrastructure automation, network services, server provisioning becoming automated, containerisation and centralised monitoring. In terms of partial strengths that weren't demonstrated fully, they include automated firewall configurations, VPN provisioning and automatic updates using Git. To fully show the link between the requirements and evidence, this has been curated within a table below.

| Sirius requirements               | Practical evidence | PoC section | Status |
| ----------------------------------| ------------------ | ----------- | ------ |
| IaC                               | Ansible roles                                                                    and playbooks      |    3.0      | Demonstrated |
| Automated DNS configs             | BIND9 and Ansible  |    4.0      | Demonstrated |
| DHCP services                     | dnsmasq            |    4.0      | Demonstrated |
| Automatic OS installation         | PXE and Ubuntu                                                                   Autoinstall        |    5.0      | Demonstrated |
| Automated Linux package deploy    | Ansible and Apache |  3.0 + 5.0  | Demonstrated |
| Virtualised Deployment            | Virtualbox and                                                                   Vagrant            |  2.0 + 6.0  | Demonstrated |
| Containerised Deployment          | Docker and Compose |     6.0     | Demonstrated |
| Container orchestration           | Kubernetes         |     6.0     | Demonstrated |
| Firewall implementation           | OPNsense           |     7.0     | Demonstrated |
| Site to Site VPN                  | OpenVPN testing    |     7.0     | Partially Demonstrated |
| SSH Key authentication            | ED25519 keys       |  5.0 + 7.0  | Demonstrated |
| Personal admin SSH keys           | Shared automation                                                                account testing    |     7.0     | Partially Demonstrated |
| Automated Firewall configuration  | OPNsense           |     7.0     | Not Demonstrated |
| Automated VPN provisioning        | OpenVPN            |     7.0     | Not Demonstrated |
| Centralised monitoring            | OpenNMS horizon    |     8.0     | Demonstrated |
| Distributed monitoring            | OpenNMS minion     |     8.0     | Demonstrated |
| Centralised automation management | SemaphoreUI        |     8.0     | Demonstrated |
| Automatic updates from Git        | Git and                                                                          SemaphoreUI        |     8.0     | Partially Demonstrated |

By combining PXE, SSH and ansible, the OS provisiong and software configurations were able to be implemented. Ansible playbooks, docker images, and declarative configuration files help with consistent and repeatable deployment for the infrastructure. OpenNMS and SemaphoreUI help with centralised infrastructure visibility and management of automation. By combining the capabilities, repetitive admin work is reduced when a new office is opened every week. Although individual technologies were demonstrated successfully, the complete proposition for the infrastructure was not tested as one single integrated system.
The practical environments didn't replicate the number of servers, offices or network traffic that Sirius would typically experience in a real world enterprise setting. Most technologies were tested within separate lab environments instead of one connected infrastructure. Firewall configurations, VPN provisioning and SSH key distribution still need manual intervention, so the architecture is not 100% automated. Enterprise level redundancy, disaster recovery, failover and performance weren't tested comprehensively. Automatic Git updates and centralised authentication were areas needing more development. Automated network configuration using GNS3 and Ansible was not tested at all due to critical errors within the labs and insufficient evidence to produce testing, meaning this should be investigated and attempted to be integrated.
Practical results provide evidence that support the feasibility of several components of the proposition. The implementation was not sufficiently validated for immediate enterprise deployment yet. Initial pilot deployment at the head office and one regional could help enable further testing before wider implementation. Further integration, security, resilience testing and scalability needs to be investigated before fully expanding across all offices as they open
