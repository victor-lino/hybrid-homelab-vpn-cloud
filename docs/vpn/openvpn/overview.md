# OpenVPN — Full Tunnel

## Role

The primary OpenVPN service is the second independent Full Tunnel VPN implementation in this lab.

## Known service details

- pfSense service/interface: `ovpns1`
- Transport: UDP
- Port: `1195`
- Mode: TUN
- VPN network: `10.0.8.0/24`

## Full Tunnel behavior

The primary OpenVPN client configuration is intended to route default traffic through the VPN tunnel and its configured egress gateway. Verify the pushed routes, client routing table, firewall policy, outbound NAT, DNS handling, and return path before documenting a successful end-to-end test.

## Separate SecurityLab service

A separate OpenVPN TAP service was also configured for the isolated SecurityLab:
- Interface: `ovpns2`
- Transport/port: UDP `1194`
- Network: `10.9.0.0/24`

Do not confuse this isolated TAP segment with the primary Full Tunnel OpenVPN service on `ovpns1`.

## Monitoring caveat

Zabbix collects `ovpns1` interface traffic, interface status, firewall traffic counters, errors, and discards. An interface status of `up (1)` confirms interface state only; it does not prove that a client session is connected. A dedicated client/session metric would be needed for that.
