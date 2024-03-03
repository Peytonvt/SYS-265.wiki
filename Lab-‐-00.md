# Tech Journal: Basic Virtual Infrastructure Configuration

## Introduction
This journal will cover Lab-00, which focuses on preparing and configuring a virtual environment via VCenter. The environment will contain nodes such as an Active Directory Server, a Management Server, an Open Source Firewall, as well as a Workstation. This lab/environment will serve as the basis for future labs to come. We will be approaching this lab with a "Pre-Service Configuration Validation" methodology. This means that we will connect the nodes on the network before engaging any services.   

## Virtualization Platform
We'll be using VMware vCenter as our virtualization platform for this configuration. VMware vCenter is a leading virtualization solution used in many enterprise environments.

## Components
Our virtual infrastructure will consist of the following components:
- **FW01-Peyton**: FreeBSD Software, running a pfSense open source firewall.
- **WKS01-Peyton**: A Workstation, used to configure FW01-Peyton.
- **AD01-Peyton**: An Active Directory Server, which will host our domain; `peyton.local`
- **MGMT01-Peyton**: Microsoft 2019 Server, running Management Tools and Server Manager to monitor and control, within the domain. 

## Configuration Steps
### 1. Virtual Cabling & Power:
- Ensure **FW01** is properly cabled with two network adapters, one for LAN/WAN. 
- Make sure all nodes are cabled to a LAN adapter, instead of WAN. 
- Start your VMs individually.

### 2. Networking Setup:

Configure each node with the proper IP Address, Subnet Mask, Default Gateway, preferred DNS, Hostname, and Domain (`peyton.local`). 


- **FW01-Peyton**

LAN IP: `10.0.5.2/24`

WAN IP: `10.0.17.114/24`

Upstream WAN GW: `10.0.17.2/24`, Primary DNS: `8.8.8.8`

Uncheck "Block RFC198"
- **WKS01-Peyton**

IP Address: `10.0.5.100/24`

Gateway/DNS: `10.0.5.2`, Primary DNS (Post-AD-Install): `10.0.5.5`
- **AD01-Peyton**

IP Address: `10.0.5.5/24`

Default Gateway: `10.0.5.2`, Primary DNS: `10.0.5.2`


- **MGMT01-Peyton**

IP Address: `10.0.5.10/24`

Default Gateway: `10.0.5.2`, Primary DNS: `10.0.5.5`

### 3. Networking Setup:
- Configure virtual switches to connect VMs internally.
- Create VLANs if necessary for network segmentation.
- Configure network adapters to connect to external networks if required.

### 4. Storage Configuration:
- Set up data stores on local disks or shared storage.
- Create virtual disks for VMs and attach them to the appropriate VMs.
- Configure storage policies for redundancy and performance.

## Testing and Validation
- Perform testing to ensure that VMs can communicate with each other and with external networks.
- Verify storage performance and availability.
- Test failover and high availability configurations if applicable.

## Conclusion
By following these steps, we've successfully configured a basic virtual infrastructure using VMware vSphere. This infrastructure provides a flexible and scalable platform for running virtualized workloads.

## Future Considerations
In future configurations, we may explore advanced features such as clustering, load balancing, and automation using VMware vSphere features like vCenter Server and vRealize Automation.
