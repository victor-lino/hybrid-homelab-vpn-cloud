# Grafana Dashboard

The dashboard `88 04 - Hybrid Homelab & VPN Cloud` visualizes metrics collected by Zabbix.

## Dashboard coverage

- Oracle host: CPU, RAM, available memory, disk usage, available disk, network traffic, uptime, CPU cores, processes, and agent availability.
- WireGuard: `wg0` traffic, errors, and discards.
- OpenVPN: `ovpns1` traffic, interface status, firewall traffic counters, errors, and discards.
- pfSense: ICMP availability, packet loss, and response time.

## Interpretation notes

The WireGuard interface operational status item previously returned `unknown (0)`. It must not be labeled as tunnel connectivity.

The OpenVPN interface status `up (1)` indicates that the interface is up, not that a client is connected. Traffic counters show observed interface activity, not a confirmed active session.

## Evidence

Place sanitized dashboard screenshots in `images/monitoring/`. Recommended sequence:
1. Dashboard overview.
2. Oracle and WireGuard panels.
3. OpenVPN and pfSense panels.
