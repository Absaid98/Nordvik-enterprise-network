# Nordvik Oy: enterprise-verkko (Packet Tracer)

Fiktiivisen yrityksen verkko, joka rakennetaan Cisco Packet Tracerilla vaiheittain.
Projekti kattaa CCNA-kurssien aiheet: VLANit, trunkit, STP, reititys, palvelut, turvallisuus ja langaton verkko.

## Toimipisteet
- **PK**: pääkonttori (osastot ja palvelinhuone)
- **TP1**: toimipiste 1 (myynti ja asiakaspalvelu)
- **TP2**: toimipiste 2 (kehitys ja vierasverkko)

## VLANit
| VLAN | Nimi | Käyttö |
|---|---|---|
| 10 | HALLINTO | toimisto, johto |
| 20 | MYYNTI | myynti |
| 30 | KEHITYS | kehitystiimi |
| 40 | PALVELIN | palvelimet |
| 50 | VIERAS | vierasverkko, eristetty |
| 60 | PUHELIN | VoIP |
| 99 | HALLINTA | laitteiden hallinta |

IP-osoitteet: `10.<toimipiste>.<VLAN>.0/24` (PK=1, TP1=2, TP2=3). WAN-linkit: `172.16.x.0/30`.

## Vaiheet
- [ ] Vaihe 1: yksi switch, VLANit ja router-on-a-stick
- [ ] Vaihe 2: useita toimipisteitä, trunkit, STP, EtherChannel, OSPF
- [ ] Vaihe 3: DHCP, DNS, NAT, NTP, syslog, SSH
- [ ] Vaihe 4: port security, ACL:t, DHCP snooping, DAI
- [ ] Vaihe 5: langaton verkko ja vierasverkon eristys

Tila: `docs/STATUS.md`
