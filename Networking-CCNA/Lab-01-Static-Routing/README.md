
# Lab 01 - Static Routing IPv4

## Objetivo

Implementar roteamento estático IPv4 entre duas
redes locais distintas utilizando roteadores Cisco.

## Cenário

Simulação de duas unidades de uma empresa fictícia
que precisam estabelecer comunicação entre suas LANs.

## Tecnologias utilizadas

- Cisco Packet Tracer
- Cisco IOS
- IPv4
- Static Routing
- ICMP
- Git
- GitHub

## Topologia

![Topologia](Topologia2026-12-12 14-44-51.png)

## Endereçamento IP

| Dispositivo | Interface | IP | Prefixo |
|---|---|---|---|
| PC-01 | Fa0 | 192.168.10.10 | /24 |
| R1 | G0/0 | 192.168.10.1 | /24 |
| R1 | G0/1 | 10.0.0.1 | /30 |
| R2 | G0/1 | 10.0.0.2 | /30 |
| R2 | G0/0 | 192.168.20.1 | /24 |
| PC-02 | Fa0 | 192.168.20.10 | /24 |

## Configurações

- [Roteador R1](configurations/R1.txt)
- [Roteador R2](configurations/R2.txt)

## Testes de conectividade

- [ ] Comunicação com o gateway local
- [ ] Comunicação entre os roteadores
- [ ] Comunicação entre as LANs
- [ ] Validação das tabelas de roteamento
- [ ] Validação com traceroute

## Evidências

### Ping

![Teste de Ping](evidence/Teste ping -2 2026-12-12 14-48-37.png)
![Teste de Ping](evidence/Teste ping-1 2026-12-12 14-50-37.png)


### Traceroute

![Traceroute](evidence/Teste Tracert 2026-12-12 14-55-59.png)

### Tabelas de roteamento

[Consultar tabelas](evidence/routing-table.txt)

## Troubleshooting

em um dos routeadores foi feito um no ip route e passado uma rota estatica 
para assim, simular um problema de rotas

## Resultados

foi feito um ping em todos os dispositivos, validando rota por rota 

## Conhecimentos desenvolvidos

- Endereçamento IPv4
- Subnetting
- Configuração de interfaces Cisco
- Roteamento estático
- Troubleshooting de redes
- Documentação técnica
- Versionamento de arquivos

## Arquivo do laboratório

[Packet Tracer](static-routing.pkt)

## Autor

Felipe Carvalho
