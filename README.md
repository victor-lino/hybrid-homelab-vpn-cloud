# Hybrid Homelab & VPN Cloud

A practical hybrid infrastructure lab combining on-premises virtualization, cloud infrastructure, **two independent Full Tunnel VPN solutions**, network security, and centralized monitoring.

> **Language:** This is the primary documentation in English. See [README-PT.md](README-PT.md) for the Brazilian Portuguese version.

## Project overview

This project documents a hybrid homelab built to practice infrastructure administration, network engineering, cloud connectivity, secure remote access, and observability.

The environment combines VMware Workstation, pfSense, Oracle Cloud Infrastructure (OCI), Ubuntu, WireGuard, OpenVPN, Zabbix, and Grafana.

### VPN architecture

WireGuard and OpenVPN are both implemented as **Full Tunnel VPN solutions**. They are separate VPN implementations, not a split-tunnel arrangement and not to be described as one being remote access while the other is site-to-site.

In a Full Tunnel design, client traffic covered by the VPN configuration is routed through the VPN tunnel and its configured egress gateway. The exact routes, NAT rules, firewall policies, and gateway behavior are documented separately for each implementation.

## Main technologies

| Area | Technology | Role |
|---|---|---|
| Virtualization | VMware Workstation | Hosts virtual machines and isolated lab networks |
| Firewall / routing | pfSense | Firewall policies, routing, segmentation, and VPN services |
| Cloud | Oracle Cloud Infrastructure | Cloud-hosted Linux infrastructure |
| Operating system | Ubuntu Server | Linux gateway and monitoring-related workloads |
| VPN | WireGuard | Full Tunnel VPN implementation |
| VPN | OpenVPN | Full Tunnel VPN implementation |
| Monitoring | Zabbix | Availability, metrics, and infrastructure monitoring |
| Visualization | Grafana | Dashboards and operational visibility |

## High-level architecture

![Hybrid homelab architecture](images/architecture/hybrid-architecture-overview.png)

![Full Tunnel VPN architecture](images/architecture/full-tunnel-vpn-architecture.png)

Editable diagram sources are available in [`diagrams/`](diagrams/).

## Repository structure

- `docs/` — architecture, cloud, networking, VPN, monitoring, operations, and security documentation.
- `images/` — architecture diagrams and sanitized evidence screenshots.
- `diagrams/` — editable Mermaid diagram sources.
- `scripts/` — helper scripts and operational examples.
- `examples/` — sanitized examples for monitoring and networking.
- `resources/` — references and learning resources.

## Monitoring

Zabbix Server: `192.168.244.128` (lab address; replace or redact if publishing outside the lab context).

The Zabbix environment monitors the pfSense appliance and the Oracle Cloud Ubuntu instance. Grafana uses Zabbix as a data source to visualize infrastructure, network, and VPN-related metrics.

The dashboard includes Oracle host metrics, WireGuard interface traffic/counters, OpenVPN interface traffic/status/counters, and pfSense reachability metrics. Interface status and traffic counters should not be interpreted as proof that a VPN client is currently connected unless a dedicated client/session item is configured.

## Security and publication

This repository must never contain private keys, `.ovpn` profiles, passwords, API tokens, cloud credentials, unredacted configuration backups, account identifiers, or sensitive public IP information.

All screenshots and examples must be reviewed and sanitized before publication. See [`docs/security/publication-checklist.md`](docs/security/publication-checklist.md).

## Project status and accuracy

This repository is a technical portfolio and learning record. It distinguishes verified observations from planned or manually configured items. Routes, firewall rules, NAT behavior, and persistence must be revalidated before describing them as production-ready.

## Portuguese documentation

See [README-PT.md](README-PT.md).
