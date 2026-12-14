# Enterprise Network Infrastructure & NOC Monitoring with Zabbix

What happens when a network link goes down? How do we detect a network failure without manually checking every device?

In this lab, I built a network from scratch in PNETLab, with Cisco switches, a FortiGate firewall and a centralized DHCP server.

Once the network was up and running, I integrated Zabbix to monitor the infrastructure through ICMP and SNMP.

![Network Topology](screenshots/topology.png)

## Technologies Implemented

VLANs and 802.1Q trunking, EtherChannel, Inter-VLAN routing, FortiGate redundant interfaces, NAT/PAT and firewall policies, SSHv2, DHCP relay, Technitium DHCP and DNS, SNMP and ICMP, Zabbix 7.0.

## Inside the LAN (Layer 2)

The LAN is divided into four main VLANs:

| VLAN | Name | Subnet | Purpose |
|---|---|---|---|
| 1 | MANAGEMENT | 10.1.1.0/24 | Network management |
| 10 | STAFF | 10.1.10.0/24 | Internal users |
| 20 | GUESTS | 10.1.20.0/24 | Guest access |
| 80 | SERVERS | 10.1.80.0/24 | Zabbix and DHCP |
| 999 | UNUSED | N/A | Unused switch ports |

![Access1 VLANs and Trunks](screenshots/access1core2.png)

From a security standpoint, I assigned all unused switch ports to VLAN 999 instead of leaving them in the default VLAN.

The access switch is connected to both core switches through 802.1Q trunk links carrying VLANs 1, 10, 20 and 80, providing an alternative path in case of an uplink or core switch failure.

I configured EtherChannel between the two core switches to increase available bandwidth and provide link redundancy.

![EtherChannel](screenshots/ethercahnnelsummary.png)

I kept the core layer simple, focusing on high-speed, low-latency Layer 2 forwarding, while leaving routing and policy enforcement to FortiGate.

I assigned management IP addresses to the switches using VLAN 1 and configured SSHv2 for remote access.

| Device | Management IP |
|---|---|
| Access1 | 10.1.1.1 |
| Core1 | 10.1.1.251 |
| Core2 | 10.1.1.252 |

Default gateway: `10.1.1.254` (FortiGate)

### Remote Management (SSH)

I configured SSHv2 to manage my devices remotely.

Below is an example of a successful SSH connection to Accees1 and Core2 from my physical machine using Windows Command Prompt (CMD).

![SSH Remote Access](screenshots/ssh1.png)

## Not Everyone Gets Through (Layer 3 & Firewall)

I connected both core switches to FortiGate through a redundant interface named LAN-RED.

FortiGate acts as the default gateway for all routed VLANs, making it easier to control traffic between them and external networks using firewall policies.

FortiGate is connected to an ISP router through port3 using the 172.16.100.0/24 network. The ISP router represents the outside world.

I configured NAT/PAT to allow internal devices to communicate with external networks.

![FortiGate Interfaces](screenshots/fortigate1/interfaces.png)

### No More Static IPs (DHCP)

Technitium is my centralized DHCP server. I configured DHCP relay on FortiGate to allow clients in different VLANs to automatically obtain their IP addresses.

**PC1 and PC2 DHCP address allocation**

![DHCP Address Allocation](screenshots/dhcpallocation.png)

![Technitium DHCP](screenshots/technituim/dhcp.png)

### Firewall Policies

i allowed only the traffic required i need for each network 

- **Management:** Full access to the server network.
- **Staff (VLAN 10):** External network access through NAT/PAT, but no direct access to other VLANs.
- **Guests (VLAN 20):** External access restricted to DNS, HTTP and HTTPS.
- **Zabbix (VLAN 80):** Only ICMP and SNMP are permitted towards the management network.
- **Implicit Deny:** All other traffic is blocked.

![Firewall Policies](screenshots/fortigate1/policies.png)

## Zabbix Network Monitoring

I configured Zabbix to monitor my network devices using SNMPv2c.

But what is actually important to monitor in a network?

Users frequently connect and disconnect their devices from access switches. Monitoring every user-facing port for link-down events would generate unnecessary alerts.

Instead, I configured a dashboard focused on monitoring critical infrastructure, particularly the core switches, the FortiGate firewall and the servers.

![Zabbix Dashboard](screenshots/zabbix/dashboard.png)

### Failure Simulation

To verify that monitoring works correctly, I simulated three network failures:

- FortiGate port3 down, resulting in loss of WAN connectivity.
- Core1 Ethernet0/3 down.
- Technitium server down.

All three problems were successfully detected by Zabbix.

![Zabbix Problems](screenshots/zabbix/problem1.png)

## Future Improvements & Expansion

- 802.1X and centralized authentication.
- DMZ implementation.
- Additional branch networks.
- Site-to-site VPN connections.

## Configurations

All device configurations are available in the [configurations](configurations/) folder.

## Resources

- [Zabbix SNMP Monitoring](https://www.zabbix.com/documentation/7.0/en/manual/config/items/itemtypes/snmp)
- [Zabbix Monitoring a Network Switch or Router](https://www.zabbix.com/documentation/7.0/en/manual/quickstart/monitor_switch)
- [Cisco SSH Configuration](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960l/software/15-2_7_e/configuration_guide/sec/b_1527e_security_2960l_cg/configuring_secure_shell.html)
- [Cisco SNMP Configuration](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/mgmt/management-configuration-guide/snmp-configuration.html)
- [FortiGate Firewall Policies](https://docs.fortinet.com/document/fortigate/7.0.4/administration-guide/660088/firewall-policies)
- [FortiGate Aggregation and Redundancy](https://docs.fortinet.com/document/fortigate/7.0.7/administration-guide/567758/aggregation-and-redundancy)
