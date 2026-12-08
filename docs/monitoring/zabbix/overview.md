# Zabbix Monitoring

## Server and monitored systems

- Zabbix Server: `192.168.244.128`
- Zabbix version: `7.0.25`
- Oracle host: `ORACLE-HYBRID-HOMELAB`
- Oracle Agent 2: `7.0.32`
- pfSense monitored through SNMP at `192.168.250.1:161`

## Oracle checks

Validated agent items included `agent.ping=1` and `agent.version=7.0.32`.

## Monitored areas

- Oracle CPU, memory, disk, network, uptime, and process metrics.
- WireGuard interface traffic, errors, and discards.
- OpenVPN `ovpns1` interface traffic, status, firewall counters, errors, and discards.
- pfSense reachability, packet loss, and response time.

## Important interpretation

Interface counters indicate traffic observed on an interface; they do not independently prove a working VPN client session. Use dedicated session/client metrics if connected-client visibility is required.
