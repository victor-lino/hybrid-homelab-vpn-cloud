# WireGuard — Full Tunnel

## Role

WireGuard is one of the lab's two independent Full Tunnel VPN implementations.

## Known interface details

- Oracle interface: `wg0`
- Oracle address: `10.30.0.1:51820`
- pfSense interface: `tun_wg0` (`ORACLE-WG`), `10.30.0.2/24`
- VPN network: `10.30.0.0/24`
- A full-tunnel peer configuration used `AllowedIPs = 0.0.0.0/0`.

## Full Tunnel behavior

The Full Tunnel client configuration routes default IPv4 traffic through WireGuard. The intended egress behavior depends on the peer routing, forwarding, firewall policy, and NAT configuration on the gateway.

A NAT rule was used for source network `10.30.0.0/24` as part of the full-tunnel egress design. Verify current rule placement, gateway forwarding, DNS behavior, and return routing before making claims about current operation.

## Monitoring caveat

Zabbix collects WireGuard interface traffic, errors, and discards. The interface operational status item previously returned `unknown (0)`; do not use that item as proof of tunnel health or client connectivity.

Never publish private keys, full peer configurations, preshared keys, or client QR codes.
