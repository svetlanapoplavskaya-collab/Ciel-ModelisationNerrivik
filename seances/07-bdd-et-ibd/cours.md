# Séance 7 — Diagrammes de blocs BDD et IBD


## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait décomposer un système en blocs (BDD) avec compositions, multiplicités et valeurs, puis dessiner les connexions internes (IBD) avec ports et flux typés.

**Prérequis** : contexte et exigences. **Matériel** : tableau, fiche d’exercices élève imprimée, crayons de 3 couleurs (énergie, donnée, matière).

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–10 min | Cours 1 | Le BDD : bloc, composition, multiplicités, valeurs ; exemple de la station météo |
| 10–18 min | Cours 2 | L'IBD : parts, ports, flux ; cohérence BDD / IBD ; erreurs fréquentes |
| 18–30 min | Exercice 7.1 | BDD du tableau de bord sur la fiche élève |
| 30–42 min | Exercice 7.2 | IBD du tableau de bord (3 couleurs de flux) |
| 42–47 min | Exercice 7.3 | Questions de lecture |
| 47–60 min | Correction | Au tableau, BDD puis IBD |

## Cours

### 1. Le BDD : de quoi le système est-il fait ?

Le **diagramme de définition de blocs** (bdd) décompose le système en **blocs**. Un bloc est un élément de structure : une carte, un capteur, un logiciel, une batterie.

| Élément | Notation | Signification |
| --- | --- | --- |
| Bloc | Rectangle «block», nom en gras | Un composant du système |
| Compartiment values | Sous le nom : `nom : unité = valeur` | Une propriété chiffrée |
| Composition | Trait plein, **losange plein côté tout** | La partie appartient au tout et n'existe pas sans lui |
| Multiplicité | Nombre côté partie : 1, 2, 0..1, \* | Combien de parties |
| Généralisation | Trait plein, **triangle creux vers le parent** | Le bloc enfant est une sorte de bloc parent |
| Agrégation (rare) | Losange vide côté ensemble | La partie peut exister seule |

![La station météo est composée de 5 blocs (BDD d'une station météo connectée)](img/s07_1.png)

Lire le BDD : la station contient 1 microcontrôleur, 2 capteurs, 1 module radio, 1 batterie de 2 Ah et 1 panneau solaire. Un capteur est soit un thermomètre, soit un anémomètre.

### 2. L'IBD : comment les parties sont-elles reliées ?

Le **diagramme de blocs internes** (ibd) montre l'intérieur d'un bloc du BDD.

| Élément | Notation | Signification |
| --- | --- | --- |
| Cadre | « ibd \[block\] Nom » | Le bloc dont on montre l'intérieur |
| Part | Rectangle « :NomDuBloc » | Un bloc du BDD utilisé ici |
| Port | Petit carré sur le bord | Point d'entrée ou de sortie |
| Connecteur | Trait entre deux ports | Une liaison (câble, bus, liaison radio) |
| Flux | Flèche pleine dans le sens de l'échange, avec sa nature | **E** énergie, **D** donnée, **M** matière |

![Chaque flux va d'un port à un autre, dans le sens de l'échange (IBD de la même station météo)](img/s07_2.png)

Lire l'IBD : la lumière entre par le panneau, qui charge la batterie ; la batterie alimente le microcontrôleur ; les capteurs mesurent l'air et envoient leurs mesures ; le microcontrôleur les transmet au module radio, qui les envoie par LoRa.

### 3. Cohérence BDD ↔ IBD

- Chaque part de l'IBD correspond à un bloc composé dans le BDD, avec la même multiplicité (:Capteur \[2\]).
- Les éléments extérieurs (soleil, air) n'apparaissent pas comme parts : ils arrivent par les ports du cadre.

### 4. Erreurs fréquentes

- Losange du côté de la partie, ou losange vide à la place du plein.
- Mettre dans le BDD un élément extérieur au système.
- Un flux sans flèche ou sans nature.
- Relier deux parts sans passer par des ports.

### À retenir

BDD = de quoi c'est fait (losange plein côté tout, multiplicités, valeurs avec unité) ; IBD = comment c'est relié (ports, connecteurs, flux E / D / M fléchés).


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d’exercices élève imprimée, en binôme, avec trois couleurs pour les flux.

**Exercice 7.1 — BDD du tableau de bord (15 min)** Le tableau de bord du Bernick comprend : une unité centrale (Raspberry Pi 5), une passerelle NMEA 2000-USB, un adaptateur RS-485 pour la sonde, un câble VE.Direct pour le moniteur de batteries, un écran tactile 10 pouces, un point d'accès Wi-Fi, un modem satellite Iridium et son antenne, un convertisseur 12 V → 5 V, un buzzer et un disque SSD. Compléter le BDD préparé avec les compositions, les multiplicités et une valeur par bloc.

**Exercice 7.2 — IBD du tableau de bord (14 min)** Compléter l'IBD préparé de TableauDeBord (ports et parties déjà placés) en traçant les flux. Les ports du cadre sont : bus NMEA 2000, sonde, moniteur de batteries, 12 V du bord, antenne Wi-Fi, antenne satellite. Pour chaque flux, indiquer la nature (E, D ou M) et le support (USB, HDMI, série, GPIO, Ethernet, 5 V, 12 V).

**Exercice 7.3 — Lire un BDD et un IBD (5 min)** À partir des deux diagrammes de la station météo du cours, dire si chaque phrase est vraie ou fausse.

1. La station contient deux capteurs.
2. Le panneau solaire peut exister sans la station.
3. Un anémomètre est une sorte de capteur.
4. La batterie envoie des données au microcontrôleur.
5. L'air extérieur est une partie de la station.
6. Les mesures partent par le module radio.
