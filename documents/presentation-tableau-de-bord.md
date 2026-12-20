Dossier de présentation du système

# Le tableau de bord du Bernick

Mission Nerrivik : une expédition scientifique en Atlantique Nord. Le système que vous allez analyser et modéliser pendant la séquence SysML / UML.

BTS CIEL option A · 1re annéeAnalyse et modélisation SysML / UMLSystème fil rouge des exercices

![](img/presentation-tableau-de-bord_svg01.png)

1 · Le contexte

## La mission Nerrivik

Nerrivik est une expédition océanographique et pédagogique d'un an en Atlantique Nord, jusqu'au Groenland. Elle est menée par cinq jeunes Toulonnais à bord du **Bernick**, un ketch en acier de 13 m.

### Naviguer en sécurité

Loin des côtes, souvent la nuit, parfois près des glaces : l'équipage doit connaître à tout moment sa position, sa vitesse, le vent et la profondeur.

### Faire de la science

La mission étudie notamment la pollution plastique : mesures de l'eau de mer et prélèvements de microplastiques avec un filet.

### Gérer l'énergie

Tout fonctionne sur les batteries 12 V du bord : il faut surveiller leur charge pour ne pas tomber en panne en mer.

### Partager avec la terre

L'association, les familles et des classes partenaires suivent l'expédition grâce à un rapport envoyé chaque jour.

![](img/presentation-tableau-de-bord_svg02.png)

Le trajet de principe : départ de Toulon, traversée de l'Atlantique Nord, cap vers le Groenland.

Le tableau de bord du Bernick · Mission Nerrivik · BTS CIEL 1re année2

2 · Le besoin

## Pourquoi un tableau de bord ?

Sans tableau de bord, les informations du bord sont éparpillées : chaque instrument a son petit afficheur, les mesures scientifiques sont notées à la main et rien ne part à terre automatiquement.

| Problème à bord                                | Conséquence                                               | Ce que doit apporter le tableau de bord                                          |
|------------------------------------------------|-----------------------------------------------------------|----------------------------------------------------------------------------------|
| Données de navigation sur plusieurs afficheurs | Le skipper doit regarder partout, surtout de nuit         | Réunir position, cap, vitesse, vent et profondeur sur un seul écran              |
| Batteries surveillées « au jugé »              | Risque de panne d'électricité en mer                      | Afficher tension, courant et charge, alerter quand la batterie est faible        |
| Mesures scientifiques notées à la main         | Oublis, erreurs de recopie, pertes                        | Enregistrer automatiquement les mesures de la sonde et les fiches de prélèvement |
| Dangers repérés trop tard                      | Échouage, dérive au mouillage                             | Déclencher des alarmes : haut-fond, batterie faible, dérive au mouillage         |
| Une seule personne voit les données            | L'équipage en cabine ou sur le pont n'a pas l'information | Afficher aussi les données sur les tablettes de l'équipage, en Wi-Fi             |
| La terre n'a pas de nouvelles                  | L'association et les classes ne suivent pas la mission    | Envoyer chaque jour un rapport à terre par satellite                             |

Ces besoins sont le point de départ du diagramme des exigences et des cas d'utilisation que vous allez construire.

Le tableau de bord du Bernick · Mission Nerrivik · BTS CIEL 1re année3

3 · À bord

## Où se trouvent les équipements ?

![](img/presentation-tableau-de-bord_svg03.png)

1.  1**Anémomètre** en tête de grand mât : force et direction du vent
2.  2**Antenne GPS** sur le portique arrière : position
3.  3**Antenne satellite Iridium** : liaison avec la terre
4.  4**Antenne Wi-Fi** : réseau du bord
5.  5**Table à cartes** : écran tactile et unité centrale du tableau de bord
6.  6**Batteries 12 V** et leur moniteur, au fond du bateau
7.  7**Sondeur et loch** sous la coque : profondeur et vitesse
8.  8**Sonde océanographique**, mise à l'eau pour mesurer température et salinité
9.  9**Module Manta** sur le portique : aide au prélèvement de microplastiques

