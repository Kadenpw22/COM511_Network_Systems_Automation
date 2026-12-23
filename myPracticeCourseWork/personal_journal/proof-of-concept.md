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








## 5.0 Server Provisioning

## 6.0 Virtualisation and Containers

## 7.0 Network Security

## 8.0 Monitoring and Centralised Management

## 9.0 Evaluation

## 10.0 Conclusion
