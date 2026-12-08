# Homelab Híbrido & VPN Cloud

Laboratório prático de infraestrutura híbrida que combina virtualização local, infraestrutura em nuvem, **duas soluções independentes de VPN Full Tunnel**, segurança de rede e monitoramento centralizado.

> **Idioma:** O README principal está em inglês. Esta é a versão em português brasileiro.

## Visão geral

Este projeto documenta um homelab híbrido desenvolvido para praticar administração de infraestrutura, redes, conectividade em nuvem, acesso remoto seguro e observabilidade.

O ambiente integra VMware Workstation, pfSense, Oracle Cloud Infrastructure (OCI), Ubuntu, WireGuard, OpenVPN, Zabbix e Grafana.

### Arquitetura das VPNs

WireGuard e OpenVPN são implementados como **duas soluções independentes de VPN Full Tunnel**. Não são uma configuração de split tunnel e não devem ser descritas como se uma fosse apenas acesso remoto e a outra uma VPN site-to-site.

Em uma arquitetura Full Tunnel, o tráfego dos clientes abrangido pela configuração da VPN é encaminhado pelo túnel e pelo gateway de saída configurado. Rotas, regras de NAT, políticas de firewall e comportamento do gateway devem ser analisados separadamente para cada implementação.

## Tecnologias principais

| Área | Tecnologia | Função |
|---|---|---|
| Virtualização | VMware Workstation | Hospedagem de máquinas virtuais e redes isoladas |
| Firewall / roteamento | pfSense | Políticas de firewall, roteamento, segmentação e serviços VPN |
| Nuvem | Oracle Cloud Infrastructure | Infraestrutura Linux hospedada em nuvem |
| Sistema operacional | Ubuntu Server | Gateway Linux e workloads relacionados ao monitoramento |
| VPN | WireGuard | Implementação de VPN Full Tunnel |
| VPN | OpenVPN | Implementação de VPN Full Tunnel |
| Monitoramento | Zabbix | Disponibilidade, métricas e monitoramento da infraestrutura |
| Visualização | Grafana | Dashboards e visibilidade operacional |

## Arquitetura de alto nível

![Arquitetura do homelab híbrido](images/architecture/hybrid-architecture-overview.png)

![Arquitetura das VPNs Full Tunnel](images/architecture/full-tunnel-vpn-architecture.png)

Os arquivos editáveis dos diagramas estão em [`diagrams/`](diagrams/).

## Estrutura do repositório

- `docs/` — documentação de arquitetura, nuvem, redes, VPN, monitoramento, operação e segurança.
- `images/` — diagramas e capturas de evidências sanitizadas.
- `diagrams/` — fontes editáveis dos diagramas Mermaid.
- `scripts/` — scripts auxiliares e exemplos operacionais.
- `examples/` — exemplos sanitizados de monitoramento e rede.
- `resources/` — referências e materiais de estudo.

## Monitoramento

Servidor Zabbix: `192.168.244.128` (endereço do laboratório; substitua ou oculte se publicar fora do contexto do homelab).

O Zabbix monitora o pfSense e a instância Ubuntu na Oracle Cloud. O Grafana utiliza o Zabbix como fonte de dados para visualizar métricas de infraestrutura, rede e VPN.

O dashboard reúne métricas do host Oracle, tráfego e contadores da interface WireGuard, tráfego/status/contadores da interface OpenVPN e métricas de conectividade do pfSense. Status de interface e contadores de tráfego não comprovam, isoladamente, que um cliente VPN esteja conectado; isso exige um item específico de sessão/cliente.

## Segurança e publicação

Nunca publique neste repositório chaves privadas, perfis `.ovpn`, senhas, tokens de API, credenciais de nuvem, backups de configuração sem sanitização, identificadores de conta ou informações sensíveis de IP público.

Todas as capturas de tela e exemplos devem ser revisados e sanitizados antes da publicação. Consulte [`docs/security/publication-checklist.md`](docs/security/publication-checklist.md).

## Precisão técnica

Este repositório é um portfólio técnico e um registro de aprendizado. Ele diferencia observações verificadas de configurações planejadas ou manuais. Rotas, regras de firewall, NAT e persistência devem ser revalidados antes de serem descritos como prontos para produção.

## English documentation

See [README.md](README.md).
