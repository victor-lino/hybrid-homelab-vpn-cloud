# Oracle Cloud Infrastructure

## Instance

- Operating system: Ubuntu Server `24.04.5 LTS`
- Private IP: `10.20.1.122`
- VCN: `10.20.0.0/16`
- WireGuard interface: `wg0`, `10.30.0.1:51820`
- Zabbix Agent 2: `7.0.32`
- Technical Zabbix hostname: `ORACLE-HYBRID-HOMELAB`

## Monitoring integration

The Oracle instance is monitored by Zabbix Server at `192.168.244.128`. Agent checks confirmed `agent.ping=1` and agent version `7.0.32` during validation.

The agent configuration used the Zabbix server as both passive and active server:
- `Server=192.168.244.128`
- `ServerActive=192.168.244.128`
- `Hostname=ORACLE-HYBRID-HOMELAB`

## Publication guidance

Redact tenancy identifiers, OCIDs, public IP addresses, SSH material, API keys, and account details from screenshots and configuration samples.
