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
