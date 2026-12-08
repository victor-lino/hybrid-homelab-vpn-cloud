# Topologia e endereçamento de rede

A tabela registra endereços conhecidos do laboratório. Ela é documentação, não substitui a conferência da configuração atual do pfSense e do VMware.

| Segmento / componente | Rede ou endereço |
|---|---|
| LAN principal | `192.168.244.0/24` |
| LAN do pfSense | `192.168.244.1` |
| Servidor Zabbix | `192.168.244.128` |
| WAN do pfSense (lado do laboratório) | `192.168.15.128` |
| SecurityLab | `192.168.250.0/24` |
| Interface SecurityLab do pfSense | `192.168.250.1` |
| VCN Oracle | `10.20.0.0/16` |
| IP privado da instância Oracle | `10.20.1.122` |
| WireGuard | `10.30.0.0/24` |
| OpenVPN TUN Full Tunnel | `10.0.8.0/24` |
| OpenVPN TAP SecurityLab | `10.9.0.0/24` |

Mantenha o SecurityLab isolado. Não altere VMnet0, VMnet7 ou VMnet11 em atividades de rede sem relação com esses segmentos. A rede NAT VMnet8 foi a única rede virtual do VMware anteriormente indicada como passível de ajustes.

Antes de alterar rotas, NAT ou regras de firewall, exporte a configuração atual e documente o procedimento de rollback.
