---
title: "Le routage - Concepts fondamentaux et routage statique - Solution"
description: "Solution du challenge de configuration du routage statique."
show_toc: true
parent: "Le routage - Concepts fondamentaux et routage statique"
---

## ✨ Configuration des adresses IPv4 sur `PC0` et `Server0`

![](images/solution-adressage-pc0.png)

![](images/solution-adressage-server0.png)

## ✨ Configuration des adresses IPv4 sur les interfaces des routeurs

Configuration des adresses IPv4 sur les interfaces du routeur R1 :

```text
Router> en
Router# conf t
Router(config)# hostname R1
R1(config)# interface G0/1
R1(config-if)# ip address 192.168.1.254 255.255.255.0
R1(config-if)# no sh
R1(config-if)# exit
R1(config)# interface G0/0
R1(config-if)# ip address 192.168.2.253 255.255.255.0
R1(config-if)# no sh
R1(config)# do wr
Building configuration...
[OK]
```

Configuration des adresses IPv4 sur les interfaces du routeur R2 :

```text
Router> en
Router# conf t
Router(config)# hostname R2
R2(config)# interface G0/0
R2(config-if)# ip address 192.168.2.254 255.255.255.0
R2(config-if)# no sh
R2(config-if)# exit
R2(config)# interface G0/1
R2(config-if)# ip address 192.168.3.253 255.255.255.0
R2(config-if)# no sh
R2(config-if)# exit
R2(config)# do wr
Building configuration...
[OK]
```

Configuration des adresses IPv4 sur les interfaces du routeur R3 :

```text
Router> en
Router# conf t
Router(config)# hostname R3
R3(config)# interface G0/2
R3(config-if)# ip address 192.168.3.254 255.255.255.0
R3(config-if)# no sh
R3(config-if)# exit
R3(config)# interface G0/0
R3(config-if)# ip address 192.168.4.254 255.255.255.0
R3(config-if)# no sh
R3(config-if)# exit
R3(config)# do wr
Building configuration...
[OK]
```

## ✨ Configuration des routes statiques

R1 connaît les réseaux directement connectés à partir du moment où on a attribué une adresse IP sur son interface, qu'on les a activées et qu'un signal de porteuse est effectif :

```text
R1# sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/1
L       192.168.1.254/32 is directly connected, GigabitEthernet0/1
     192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.2.0/24 is directly connected, GigabitEthernet0/0
L       192.168.2.253/32 is directly connected, GigabitEthernet0/0
```

Il lui manque les enregistrements sur la façon de joindre les réseaux `RESEAU C` et `RESEAU D`.

Le choix du type de routage statique le plus pertinent est le **Routage statique par défaut**, car pour joindre ces 2 réseaux (et tous les autres réseaux de la planète, potentiellement...), le paquet devra forcément passer par l'interface `G0/0` de `R2` (adresse IP du tronçon suivant).  
Déclarer 2 routes statiques standard est aussi valable et fonctionnera, mais paraît moins judicieux dans notre cas.

Cette logique s'applique aussi à `R3` pour joindre les réseaux `RESEAU A` et `RESEAU B`.

Les commandes sont celles-ci :

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 192.168.2.254
R1(config)# do wr
Building configuration...
[OK]
```

Et pour R3 :

```text
R3(config)# ip route 0.0.0.0 0.0.0.0 192.168.3.253
R3(config)# do wr
Building configuration...
[OK]
```

En ce qui concerne `R2`, au même titre que les autres routeurs, il ne dispose que des enregistrements sur ses réseaux directement connectés dans sa table de routage (`RESEAU B` et `RESEAU C`) :

```text
R2# sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.2.0/24 is directly connected, GigabitEthernet0/0
L       192.168.2.254/32 is directly connected, GigabitEthernet0/0
     192.168.3.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.3.0/24 is directly connected, GigabitEthernet0/1
L       192.168.3.253/32 is directly connected, GigabitEthernet0/1
```

Pour que la maquette soit pleinement opérationnelle, il faut lui indiquer comment joindre les réseaux `RESEAU A` et `RESEAU D`.  
On utilisera alors le type de routage **Routage statique standard** :

```text
R2# conf t
R2(config)# ip route 192.168.1.0 255.255.255.0 192.168.2.253
R2(config)# ip route 192.168.4.0 255.255.255.0 192.168.3.254
R2(config)# do wr
Building configuration...
[OK]
```

## ✨ Test de connexion entre le `PC0` et le `Server0`, depuis `PC0`

```text
C:\> ping 192.168.4.1

Pinging 192.168.4.1 with 32 bytes of data:

Request timed out.
Request timed out.
Request timed out.
Reply from 192.168.4.1: bytes=32 time<1ms TTL=125

Ping statistics for 192.168.4.1:
    Packets: Sent = 4, Received = 1, Lost = 3 (75% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

## ✨ Copie des tables de routage des routeurs

### R1

```text
R1# sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is 192.168.2.254 to network 0.0.0.0

     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/1
L       192.168.1.254/32 is directly connected, GigabitEthernet0/1
     192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.2.0/24 is directly connected, GigabitEthernet0/0
L       192.168.2.253/32 is directly connected, GigabitEthernet0/0
S*   0.0.0.0/0 [1/0] via 192.168.2.254
```

### R2

```text
R2# sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

S    192.168.1.0/24 [1/0] via 192.168.2.253
     192.168.2.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.2.0/24 is directly connected, GigabitEthernet0/0
L       192.168.2.254/32 is directly connected, GigabitEthernet0/0
     192.168.3.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.3.0/24 is directly connected, GigabitEthernet0/1
L       192.168.3.253/32 is directly connected, GigabitEthernet0/1
S    192.168.4.0/24 [1/0] via 192.168.3.254
```

### R3

```text
R3# sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is 192.168.3.253 to network 0.0.0.0

     192.168.3.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.3.0/24 is directly connected, GigabitEthernet0/2
L       192.168.3.254/32 is directly connected, GigabitEthernet0/2
     192.168.4.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.4.0/24 is directly connected, GigabitEthernet0/0
L       192.168.4.254/32 is directly connected, GigabitEthernet0/0
S*   0.0.0.0/0 [1/0] via 192.168.3.253
```
