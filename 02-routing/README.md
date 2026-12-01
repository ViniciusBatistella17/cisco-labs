# Lab 02 — Routing entre redes

## Objetivo
Interligar duas sub-redes IPv4 por meio de um roteador Cisco e investigar o encaminhamento de pacotes e falhas de conectividade.

## Topologia
Um Cisco 2911, dois switches Cisco 2960 e quatro PCs, divididos entre Financeiro e TI.

```mermaid
graph TD
 R[Router 2911] ---|Gi0/0| F[Switch Financeiro]
 R ---|Gi0/1| T[Switch TI]
 F --- PC0
 F --- PC1
 T --- PC2
 T --- PC3
```

## Endereçamento
Máscara de todas as interfaces IPv4 configuradas: `255.255.255.0` (/24).

| Dispositivo | IPv4 | Gateway |
|---|---|---|
| PC0 | 192.168.10.1 | 192.168.10.254 |
| PC1 | 192.168.10.2 | 192.168.10.254 |
| PC2 | 192.168.20.1 | 192.168.20.254 |
| PC3 | 192.168.20.2 | 192.168.20.254 |
| Router Gi0/0 | 192.168.10.254 | — |
| Router Gi0/1 | 192.168.20.254 | — |

## Configuração do roteador
```text
enable
configure terminal
interface GigabitEthernet0/0
ip address 192.168.10.254 255.255.255.0
no shutdown
exit
interface GigabitEthernet0/1
ip address 192.168.20.254 255.255.255.0
no shutdown
end
show ip interface brief
show ip route
```
![Configuração de interface](images/config-interface.png)

## Validação e análise
Após configurar os gateways, o ping entre redes funcionou. A captura inicial mostra um timeout seguido de resposta; a resolução ARP é uma explicação compatível com esse comportamento.

![Ping entre redes](images/ping-entre-redes.png)

### Tabela de roteamento
- C (Connected): redes 192.168.10.0/24 e 192.168.20.0/24.
- L (Local): endereços das interfaces 192.168.10.254/32 e 192.168.20.254/32.
- Não foi configurada rota padrão nem protocolo de roteamento dinâmico.

![Rotas ativas](images/rotas-ativas.png)

### ARP e ICMP
No modo Simulation, o roteador realizou resolução ARP na rede de destino. O broadcast ARP alcançou os dois PCs de TI; após a resolução, o ICMP foi encaminhado ao destino em unicast. Isso não equivale ao flooding de um quadro unicast desconhecido pelo switch.

![ARP broadcast](images/arp-broadcast.png)
![ICMP unicast](images/icmp-unicast.png)

### Inspeção da PDU no roteador
| Campo | Entrada | Saída |
|---|---|---|
| MAC origem | 0030.A316.4462 | 0001.63DB.C702 |
| MAC destino | 0001.63DB.C701 | 0001.978C.5190 |
| IP origem | 192.168.10.1 | 192.168.10.1 |
| IP destino | 192.168.20.2 | 192.168.20.2 |
| TTL | 255 | 254 |

O roteador reencapsula o pacote em um novo quadro Ethernet e decrementa o TTL. Os endereços IP permanecem iguais neste cenário sem NAT.

![PDU de entrada](images/pdu-entrada.png)
![PDU de saída](images/pdu-saida.png)

## Troubleshooting
### Cenário 1 — PC3 sem gateway
Resultados relatados durante o laboratório:

| Teste | Resultado |
|---|---|
| PC3 → PC2 | Sucesso |
| PC3 → PC0 | Falha |
| PC0 → PC3 | Falha |
| PC3 → gateway local | Sucesso |

A comunicação local independe do gateway. Para responder ao PC0, o PC3 precisa de uma rota para a rede remota. O gateway foi restaurado após o teste.

### Cenário 2 — Interface Gi0/1 desativada
O comando `shutdown` colocou Gi0/1 em `administratively down/down`, mantendo seu IP configurado.

![Interface desativada](images/interface-desativada.png)

| Teste | Resultado |
|---|---|
| PC0 → PC1 | Sucesso |
| PC2 → PC3 | Sucesso |
| PC0 → PC3 | Destination host unreachable (gateway do Financeiro) |
| PC2 → gateway local | Request timed out |

![Ping no Financeiro e falha entre redes](images/ping-financeiro.png)
![Gateway inacessível](images/gateway-inacessivel.png)

As rotas C e L de TI desapareceram da tabela, enquanto as rotas do Financeiro permaneceram.

![Rotas após shutdown](images/rotas-apos-shutdown.png)

### Restauração
Reativar Gi0/1 com `no shutdown`, validar as interfaces, a tabela de roteamento e os pings entre redes. Salvar com `copy running-config startup-config`. A conclusão dessa etapa foi informada durante o laboratório.

## Arquivo de simulação
[Abrir routing.pkt](routing.pkt) no Cisco Packet Tracer. O arquivo original foi preservado; sua configuração interna não foi inspecionada fora do simulador.
