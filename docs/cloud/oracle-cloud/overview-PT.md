# Oracle Cloud Infrastructure

## Instância

- Sistema operacional: Ubuntu Server `24.04.5 LTS`
- IP privado: `10.20.1.122`
- VCN: `10.20.0.0/16`
- Interface WireGuard: `wg0`, `10.30.0.1:51820`
- Zabbix Agent 2: `7.0.32`
- Hostname técnico no Zabbix: `ORACLE-HYBRID-HOMELAB`

## Integração com monitoramento

A instância Oracle é monitorada pelo Zabbix Server em `192.168.244.128`. Durante a validação, os testes do agente confirmaram `agent.ping=1` e versão `7.0.32`.

A configuração do agente utilizou o servidor Zabbix como servidor passivo e ativo:
- `Server=192.168.244.128`
- `ServerActive=192.168.244.128`
- `Hostname=ORACLE-HYBRID-HOMELAB`

## Orientações para publicação

Oculte tenancy IDs, OCIDs, IPs públicos, material SSH, chaves de API e dados da conta nas capturas e exemplos de configuração.