En orange : capteurs et antennes. En bleu : électronique du tableau de bord et modules scientifiques.

Le tableau de bord du Bernick · Mission Nerrivik · BTS CIEL 1re année4

4 · L'interface

## Ce que montre l'écran

![](img/presentation-tableau-de-bord_svg04.png)

Maquette de principe, valeurs d'exemple.

### Barre du haut

Heure, état du GPS et heure du prochain envoi du rapport par satellite.

### Tuiles de données

Une valeur par tuile, en gros caractères lisibles de loin : vitesse, cap, vent, profondeur, batteries, température et salinité de l'eau, position.

### Bandeau d'alarme

Rouge, accompagné du buzzer. L'équipage l'acquitte d'un appui sur l'écran.

### Onglets

Navigation, Énergie, Science (mesures et fiches de prélèvement), Alarmes, Rapport. Les tablettes affichent les mêmes pages dans leur navigateur.

Le tableau de bord du Bernick · Mission Nerrivik · BTS CIEL 1re année5

5 · Le matériel

## Synoptique du tableau de bord

Le Raspberry Pi reçoit les données des capteurs, les enregistre, les affiche et les transmet. Flèches bleues et vertes : données. Flèches orange : énergie.

![](img/presentation-tableau-de-bord_svg05.png)

Le tableau de bord du Bernick · Mission Nerrivik · BTS CIEL 1re année6

6 · Les liaisons

## Comment les éléments communiquent

| Liaison                        | Entre                                    | Nature             | Ce qui circule                                                                   |
|--------------------------------|------------------------------------------|--------------------|----------------------------------------------------------------------------------|
| Bus NMEA 2000 + passerelle USB | Instruments de navigation → Raspberry Pi | Données            | Position, cap, vitesse, vent, profondeur (norme des instruments de marine)       |
| Série RS-485                   | Sonde océanographique → Raspberry Pi     | Données            | Température et salinité de l'eau                                                 |
| VE.Direct                      | Moniteur de batteries → Raspberry Pi     | Données            | Tension, courant, état de charge                                                 |
| HDMI + USB                     | Raspberry Pi ↔ écran tactile             | Données            | Image vers l'écran, appuis du doigt vers le Raspberry Pi                         |
| GPIO                           | Raspberry Pi → buzzer                    | Données (commande) | Ordre de sonner en cas d'alarme                                                  |
| Ethernet puis Wi-Fi            | Raspberry Pi ↔ tablettes, module Manta   | Données            | Pages du tableau de bord, fiches de prélèvement, position demandée par le module |
| Série USB + satellite Iridium  | Raspberry Pi → serveur à terre           | Données            | Rapport quotidien (messages courts)                                              |
| 12 V puis 5 V                  | Batteries → convertisseur → Raspberry Pi | Énergie            | Alimentation électrique                                                          |

Le tableau de bord du Bernick · Mission Nerrivik · BTS CIEL 1re année7

6 · Les liaisons (suite)

## Du bateau jusqu'aux classes partenaires

À bord, tout passe par le réseau Wi-Fi local, gratuit et rapide. Pour joindre la terre, il n'y a que le satellite : une fois par jour, le tableau de bord envoie un rapport court au serveur de l'association, qui le publie sur le site web de la mission.

![](img/presentation-tableau-de-bord_svg06.png)

### Réseau du bord

Tablettes et module Manta se connectent au point d'accès Wi-Fi du tableau de bord.

### Liaison satellite

Le modem Iridium est le seul passage vers la terre : lent et payant, il n'envoie que l'essentiel.

### À terre

Le serveur reçoit le rapport, le range dans sa base et le publie : les classes le consultent avec un navigateur.

Le tableau de bord du Bernick · Mission Nerrivik · BTS CIEL 1re année8

7 · Les personnes

## Qui utilise le tableau de bord ?

Certains utilisent le système directement à bord, d'autres en reçoivent les informations à terre. L'environnement marin, lui, impose des contraintes.

![](img/presentation-tableau-de-bord_svg07.png)

### Le skipper

