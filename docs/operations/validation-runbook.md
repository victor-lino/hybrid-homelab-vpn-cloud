# Validation Runbook

Use this checklist after changes to VPN, routing, NAT, firewall, or monitoring.

## WireGuard Full Tunnel
- Confirm peer handshake from the relevant endpoint.
- Confirm the client default route is directed through the tunnel.
- Confirm forwarding and outbound NAT for `10.30.0.0/24`.
- Confirm DNS resolution through the intended path.
- Confirm external egress address from the client.
- Confirm return traffic and firewall states.

## OpenVPN Full Tunnel
- Confirm the `ovpns1` service is running.
- Confirm client connection and assigned address in `10.0.8.0/24`.
- Confirm the client default route is directed through the tunnel.
- Confirm firewall policy and outbound NAT.
- Confirm DNS resolution and external egress.
- Confirm return traffic and firewall states.

## Monitoring
- Confirm Zabbix agent availability and latest data.
- Confirm pfSense SNMP data.
- Confirm Grafana data source and dashboard panels.
- Do not infer client sessions from interface status alone.

Record date, test endpoint, expected result, actual result, and any rollback performed.
