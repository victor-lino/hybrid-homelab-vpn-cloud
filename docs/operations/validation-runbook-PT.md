# Roteiro de validação

Utilize este checklist após alterações em VPN, roteamento, NAT, firewall ou monitoramento.

## WireGuard Full Tunnel
- Confirme o handshake do peer no endpoint relevante.
- Confirme que a rota padrão do cliente aponta para o túnel.
- Confirme encaminhamento e NAT de saída para `10.30.0.0/24`.
- Confirme a resolução DNS pelo caminho esperado.
- Confirme o endereço de saída externo do cliente.
- Confirme o tráfego de retorno e os estados do firewall.

## OpenVPN Full Tunnel
- Confirme que o serviço `ovpns1` está em execução.
- Confirme a conexão do cliente e o endereço atribuído em `10.0.8.0/24`.
- Confirme que a rota padrão do cliente aponta para o túnel.
- Confirme as políticas de firewall e o NAT de saída.
- Confirme a resolução DNS e o endereço de saída externo.
- Confirme o tráfego de retorno e os estados do firewall.

## Monitoramento
- Confirme a disponibilidade do agente Zabbix e os últimos dados.
- Confirme os dados SNMP do pfSense.
- Confirme a fonte de dados e os painéis do Grafana.
- Não deduza sessões de clientes apenas pelo status da interface.

Registre data, endpoint testado, resultado esperado, resultado obtido e eventual rollback.
