# Visão geral da arquitetura

## Objetivo

O laboratório conecta recursos locais virtualizados à infraestrutura em nuvem, oferece conectividade VPN Full Tunnel segura e centraliza o monitoramento.

## Componentes

- VMware Workstation hospeda o laboratório virtualizado e suas redes virtuais separadas.
- pfSense fornece firewall, roteamento, segmentação e serviços relacionados a VPN.
- Oracle Cloud hospeda uma instância Ubuntu 24.04.5 LTS com endereço privado `10.20.1.122` na VCN `10.20.0.0/16`.
- WireGuard e OpenVPN são duas implementações independentes de VPN Full Tunnel.
- Zabbix Server (`192.168.244.128`) coleta dados de monitoramento.
- Grafana apresenta as métricas coletadas.

## Referências de rede

| Componente | Endereço / rede | Observações |
|---|---|---|
| LAN pfSense | `192.168.244.1/24` | LAN principal do laboratório |
| Zabbix Server | `192.168.244.128` | Servidor de monitoramento |
| pfSense SecurityLab | `192.168.250.1` | Segmento isolado de laboratório |
| VCN Oracle | `10.20.0.0/16` | Rede virtual na OCI |
| Instância Oracle | `10.20.1.122` | Endereço privado |
| WireGuard | `10.30.0.0/24` | Rede da interface WG |
| OpenVPN remoto TUN | `10.0.8.0/24` | UDP 1195; Full Tunnel |
| OpenVPN SecurityLab TAP | `10.9.0.0/24` | Serviço separado; não confundir com o OpenVPN Full Tunnel principal |

## Esclarecimento sobre Full Tunnel

Tanto o WireGuard quanto o serviço OpenVPN principal foram configurados como soluções VPN Full Tunnel. O tráfego dos clientes é encaminhado pelo respectivo túnel e pelo caminho de saída configurado. São implementações independentes, com requisitos próprios de endereçamento, roteamento, firewall e NAT.

O serviço OpenVPN TAP separado do SecurityLab (`10.9.0.0/24`, UDP 1194) é um segmento isolado de laboratório e não deve ser representado como o serviço Full Tunnel principal sem validação específica.

## Notas de validação

Uma rota configurada manualmente para `10.20.0.0/16` via `tun_wg0` e uma liberação no firewall do host Oracle para TCP `10050`, com origem no servidor Zabbix, foram utilizadas para permitir o acesso do agente. A persistência após reinicialização deve ser verificada antes de afirmar que essas configurações são permanentes.

Não publique IPs públicos, perfis VPN, chaves privadas ou exports de firewall sem sanitização.
