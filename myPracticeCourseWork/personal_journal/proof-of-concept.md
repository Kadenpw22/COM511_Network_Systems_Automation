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

## 7.0 Network Security

## 8.0 Monitoring and Centralised Management

## 9.0 Evaluation

## 10.0 Conclusion
