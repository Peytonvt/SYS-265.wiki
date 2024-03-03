# Tech Journal: Basic Virtual Infrastructure Configuration
**Peyton Pajak-Leavy**

SYS-265:

<img width="401" alt="image" src="https://github.com/Peytonvt/SYS-265/assets/122904217/eee9ce1b-0346-4cdd-8d98-237166b8446a">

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

Configure each node with the proper IP Address, Subnet Mask, Default Gateway, preferred DNS, Hostname, and Domain (`peyton.local`). Also change WKS01-Peyton DNS, after configuring the firewall. 

| Hostname         | IP Address    | Default Gateway | DNS Server |
|------------------|---------------|-----------------|------------|
| ad01-peyton     | 10.0.5.5/24   | 10.0.5.2        | 10.0.5.2    |
| mgmt01-peyton   | 10.0.5.10/24  | 10.0.5.2        | 10.0.5.5    |
| wks01-peyton    | 10.0.5.100/24 | 10.0.5.1        | 10.0.5.5    |
| fw01-peyton-lan | 10.0.5.2/24   | N/A (firewall)  | 8.8.8.8     |
| fw01-peyton-wan | 10.0.17.114/24| 10.0.17.24      | 8.8.8.8     |


### 3. Setup Services:
- Install AD-Domain-Services

`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
- Install AD-DS Forest (peyton.local)

`Install-ADDSForest DomainName peyton.local`
- Install RSAT (Remote Server Administration Tools) on MGMT01-Peyton

`Add-WindowsFeature RSAT`
- Using Server Manager on MGMT01-Peyton, add AD01 to managed servers.
- Add your Adm named domain account into the Domain Admins Group.
- Create Reverse Lookup Zone `10.0.5.X`
- Create A Record and PTR records for all nodes.
- Make sure all nodes have been joined to the domain.

## Testing and Validation
- All Nodes on the network should be able to ping each other.
- Use `nslookup`, `tracert`, and `ping` to test connectivity and DNS. 
- Ensure Network Connectivity is up and running before starting service installation.

## Conclusion
By following these steps, we've successfully configured a basic virtual infrastructure using VMware vCenter. This infrastructure provides a flexible and scalable platform for running virtualized workloads.

## Future Considerations
In future configurations, we may explore advanced features such as Networking, Automation, and Docker. Also going forward I will remember to check if a service has been installed already when running in errors during configuration. Overall this lab was extremely successful and I'm excited for what is to come. 