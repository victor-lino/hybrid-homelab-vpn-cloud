# WireGuard — Full Tunnel

## Função

O WireGuard é uma das duas implementações independentes de VPN Full Tunnel do laboratório.

## Detalhes conhecidos das interfaces

- Interface na Oracle: `wg0`
- Endereço na Oracle: `10.30.0.1:51820`
- Interface no pfSense: `tun_wg0` (`ORACLE-WG`), `10.30.0.2/24`
- Rede VPN: `10.30.0.0/24`
- Uma configuração de peer Full Tunnel utilizou `AllowedIPs = 0.0.0.0/0`.

## Comportamento Full Tunnel

A configuração Full Tunnel do cliente encaminha o tráfego IPv4 padrão pelo WireGuard. O comportamento de saída depende das rotas dos peers, encaminhamento IP, políticas de firewall e NAT no gateway.

Uma regra NAT foi utilizada para a rede de origem `10.30.0.0/24` como parte do desenho de saída Full Tunnel. Confira a posição atual da regra, o encaminhamento do gateway, o DNS e a rota de retorno antes de afirmar que tudo está operacional.

## Observação sobre monitoramento

O Zabbix coleta tráfego, erros e descartes da interface WireGuard. O item de status operacional da interface retornou anteriormente `unknown (0)`; não utilize esse item como prova de saúde do túnel ou de conexão de clientes.

Nunca publique chaves privadas, configurações completas de peers, chaves pré-compartilhadas ou QR codes de clientes.
