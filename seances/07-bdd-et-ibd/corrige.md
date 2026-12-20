# Séance 7 — Diagrammes de blocs BDD et IBD : corrigé

Corrigé des exercices de la [séance 7](cours.html).

### Exercice 7.1

![Le tableau de bord est composé de 11 blocs (multiplicité 1) (corrigé : BDD du tableau de bord)](img/s07_3.png)

`«block» TableauDeBord` composé (losange plein côté TableauDeBord, multiplicité 1) de :

| Bloc | Valeur exemple |
| --- | --- |
| UniteCentrale (Raspberry Pi 5) | conso : W = 5 |
| PasserelleNMEA2000 | debit : kbit/s = 250 |
| AdaptateurRS485 | protocole = Modbus RTU |
| CableVEDirect | debit : bit/s = 19200 |
| EcranTactile | taille : pouce = 10 |
| PointAccesWiFi | norme = 802.11n |
| ModemIridium | message\_max : octet = 340 |
| AntenneIridium | — |
| Convertisseur12V5V | rendement : % = 92 |
| Buzzer | niveau : dB = 85 |
| StockageSSD | capacite : Go = 256 |

Variante acceptée : AntenneIridium composée dans ModemIridium. Les instruments NMEA, la sonde, le moniteur de batteries et les tablettes ne sont **pas** dans le BDD : ils sont extérieurs (voir le contexte).

### Exercice 7.2

![Toutes les données convergent vers l'unité centrale (corrigé : IBD du tableau de bord)](img/s07_4.png)

| De | Vers | Nature | Support |
| --- | --- | --- | --- |
| Port bus NMEA 2000 | PasserelleNMEA2000 | D (navigation) | Bus CAN NMEA 2000 |
| PasserelleNMEA2000 | UniteCentrale | D | USB |
| Port sonde | AdaptateurRS485 → UniteCentrale | D (température, salinité) | RS-485 puis USB |
| Port moniteur | CableVEDirect → UniteCentrale | D (tension, courant) | Série |
| Port 12 V | Convertisseur12V5V | E | 12 V continu |
| Convertisseur12V5V | UniteCentrale, EcranTactile | E | 5 V |
| Port 12 V | ModemIridium, PointAccesWiFi | E | 12 V |
| UniteCentrale | EcranTactile | D (image) | HDMI |
| EcranTactile | UniteCentrale | D (appuis) | USB |
| UniteCentrale | PointAccesWiFi → port antenne Wi-Fi | D | Ethernet puis Wi-Fi |
| UniteCentrale | ModemIridium → port antenne satellite | D (rapport) | Série puis satellite |
| UniteCentrale | Buzzer | D (commande) | GPIO |
| UniteCentrale | StockageSSD | D | USB 3 |

### Exercice 7.3

1. Vrai (multiplicité 2). 2. Faux : composition, la partie n'existe pas sans le tout. 3. Vrai (héritage). 4. Faux : la batterie envoie de l'énergie (E). 5. Faux : l'air arrive par un port du cadre, c'est un flux de matière venu de l'extérieur. 6. Vrai (D : série puis LoRa).
