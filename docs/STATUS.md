VAIHE 1 
Tehty: PK-SW1 luotu ja nimetty. VLANit 10 HALLINTO, 20 MYYNTI ja 40 PALVELIN. Access-portit Fa0/1–Fa0/3. Trunk Gi0/1 (802.1Q, VLANit 10,20,40). PK-R1 (2911) alikäyttöliittymät Gi0/0.10, .20 ja .40 sekä gateway-IP:t. PC-päätteet HALLINTO ja MYYNTI sekä palvelin. Pingit toimivat VLANien välillä.
Konfiguraatiot: PK-SW1 hostname, VLAN-luonti, access-portit, trunk Gi0/1. PK-R1 alikäyttöliittymät encapsulation dot1Q -tunnisteilla.
Seuraava askel: Vaihe 2 eli useampi toimipiste (trunkit, STP, EtherChannel, OSPF). Ennen sitä tallennetaan konfiguraatiot repoon.

VAIHE 2
