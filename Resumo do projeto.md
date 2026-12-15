# Loop Avoidance with Rapid PVST+

**Autora:** Vovilo Madalena Cunha — CCNA  
**Data de conclusão:** 9 de outubro de 2026  
**Duração:** 1 hora e 20 minutos  
**Estado:** concluído com sucesso

## Resumo do projeto

Laboratório de switching dedicado à prevenção de loops e à seleção de caminhos com Rapid PVST+. Foram executados os oito pontos do enunciado, incluindo a ativação do protocolo em três switches, a definição de Root Bridges por VLAN, a configuração global de Edge Ports e a manipulação do caminho da VLAN 23.

A conectividade entre R3 e R2 foi validada por ping. A análise da tabela de endereços MAC e do Spanning Tree confirmou o percurso R3 → SW2 → SW3 → SW1 → R2, utilizando Gi3/0 na ligação entre SW2 e SW3. Foi também confirmado o percurso R1 → SW1 → SW3 → R4, associado à VLAN 14.

O resultado demonstra a aplicação de redundância de camada 2 com caminhos controlados, sem desativar interfaces e mantendo a localização das raízes definida no enunciado.

## Topologia e endereçamento

O cenário contém três switches e quatro routers. Os routers iniciaram o laboratório com IPv4 configurado; as VLANs e os trunks 802.1Q estavam igualmente preconfigurados.

| Equipamento | Interface do router | IPv4 | VLAN | Ligação ao switch |
|---|---|---|---|---|
| R1 | Gi0/1 | 10.100.14.1/27 | 14 | SW1 Gi0/1 |
| R2 | Gi0/1 | 10.100.23.1/27 | 23 | SW1 Gi0/2 |
| R3 | Gi0/1 | 10.100.23.2/27 | 23 | SW2 Gi0/0 |
| R4 | Gi0/1 | 10.100.14.2/27 | 14 | SW3 Gi0/1 |

| VLAN | Rede | Máscara | Hosts utilizáveis | Broadcast | Root Bridge final |
|---|---|---|---|---|---|
| 14 | 10.100.14.0/27 | 255.255.255.224 | 10.100.14.1–10.100.14.30 | 10.100.14.31 | SW3 |
| 23 | 10.100.23.0/27 | 255.255.255.224 | 10.100.23.1–10.100.23.30 | 10.100.23.31 | SW2 |

| Ligação entre switches | Interface A | Interface B |
|---|---|---|
| SW1 ↔ SW2 | SW1 Gi0/0 | SW2 Gi0/1 |
| SW1 ↔ SW3 | SW1 Gi0/3 | SW3 Gi0/0 |
| SW2 ↔ SW3 — ligação 1 | SW2 Gi0/2 | SW3 Gi0/2 |
| SW2 ↔ SW3 — ligação 2 | SW2 Gi3/0 | SW3 Gi3/0 |

As ligações paralelas entre SW2 e SW3 são tratadas individualmente pelo STP neste cenário. Um EtherChannel faria com que fossem vistas como uma única interface lógica, alterando a seleção de portas proposta no exercício.

## Execução dos oito pontos

| Ponto | Trabalho realizado | Verificação / resultado |
|---|---|---|
| 1 | Verificação dos IPs, VLANs, trunks e ligações preconfiguradas | Base de conectividade confirmada para execução do lab |
| 2 | Ativação de Rapid-PVST+ nos três switches | Instâncias de Spanning Tree em RSTP |
| 3 | Definição explícita da menor prioridade no SW2 para VLAN 23 | SW2 como Root Bridge da VLAN 23 |
| 4 | Utilização de `root primary` no SW3 para VLAN 14 | SW3 como Root Bridge da VLAN 14 |
| 5 | Identificação e consulta das portas bloqueadas | Análise de redundância e estado Discarding |
| 6 | Ativação global de PortFast para portas de acesso ligadas aos routers | Verificação de Edge Ports |
| 7 | Ping R3–R2 e consulta das tabelas MAC | Conectividade e análise do caminho de camada 2 |
| 8 | Manipulação de custo numa única interface e prioridade de porta | Caminho final pela Gi3/0, passando por SW3 e SW1 |

## Configuração de referência

Os blocos seguintes documentam os comandos orientados durante o laboratório. A conclusão e os percursos finais foram confirmados pela autora; este relatório não inclui uma exportação integral da running-config nem transcrições das saídas CLI. Os valores de custo e prioridade abaixo representam a solução indicada no acompanhamento.

### SW1

```ios
configure terminal
spanning-tree mode rapid-pvst
spanning-tree portfast default
interface gigabitEthernet0/0
 spanning-tree vlan 23 cost 50000
end
```

### SW2

```ios
configure terminal
spanning-tree mode rapid-pvst
spanning-tree vlan 23 priority 0
spanning-tree portfast default
interface gigabitEthernet3/0
 spanning-tree vlan 23 port-priority 64
end
```

### SW3

