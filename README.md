# Avaliação 08 — Agregação de Links (EtherChannel) e Trunk

## 1. Identificação
Curso: Curso Superior de Tecnologia em Redes de Computadores
Disciplina: Comutação de Redes Locais
Atividade: Avaliação 08 — Prática de Simulação de Ambiente Hierárquico: Agregação de Links (Link Aggregation / EtherChannel) e Trunk
Aluno: Valderlany de Castro
Ferramenta utilizada: Cisco Packet Tracer 9.0.1
Arquivo da simulação: [`atividade-8-etherchannel.pkt`](atividade-8-etherchannel.pkt)

## 2. Objetivo
* Configurar canais de agregação de links (EtherChannel) entre os switches de **distribuição** e **núcleo** (**2 Gbps**) e entre os dois switches de **núcleo** (**4 Gbps**).
* Configurar as portas lógicas resultantes (**Port-channel**) como **trunk**, transportando as VLANs 10 (Alunos) e 20 (Visitantes).
* Validar a conectividade de ponta a ponta, de um switch de borda até o switch de borda do ramo oposto.

## 3. Topologia com portas e grupos de agregação

![Topologia](evidencias/topologia.png)

```mermaid
flowchart TB
    R[Router0] -- "Fa0/0 ↔ Fa9/1" --- C1[SW-CORE-01]
    R -- "Fa0/1 ↔ Fa9/1" --- C2[SW-CORE-02]
    C1 == "Port-channel 1 · LACP · 4 Gbps<br/>Gig5/1, Gig6/1, Gig7/1, Gig8/1<br/>TRUNK 10,20" === C2
    C1 == "Port-channel 2 · LACP · 2 Gbps<br/>Gig1/1, Gig2/1 · TRUNK 10,20" === D1[SW-DIST-01]
    C2 == "Port-channel 2 · LACP · 2 Gbps<br/>Gig1/1, Gig2/1 · TRUNK 10,20" === D2[SW-DIST-02]
    D1 -- "TRUNK · Gig5/1 ↔ Gig0/1" --- E1[SW-EDGE-01]
    D1 -- "TRUNK · Gig6/1 ↔ Gig0/1" --- E2[SW-EDGE-02]
    D2 -- "TRUNK · Gig5/1 ↔ Gig0/1" --- E3[SW-EDGE-03]
    D2 -- "TRUNK · Gig6/1 ↔ Gig0/1" --- E4[SW-EDGE-04]
    E1 -- "Fa0/1 · VLAN 10" --- PC1
    E1 -- "Fa0/2 · VLAN 20" --- L1[Laptop1]
    E2 -- "Fa0/1 · VLAN 10" --- PC2
    E2 -- "Fa0/2 · VLAN 20" --- L2[Laptop2]
    E3 -- "Fa0/1 · VLAN 10" --- PC3
    E3 -- "Fa0/2 · VLAN 20" --- L3[Laptop3]
    E4 -- "Fa0/1 · VLAN 10" --- PC4
    E4 -- "Fa0/2 · VLAN 20" --- L4[Laptop4]
```

## 4. Pesquisa: agregação de links (IEEE 802.3ad / PAgP / LACP)

**EtherChannel** agrupa várias interfaces físicas em uma única interface lógica, chamada **Port-channel**. Os principais efeitos são:

* **Mais largura de banda:** a capacidade é a soma dos enlaces. 2 × 1 Gbps = 2 Gbps e 4 × 1 Gbps = 4 Gbps.
* **Redundância:** se um enlace cai, o tráfego continua pelos demais sem reconvergência do STP.
* **Balanceamento de carga:** os fluxos são distribuídos entre os membros (por MAC ou IP de origem/destino).
* **STP:** enxerga o Port-channel como **uma única porta**, então os enlaces paralelos não são bloqueados.

| Protocolo | Padrão | Modos | Observação |
|-----------|--------|-------|------------|
| **LACP** | Aberto (IEEE 802.3ad / 802.1AX) | `active` / `passive` | Interoperável entre fabricantes. **Usado nesta atividade.** |
| **PAgP** | Proprietário Cisco | `desirable` / `auto` | Só funciona entre equipamentos Cisco. |
| Estático | — | `on` | Sem negociação. |

Com LACP, o canal se forma quando pelo menos um dos lados está em `active`. Aqui os dois lados usam `active`. Todas as portas membro precisam ter a mesma velocidade, duplex e modo (trunk) e as mesmas VLANs permitidas.

## 5. Documentação técnica

### 5.1 VLANs

| ID | Nome | Uso |
|----|------|-----|
| 10 | Alunos | Computadores (Fa0/1 dos switches de acesso) |
| 20 | Visitantes | Notebooks (Fa0/2 dos switches de acesso) |

### 5.2 Grupos de agregação (interfaces lógicas)

| Port-channel | Entre | Interfaces físicas | Protocolo | Capacidade | Modo |
|--------------|-------|--------------------|-----------|------------|------|
| **Po1** | SW-CORE-01 ↔ SW-CORE-02 | Gig5/1, Gig6/1, Gig7/1, Gig8/1 (nos dois) | LACP active | **4 Gbps** | trunk 10,20 |
| **Po2** | SW-CORE-01 ↔ SW-DIST-01 | Gig1/1, Gig2/1 (nos dois) | LACP active | **2 Gbps** | trunk 10,20 |
| **Po2** | SW-CORE-02 ↔ SW-DIST-02 | Gig1/1, Gig2/1 (nos dois) | LACP active | **2 Gbps** | trunk 10,20 |

> O número do Port-channel é local de cada switch. Por isso o SW-CORE-01 e o SW-CORE-02 têm, cada um, o seu próprio Po2 apontando para a distribuição do seu lado.

