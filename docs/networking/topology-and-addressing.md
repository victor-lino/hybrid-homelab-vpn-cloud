# Network Topology and Addressing

The table below records known lab addressing. It is documentation, not a substitute for the current pfSense and VMware configuration exports.

| Segment / component | Network or address |
|---|---|
| Main LAN | `192.168.244.0/24` |
| pfSense LAN | `192.168.244.1` |
| Zabbix server | `192.168.244.128` |
| pfSense WAN (lab-side) | `192.168.15.128` |
| SecurityLab | `192.168.250.0/24` |
| pfSense SecurityLab interface | `192.168.250.1` |
| Oracle VCN | `10.20.0.0/16` |
| Oracle instance private IP | `10.20.1.122` |
| WireGuard | `10.30.0.0/24` |
| OpenVPN TUN Full Tunnel | `10.0.8.0/24` |
| OpenVPN TAP SecurityLab | `10.9.0.0/24` |

Keep the SecurityLab isolated. Do not change VMware VMnet0, VMnet7, or VMnet11 as part of unrelated network work. The lab's VMnet8 NAT network is the only VMware virtual network previously designated as eligible for adjustment.

Before changing routes, NAT, or firewall rules, export the current configuration and document the rollback procedure.