```ios
configure terminal
spanning-tree mode rapid-pvst
spanning-tree vlan 14 root primary
spanning-tree portfast default
end
```

Após validação, o comando para persistir a configuração em cada switch é:

```ios
copy running-config startup-config
```

## Fundamentação das decisões de configuração

### Root Bridges por VLAN

No SW2, `spanning-tree vlan 23 priority 0` define explicitamente a menor prioridade configurável. Com o Extended System ID, a saída pode apresentar prioridade 23: prioridade base 0 mais o identificador da VLAN 23.

No SW3, `spanning-tree vlan 14 root primary` ajusta a prioridade com base na raiz existente no momento da execução. Com os restantes switches em valores por defeito, normalmente define 24576, apresentado como 24590 para VLAN 14. O comando não reajusta continuamente a prioridade se surgir posteriormente uma raiz mais preferível.

Rapid PVST+ mantém uma instância por VLAN, permitindo que SW2 seja raiz da VLAN 23 e SW3 seja raiz da VLAN 14 na mesma infraestrutura.

### Discarding e ligações redundantes

Antes da manipulação do ponto 8, com custos e prioridades de porta por defeito, a Gi3/0 do SW3 era a candidata esperada a Alternate/Discarding perante a ligação paralela Gi0/2. Esta previsão deve ser confirmada pelos Port IDs efetivamente anunciados e pelos custos apresentados no equipamento; o desenho, isoladamente, não mostra todos os critérios de eleição.

Na CLI, `Altn BLK` identifica uma porta alternativa em estado bloqueado; em RSTP, esse estado corresponde a Discarding. A interface continua disponível como caminho redundante, embora não encaminhe tráfego de utilizador nessa VLAN.

### Edge Ports

`spanning-tree portfast default`, executado em configuração global, ativa PortFast por defeito nas portas de acesso. As portas ligadas aos routers podem assim aparecer como `P2p Edge`, transitando rapidamente para forwarding.

O comando não ativa PortFast nos trunks entre switches. É necessário verificar o modo operacional das portas e eventuais configurações individuais que se sobreponham ao valor global. PortFast não desativa o Spanning Tree.

### Manipulação do caminho da VLAN 23

Foram combinadas duas decisões independentes:

1. Na Gi3/0 do SW2, a prioridade de porta 64 torna o Port ID anunciado nessa ligação preferível ao da ligação paralela com prioridade 128, quando os critérios anteriores estão empatados. O SW3 passa a escolher Gi3/0 como Root Port.
2. Na Gi0/0 do SW1, o custo 50000 torna o caminho direto para SW2 menos preferível do que o caminho através do SW3. O SW1 passa a escolher Gi0/3 como Root Port da VLAN 23.

A prioridade foi ajustada no SW2 porque, neste desempate, o SW3 compara o Port ID do emissor das BPDUs. O custo foi ajustado no SW1 porque é esse switch que precisa de mudar a sua escolha de caminho até à raiz.

| Método de cálculo, com links de 1 Gbit/s por defeito | Custo via SW3 | Custo direto configurado no SW1 |
|---|---|---|
| Short | 4 + 4 = 8 | 50000 |
| Long | 20000 + 20000 = 40000 | 50000 |

A condição necessária é que o custo direto exceda o custo acumulado através do SW3. Os custos reais devem sempre ser consultados antes de aplicar o valor.

Esta solução respeita as restrições: altera custos apenas numa interface, mantém a localização das raízes e não desativa ligações. As alterações de custo e prioridade de porta são específicas da VLAN 23.

## Validação final

### Percursos confirmados

| Comunicação | VLAN | Percurso final |
|---|---|---|
| R3 ↔ R2 | 23 | R3 ↔ SW2 ↔ SW3 ↔ SW1 ↔ R2 |
| R1 ↔ R4 | 14 | R1 ↔ SW1 ↔ SW3 ↔ R4 |

Na VLAN 23, o percurso SW2–SW3 utiliza Gi3/0 em ambos os switches. Os pings entre R3 e R2 funcionaram após a alteração. Confirmado a conclusão de todos os parâmetros do laboratório.

### Estados esperados após a solução de referência — VLAN 23

| Switch | Interface | Papel esperado | Estado esperado |
|---|---|---|---|
| SW1 | Gi0/0 → SW2 | Alternate | Discarding / BLK |
| SW1 | Gi0/3 → SW3 | Root | Forwarding |
| SW2 | Gi0/1 → SW1 | Designated | Forwarding |
| SW2 | Gi0/2 → SW3 | Designated | Forwarding |
| SW2 | Gi3/0 → SW3 | Designated | Forwarding |
| SW3 | Gi0/0 → SW1 | Designated | Forwarding |
| SW3 | Gi0/2 → SW2 | Alternate | Discarding / BLK |
| SW3 | Gi3/0 → SW2 | Root | Forwarding |

Esta tabela descreve o resultado esperado da configuração documentada;

### Comandos de verificação

Nos switches:

