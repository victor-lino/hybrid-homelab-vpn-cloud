# Architecture Overview

## Purpose

The lab connects virtualized on-premises resources with cloud infrastructure and provides secure Full Tunnel VPN connectivity plus centralized monitoring.

## Components

- VMware Workstation hosts the virtualized lab and its separate virtual networks.
- pfSense provides firewalling, routing, segmentation, and VPN-related services.
- Oracle Cloud hosts an Ubuntu 24.04.5 LTS instance with private address `10.20.1.122` in VCN `10.20.0.0/16`.
- WireGuard and OpenVPN are separate Full Tunnel VPN implementations.
- Zabbix Server (`192.168.244.128`) collects monitoring data.
- Grafana presents the collected metrics.

## Network references

| Component | Address / network | Notes |
|---|---|---|
| pfSense LAN | `192.168.244.1/24` | Main lab LAN |
| Zabbix Server | `192.168.244.128` | Monitoring server |
| pfSense SecurityLab | `192.168.250.1` | Isolated security lab segment |
| Oracle VCN | `10.20.0.0/16` | OCI virtual cloud network |
| Oracle instance | `10.20.1.122` | Private address |
| WireGuard | `10.30.0.0/24` | WG interface network |
| OpenVPN remote-access TUN | `10.0.8.0/24` | UDP 1195; Full Tunnel |
| OpenVPN SecurityLab TAP | `10.9.0.0/24` | Separate lab service; do not conflate with the primary OpenVPN Full Tunnel |

## Full Tunnel clarification

Both WireGuard and the primary OpenVPN service are intended as Full Tunnel VPN solutions. Their client traffic is routed through the respective VPN tunnel and configured egress path. They are independent implementations with their own addressing, routing, firewall, and NAT requirements.

The separate SecurityLab OpenVPN TAP service (`10.9.0.0/24`, UDP 1194) is an isolated lab segment and should not be represented as the primary Full Tunnel service unless its behavior is separately verified.

## Validation notes

A manually configured route to `10.20.0.0/16` through `tun_wg0` and an Oracle host firewall allowance for TCP `10050` from the Zabbix server were used for agent reachability. Persistence after reboot should be verified before claiming these settings are permanent.

Do not publish public IPs, VPN profiles, private keys, or unredacted firewall exports.
