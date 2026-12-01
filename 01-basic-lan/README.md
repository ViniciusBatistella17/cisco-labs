# Lab 01 — Basic LAN

## Objetivo
Implementar uma rede local IPv4 e investigar o encaminhamento de quadros em um switch de camada 2.

## Topologia
![Topologia da LAN](images/topologia.png)

Equipamentos: um Cisco 2960-24TT, quatro PCs e quatro conexões Ethernet. Sem roteador, DHCP ou gateway.

## Endereçamento planejado
Rede: `192.168.10.0/24`; máscara: `255.255.255.0`; broadcast: `192.168.10.255`; 254 endereços de host utilizáveis.

| Dispositivo | IPv4 | MAC | Porta |
|---|---|---|---|
| PC0 | 192.168.10.1 | 00e0.f984.ee51 | Fa0/1 |
| PC1 | 192.168.10.2 | 00d0.ff3a.25e3 | Fa0/2 |
| PC2 | 192.168.10.3 | 00e0.b0de.50c0 | Fa0/3 |
| PC3 | 192.168.10.4 | 000c.cfe2.d831 | Fa0/4 |

## Validação e análise
Os testes de ping entre PC0 e os demais PCs foram bem-sucedidos na configuração inicial.

### Tabela MAC
O comando `show mac address-table` mostrou quatro entradas dinâmicas na VLAN 1. O switch aprende os MACs de origem dos quadros e associa cada um à porta de entrada.

![Tabela MAC](images/tabela-mac.png)

### ARP
O comando `arp -a` no PC0 mostrou as associações IPv4–MAC dos demais computadores. ARP resolve endereços IPv4 em endereços MAC na rede local.

![Tabela ARP](images/tabela-arp.png)

### ICMP e Unknown Unicast Flooding
No modo Simulation, um quadro com ICMP destinado ao PC1 foi encaminhado também ao PC2 e PC3. A inspeção da PDU confirmou que o MAC de destino não estava na tabela do switch. Os outros PCs descartaram o quadro. Não se tratava de um broadcast ARP.

![Flooding](images/flooding-topologia.png)

![Detalhes da PDU](images/flooding-pdu.png)

No segundo teste, a solicitação e a resposta passaram apenas pelo PC0, switch e PC1, comportamento consistente com o aprendizado dinâmico do MAC de destino.

![Known unicast](images/known-unicast.png)

## Troubleshooting
PC0 permaneceu com `192.168.10.1/24`, sem gateway.

| Configuração experimental do PC3 | Resultado observado | Explicação |
|---|---|---|
| 192.168.20.4/24 | Ping falhou | Sub-redes distintas, sem roteamento |
| 192.168.10.4/16 | Ping funcionou | Ambos consideram o outro IP local |
| 192.168.20.4/16 | Ping falhou nos dois sentidos | PC3 considera PC0 local, mas PC0 não possui rota para PC3 |

No último cenário, a chegada da solicitação ao PC0 e a falha no retorno são uma explicação teórica, não uma captura confirmada.

## Comandos utilizados
- `ipconfig`: consultar configuração IPv4.
- `ping`: testar conectividade.
- `arp -a`: consultar cache ARP.
- `show mac address-table`: consultar tabela MAC do switch.
- `enable`, `configure terminal`, `end`: navegar entre modos do Cisco IOS.
- `no ip domain-lookup`: desabilitar consultas DNS automáticas para comandos desconhecidos.

## Arquivo de simulação
[Baixar basic-lan.pkt](basic-lan.pkt) e abrir no Cisco Packet Tracer. A configuração final deve corresponder à tabela de endereçamento acima; validar os pings após restaurar o PC3.

## Aprendizados
Switching de camada 2, IPv4 e CIDR, ARP, ICMP, aprendizado de MAC, flooding e diagnóstico de falhas de endereçamento.