```ios
show vlan brief
show interfaces trunk
show cdp neighbors
show etherchannel summary
show spanning-tree summary
show spanning-tree root
show spanning-tree vlan 14
show spanning-tree vlan 23
show spanning-tree blockedports
show mac address-table dynamic vlan 23
show mac address-table dynamic vlan 14
```

Para verificar Edge Ports:

```ios
! SW1: portas para R1 e R2
show spanning-tree interface gigabitEthernet0/1
show spanning-tree interface gigabitEthernet0/2

! SW2: porta para R3
show spanning-tree interface gigabitEthernet0/0

! SW3: porta para R4
show spanning-tree interface gigabitEthernet0/1
```

Para analisar as ligações paralelas no SW3:

```ios
show spanning-tree interface gigabitEthernet0/2 detail
show spanning-tree interface gigabitEthernet3/0 detail
```

Nos routers, os testes podem ser reproduzidos com:

```ios
! R3 → R2
ping 10.100.23.1 source 10.100.23.2 repeat 20

! R2 → R3
ping 10.100.23.2 source 10.100.23.1 repeat 20

! R1 → R4
ping 10.100.14.2 source 10.100.14.1 repeat 20

! Consulta local em cada router
show ip interface brief
show ip arp
show interfaces gigabitEthernet0/1
```

### Leitura da tabela MAC

Após aprendizagem e troca de tráfego bidirecional, estas são as interfaces esperadas para os MACs de R2 e R3:

| Switch | MAC de R2 | MAC de R3 |
|---|---|---|
| SW2 | Gi3/0 | Gi0/0 |
| SW3 | Gi0/0 | Gi3/0 |
| SW1 | Gi0/2 | Gi0/3 |

Os endereços MAC reais não foram incluídos porque não foram fornecidos na evidência disponível. A tabela MAC aprende o endereço de origem dos frames recebidos; deve ser analisada em conjunto com os papéis e estados do STP. Broadcasts ARP podem provocar aprendizagem em switches que não transportam o percurso unicast final.

## Pontos de aprendizagem

1. **Separar conectividade de seleção de caminho.** Um ping bem-sucedido confirma alcance IP, mas não demonstra, sozinho, que o tráfego percorreu as interfaces exigidas. A validação completa combina ping, tabela MAC e Spanning Tree.
2. **Compreender a raiz por VLAN.** A Root Bridge define a referência para a árvore de cada VLAN. Não é obrigatório que todo o tráfego entre dois equipamentos atravesse a raiz.
3. **Distinguir prioridade de bridge, custo e prioridade de porta.** A prioridade de bridge influencia a eleição da raiz; o custo influencia o caminho até à raiz; a prioridade de porta atua em desempates após os critérios anteriores.
4. **Aplicar a alteração no lado correto.** Alterar o custo na porta de entrada do SW1 influencia a sua Root Port. Alterar a prioridade no emissor SW2 influencia a escolha entre os anúncios recebidos pelo SW3 nos links paralelos.
5. **Interpretar papéis e estados separadamente.** Root, Designated e Alternate são papéis; Forwarding e Discarding são estados. Uma porta Alternate bloqueada preserva redundância sem criar um loop ativo.
6. **Avaliar custos acumulados.** A comparação relevante é entre caminhos completos até à raiz. O método short ou long altera os valores numéricos utilizados.
7. **Usar Edge Ports corretamente.** PortFast acelera a entrada em forwarding das portas de acesso ligadas aos equipamentos finais, mantendo o protocolo ativo.
8. **Controlar alterações por VLAN.** A utilização de comandos específicos da VLAN 23 permite ajustar o seu caminho sem aplicar a mesma alteração à VLAN 14.
9. **Documentar resultados verificáveis.** Registar endereçamento, interfaces, comandos, raízes e percursos torna o laboratório reproduzível e facilita a identificação de diferenças em futuras execuções.

## Competências Demonstradas

- Configuração e interpretação de Rapid PVST+ em ambiente com redundância de camada 2.
- Controlo de Root Bridges e caminhos por VLAN.
- Utilização de PortFast global e verificação de Edge Ports.
- Análise de BPDUs através dos critérios de eleição e desempate.
- Diagnóstico com ping, ARP, tabela MAC e comandos `show spanning-tree`.
- Execução de alterações sob restrições técnicas e documentação dos resultados.

## Referências técnicas

- [Cisco — Spanning Tree Protocols](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst6500/ios/15-5SY/config_guide/sup2T/15_4_sy_swcg_2T/spanning_tree.html)
- [Cisco — Optional STP Features](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst6500/ios/15-4SY/config_guide/sup2T/15_4_sy_swcg_2T/spanning_tree_features.html)
- Enunciado do laboratório *Loop Avoidance with Rapid PVST+* e orientações de configuração discutidas durante a execução.

---

**Vovilo Madalena Cunha | CCNA | Routing & Switching | Troubleshooting**  

`#vovilocunha_ccna`