Responsable de la navigation. Consulte les données, reçoit et acquitte les alarmes, surtout pendant les quarts.

![](img/presentation-tableau-de-bord_svg08.png)

### L'équipage

Suit la navigation et l'énergie depuis l'écran ou une tablette, n'importe où dans le bateau.

![](img/presentation-tableau-de-bord_svg09.png)

### Le coordinateur scientifique

Lance les mesures et les prélèvements, consulte et vérifie les fiches enregistrées.

![](img/presentation-tableau-de-bord_svg10.png)

### L'association à terre

Reçoit le rapport quotidien, suit la sécurité de l'expédition et publie les nouvelles.

![](img/presentation-tableau-de-bord_svg11.png)

### Les classes partenaires

Suivent la mission sur le site web et travaillent sur les données publiées.

![](img/presentation-tableau-de-bord_svg12.png)

### La mer et la météo

Ne « utilisent » pas le système mais agissent sur lui : embruns, humidité, mouvements, froid.

Le tableau de bord du Bernick · Mission Nerrivik · BTS CIEL 1re année9

8 · En fonctionnement

## Une journée à bord avec le tableau de bord

Le tableau de bord fonctionne en continu, 24 h sur 24. Voici un exemple de journée.

![](img/presentation-tableau-de-bord_svg13.png)

Le tableau de bord du Bernick · Mission Nerrivik · BTS CIEL 1re année10

9 · Les contraintes

## Ce que le système doit supporter

### Énergie limitée

Tout est alimenté par les batteries 12 V du bord, qui ne se rechargent pas à volonté en mer. Le tableau de bord doit consommer peu.

### Humidité et embruns

L'air marin est humide et salé. Les équipements à l'extérieur doivent être étanches ; ceux de l'intérieur protégés des projections.

### Mouvements et chocs

Le bateau gîte, tangue et tape dans les vagues : fixations solides, connecteurs qui ne se débranchent pas.

### Lisibilité jour et nuit

Écran lisible en plein jour et mode nuit qui n'éblouit pas l'équipage de quart.

### Liaison satellite lente et payante

On n'envoie pas tout à terre : un rapport quotidien court, avec l'essentiel.

### Fiabilité

Pas de réparateur en pleine mer : les données doivent être enregistrées sur le disque même si l'écran ou le Wi-Fi tombe en panne.

Ces contraintes deviennent des exigences non fonctionnelles dans le diagramme des exigences.

Le tableau de bord du Bernick · Mission Nerrivik · BTS CIEL 1re année11

10 · Votre travail

## Ce que vous allez modéliser

À chaque séance, le cours présente un diagramme sur un exemple général ; les exercices l'appliquent au tableau de bord du Bernick, à l'aide de ce dossier.

| Séance | Diagramme ou document                  | Question à laquelle il répond                                     | Pages utiles de ce dossier        |
|--------|----------------------------------------|-------------------------------------------------------------------|-----------------------------------|
| 3      | Diagramme de contexte                  | Avec qui et avec quoi le tableau de bord échange-t-il ?           | Les personnes, les liaisons       |
| 4      | Diagramme des exigences                | Que doit faire le système, et avec quelles contraintes ?          | Le besoin, les contraintes        |
| 5 et 6 | Cas d'utilisation et descriptions      | Quels services rend-il à chaque utilisateur, et comment ?         | Les personnes, une journée à bord |
| 7      | BDD et IBD                             | De quelles parties est-il fait, et que circule-t-il entre elles ? | Synoptique, liaisons              |
| 8      | Diagramme de déploiement               | Sur quel matériel tourne chaque logiciel ?                        | Synoptique, du bateau aux classes |
| 9 à 11 | Document d'analyse, présentation, oral | Comment expliquer l'analyse à quelqu'un d'autre ?                 | Tout le dossier                   |

### Conseil

Gardez ce dossier avec vous à chaque séance. Quand un exercice demande « qui », « quoi » ou « par quel lien », la réponse est dans ces pages.

Le tableau de bord du Bernick · Mission Nerrivik · BTS CIEL 1re année12
