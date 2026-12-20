# Séance 8 — Diagramme de déploiement : corrigé

Corrigé des exercices de la [séance 8](cours.html).

### Exercice 8.1

- **«device»** : Raspberry Pi 5, tablette, modem Iridium.
- **«executionEnvironment»** : Raspberry Pi OS, Android, PostgreSQL (serveur de base de données).
- **«artifact»** : journal.db, serveur\_web, site\_web, api\_reception.

### Exercice 8.2

1. Wi-Fi / HTTP. 2. Série USB. 3. Iridium SBD (puis HTTPS jusqu'au serveur). 4. HTTPS (Internet).

### Exercice 8.3

![Le rapport passe du Raspberry Pi au serveur à terre par le satellite (corrigé : diagramme de déploiement du tableau de bord)](img/s08_2.png)

| Nœud | Environnement | Artefacts | Liens |
| --- | --- | --- | --- |
| «device» Raspberry Pi 5 | Raspberry Pi OS (Linux) | acquisition, journal.db, serveur\_web, transmission | Tablette : Wi-Fi / HTTP ; modem : série USB |
| «device» Tablette | Android | navigateur | Raspberry Pi : Wi-Fi / HTTP |
| «device» Modem Iridium | — | firmware | Raspberry Pi : série ; serveur : Iridium SBD |
| «device» Serveur à terre | Linux | api\_reception, PostgreSQL, site\_web | Modem : Iridium SBD ; PC : HTTPS |
| «device» PC de la classe | — | navigateur | Serveur : HTTPS |

Points de vigilance : la tablette et le PC de la classe ne sont **jamais** reliés directement au modem ; le serveur web tourne sur le Raspberry Pi, pas sur la tablette ; chaque lien porte un protocole.
