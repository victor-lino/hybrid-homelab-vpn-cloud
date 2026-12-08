# OpenVPN — Full Tunnel

## Função

O serviço OpenVPN principal é a segunda implementação independente de VPN Full Tunnel deste laboratório.

## Detalhes conhecidos do serviço

- Serviço/interface no pfSense: `ovpns1`
- Transporte: UDP
- Porta: `1195`
- Modo: TUN
- Rede VPN: `10.0.8.0/24`

## Comportamento Full Tunnel

A configuração principal de cliente OpenVPN foi projetada para encaminhar o tráfego padrão pelo túnel VPN e pelo gateway de saída configurado. Antes de documentar um teste ponta a ponta como bem-sucedido, confira as rotas enviadas ao cliente, a tabela de roteamento, as políticas de firewall, o NAT de saída, o DNS e a rota de retorno.

## Serviço separado do SecurityLab

Também foi configurado um serviço OpenVPN TAP separado para o SecurityLab isolado:
- Interface: `ovpns2`
- Transporte/porta: UDP `1194`
- Rede: `10.9.0.0/24`

Não confunda esse segmento TAP isolado com o serviço OpenVPN Full Tunnel principal em `ovpns1`.

## Observação sobre monitoramento

O Zabbix coleta tráfego da interface `ovpns1`, status da interface, contadores de tráfego do firewall, erros e descartes. O status `up (1)` confirma apenas o estado da interface; não comprova que exista uma sessão de cliente conectada. Para isso, seria necessário um item específico de sessão/cliente.
