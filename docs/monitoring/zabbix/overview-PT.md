# Monitoramento com Zabbix

## Servidor e sistemas monitorados

- Zabbix Server: `192.168.244.128`
- Versão do Zabbix: `7.0.25`
- Host Oracle: `ORACLE-HYBRID-HOMELAB`
- Zabbix Agent 2 Oracle: `7.0.32`
- pfSense monitorado via SNMP em `192.168.250.1:161`

## Verificações Oracle

Os itens validados do agente incluíram `agent.ping=1` e `agent.version=7.0.32`.

## Áreas monitoradas

- Métricas de CPU, memória, disco, rede, uptime e processos da Oracle.
- Tráfego, erros e descartes da interface WireGuard.
- Tráfego, status, contadores de firewall, erros e descartes da interface OpenVPN `ovpns1`.
- Conectividade, perda de pacotes e tempo de resposta do pfSense.

## Interpretação importante

Contadores de interface indicam tráfego observado naquela interface; isoladamente, não comprovam uma sessão de cliente VPN ativa. Utilize métricas específicas de sessão/cliente caso seja necessário visualizar clientes conectados.