### 5.3 Ligações físicas entre os núcleos (membros do Po1)

| SW-CORE-01 | SW-CORE-02 |
|------------|------------|
| Gig5/1 | Gig7/1 |
| Gig6/1 | Gig6/1 |
| Gig7/1 | Gig8/1 |
| Gig8/1 | Gig5/1 |

### 5.4 Demais trunks (sem agregação)

| Switch | Interface | Vizinho |
|--------|-----------|---------|
| SW-DIST-01 | Gig5/1 / Gig6/1 | SW-EDGE-01 / SW-EDGE-02 (Gig0/1) |
| SW-DIST-02 | Gig5/1 / Gig6/1 | SW-EDGE-03 / SW-EDGE-04 (Gig0/1) |

### 5.5 Endereçamento dos dispositivos finais

| Dispositivo | Switch / Porta | VLAN | IP |
|-------------|----------------|------|----|
| PC1 | SW-EDGE-01 Fa0/1 | 10 | 192.168.1.1/24 |
| Laptop1 | SW-EDGE-01 Fa0/2 | 20 | 192.168.1.2/24 |
| PC2 | SW-EDGE-02 Fa0/1 | 10 | 192.168.1.3/24 |
| Laptop2 | SW-EDGE-02 Fa0/2 | 20 | 192.168.1.4/24 |
| PC3 | SW-EDGE-03 Fa0/1 | 10 | 192.168.1.5/24 |
| Laptop3 | SW-EDGE-03 Fa0/2 | 20 | 192.168.1.6/24 |
| PC4 | SW-EDGE-04 Fa0/1 | 10 | 192.168.1.7/24 |
| Laptop4 | SW-EDGE-04 Fa0/2 | 20 | 192.168.1.8/24 |
| Server0 | SW-EDGE-01 Gig0/2 | 1 | 192.168.1.9/24 |

## 6. Comandos Cisco IOS (sequência completa)

### 6.1 Switches de núcleo (SW-CORE-01 e SW-CORE-02)
```
enable
configure terminal

! Po1 - 4 Gbps entre os núcleos (4 x 1 Gbps, LACP)
interface range GigabitEthernet5/1, GigabitEthernet6/1, GigabitEthernet7/1, GigabitEthernet8/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 channel-group 1 mode active
exit

! Po2 - 2 Gbps para a distribuição (2 x 1 Gbps, LACP)
interface range GigabitEthernet1/1, GigabitEthernet2/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 channel-group 2 mode active
exit

! Interfaces lógicas como trunk
interface Port-channel1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface Port-channel2
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit

end
copy running-config startup-config
```

### 6.2 Switches de distribuição (SW-DIST-01 e SW-DIST-02)
```
enable
configure terminal

! Po2 - 2 Gbps para o núcleo (2 x 1 Gbps, LACP)
interface range GigabitEthernet1/1, GigabitEthernet2/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 channel-group 2 mode active
exit

interface Port-channel2
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit

! Trunks para o acesso (mantidos da Avaliação 07)
interface GigabitEthernet5/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet6/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit

end
copy running-config startup-config
```

> Se o Packet Tracer não aceitar `interface range` com vírgulas no Switch-PT, configure cada interface separadamente com os mesmos três comandos.

### 6.3 Switches de acesso (SW-EDGE-01 a 04): mantidos das avaliações anteriores
```
enable
configure terminal
vlan 10
 name Alunos
vlan 20
 name Visitantes
exit
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
end
copy running-config startup-config
```

### 6.4 Validação
```
show etherchannel summary
show interfaces trunk
show interfaces port-channel 1
```
No PC1:
```
ping 192.168.1.7
tracert 192.168.1.7
```

O `running-config` completo de cada equipamento está na pasta [`configs/`](configs).

## 7. Evidências

### 7.1 `show etherchannel summary` no SW-CORE-01
* **Po1 (SU)**, LACP, com Gig5/1, Gig6/1, Gig7/1 e Gig8/1 em **(P)**: agregação de **4 Gbps** com o SW-CORE-02.
* **Po2 (SU)**, LACP, com Gig1/1 e Gig2/1 em **(P)**: agregação de **2 Gbps** com o SW-DIST-01.

(S = Layer2, U = em uso, P = porta incluída no port-channel)

![show etherchannel summary](evidencias/show-etherchannel-summary-sw-core-01.jpg)

### 7.2 `show interfaces trunk` no SW-CORE-01
Os trunks agora são as interfaces lógicas **Po1** e **Po2** (802.1q, VLANs 10,20), ambas em *forwarding*. Com a agregação, o STP não bloqueia mais os enlaces paralelos.

![show interfaces trunk](evidencias/show-interfaces-trunk-sw-core-01.jpg)

### 7.3 Teste de ponta a ponta: PC1 → PC4
Origem no SW-EDGE-01 e destino no SW-EDGE-04. O caminho passa por SW-DIST-01 → **Po2** → SW-CORE-01 → **Po1** → SW-CORE-02 → **Po2** → SW-DIST-02 → SW-EDGE-04. O `ping` tem 0% de perda e o `tracert` alcança o destino em 1 salto, porque toda a comunicação é de camada 2 dentro da VLAN 10.

![ping e tracert](evidencias/ping-tracert-pc1-pc4.jpg)

## 8. Conclusão
Foram criados os EtherChannels LACP **Po1** (4 Gbps, entre os núcleos) e **Po2** (2 Gbps, entre cada núcleo e sua distribuição), configurados como trunk 802.1Q para as VLANs 10 e 20. O `show etherchannel summary` confirma todos os membros agregados. Os testes de ping e tracert validam a comunicação completa entre ramos opostos da rede.
