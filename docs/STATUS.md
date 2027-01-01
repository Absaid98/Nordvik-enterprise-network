Vaihe 1: PK-toimipisteen runko (Valmis)

PK-toimipisteeseen rakennettiin ensimmäinen kytkin ja reititin. Kytkimeen luotiin VLANit 10 HALLINTO, 20 MYYNTI ja 40 PALVELIN, ja portit asetettiin access-tilaan. Kytkimen ja reitittimen välinen trunk kuljettaa VLANit 10, 20 ja 40 802.1Q-tunnisteilla. Reitittimeen tehtiin alikäyttöliittymät Gi0/0.10, .20 ja .40 gateway-osoitteineen. Toimipisteen päätteet ja palvelin tavoittavat toisensa VLANien yli reitittimen kautta.

VAIHE 2: useampi toimipiste    (Valmis)

Toimipisteet TP1 ja TP2 lisättiin PK-toimipisteen rinnalle. Jokaisella toimipisteellä on oma kytkin ja reititin, ja ne yhdistetään PK-reitittimeen WAN-linkeillä omilla /30-aliverkoillaan. TP1:n myyntiverkko (VLAN 20, 10.2.20.0/24) ja TP2:n kehitysverkko (VLAN 30, 10.3.30.0/24) on kytketty trunkilla omaan reitittimeensä. Reitityksessä käytetään OSPF-protokollaa area 0:ssa, ja kaikki reitittimet muodostavat naapuruudet. TP1:n päätteet tavoittavat PK:n palvelimen, ja TP2:n päätteet tavoittavat sekä PK:n palvelimen että oman reitittimensä. EtherChannel kytkinten välille on vielä tekemättä, koska se vaatii toisen kytkimen toimipisteeseen.

VAIHE 3: seuraava (DHCP, DNS, NAT, NTP, syslog, SSH)
