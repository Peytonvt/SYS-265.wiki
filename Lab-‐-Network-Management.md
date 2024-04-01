# Tech Journal: Lab - Network Management
**Peyton Pajak-Leavy **

SYS-265:

## Introduction
This journal entry documents Lab-Network Management, which focuses on configuring SNMP services on various network components and setting up a network monitoring system called nmon01. Building upon the foundation laid in Lab-01, this lab aims to enhance network visibility and management capabilities by leveraging SNMP for monitoring and querying system properties.

## Virtualization Platform
Similar to previous labs, we'll continue utilizing VMware vCenter as our virtualization platform for this configuration.

## Components
Expanding upon the previous lab, our network infrastructure will now include additional components:
- **FW01-Peyton**: pfSense firewall with SNMP services enabled.
- **WEB01-Peyton**: Web server with SNMPD installed for SNMP queries.
- **MGMT01-Peyton**: Microsoft 2019 Server, running Management Tools and Server Manager to monitor and control, within the domain. 

## Configuration Steps
### 1. Configuring SNMP Services:
#### fw01 Configuration:
- Enable SNMP services on pfSense and configure SNMP Daemon settings, including the community string.
- Bind SNMP to the LAN interface.
- Restart the SNMP service.

#### WEB01 Configuration:
- Install SNMPD (SNMP Server) on web01.
- Modify snmpd.conf file to suit our requirements.
- Enable and start the snmpd service.
- Allow port 161/udp through the firewall.

#### AD01 Configuration:
- Install SNMP Service Feature on AD01 using Server Manager on MGMT.
- Adjust SNMP service properties to add the SYS265 community string and limit queries.

### 2. Configuring nmon01:
- Install and test SNMP client on nmon01.
- Query systems (fw01, web01, AD01) from nmon01.

### 3. Remote Management and Monitoring:
- Install SNMP Tools Remote Administration Feature on MGMT01.
- Enable Remote Management on AD01.
- Change firewall rules to allow Remote Event Log Management.

### 4. Capturing SNMP Packets:
- On web01, run tcpdump to capture SNMP packets.
- Query web01 from nmon01 to capture packets.
- Provide a screenshot of tcpdump session showing the clear text community string.

## Testing and Validation
- Validate SNMP configurations by querying systems from nmon01.
- Ensure SNMP packets are captured correctly on web01.

## Conclusion
By completing Lab-Network Management, we have successfully configured SNMP services on fw01, web01, and ad01, and set up nmon01 for network monitoring. SNMP provides valuable insights into the health and performance of network devices, enabling effective management and troubleshooting.

## Future Considerations
In future configurations, we may explore advanced SNMP features such as traps and notifications, as well as integration with network monitoring tools like Nagios or Zabbix. Additionally, implementing SNMPv3 for enhanced security should be considered to protect sensitive data transmitted over the network.
