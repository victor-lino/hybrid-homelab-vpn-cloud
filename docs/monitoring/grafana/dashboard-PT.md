# Dashboard Grafana

O dashboard `88 04 - Hybrid Homelab & VPN Cloud` apresenta métricas coletadas pelo Zabbix.

## Cobertura do dashboard

- Host Oracle: CPU, RAM, memória disponível, uso de disco, espaço disponível, tráfego de rede, uptime, núcleos de CPU, processos e disponibilidade do agente.
- WireGuard: tráfego, erros e descartes da interface `wg0`.
- OpenVPN: tráfego, status da interface `ovpns1`, contadores de tráfego do firewall, erros e descartes.
- pfSense: disponibilidade via ICMP, perda de pacotes e tempo de resposta.

## Notas de interpretação

O item de status operacional da interface WireGuard retornou anteriormente `unknown (0)`. Ele não deve ser rotulado como conectividade do túnel.

O status `up (1)` da interface OpenVPN indica que a interface está ativa, não que exista um cliente conectado. Contadores de tráfego mostram atividade observada na interface, não uma sessão ativa confirmada.

## Evidências

Coloque capturas sanitizadas do dashboard em `images/monitoring/`. Sequência recomendada:
1. Visão geral do dashboard.
2. Painéis Oracle e WireGuard.
3. Painéis OpenVPN e pfSense.
