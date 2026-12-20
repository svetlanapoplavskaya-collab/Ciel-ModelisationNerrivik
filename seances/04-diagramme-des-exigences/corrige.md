# Séance 4 — Diagramme des exigences : corrigé

Corrigé des exercices de la [séance 4](cours.html).

### Exercice 4.1

- (a) « Le tableau de bord doit rafraîchir les données de navigation au moins une fois par seconde. »
- (b) « Le tableau de bord doit consommer moins de 10 W en fonctionnement normal. »
- (c) Ce n'est pas une exigence : c'est une solution technique. Le besoin réel peut être : « Le tableau de bord doit pouvoir être réparé à bord avec des pièces disponibles dans les escales. »
- (d) Deux idées dans une phrase, dont une floue. Séparer : « Le tableau de bord doit afficher la profondeur. » et « Un équipier doit pouvoir acquitter une alarme en un seul appui. »

### Exercice 4.2

| N° | Type | Catégorie |
| --- | --- | --- |
| 1 | F | — |
| 2 | NF | Énergie |
| 3 | F | — |
| 4 | NF | Environnement |
| 5 | NF | Sécurité |
| 6 | F | — |

### Exercice 4.3

![REQ-00 se décompose en 6 exigences F et 6 exigences NF (corrigé : diagramme des exigences du tableau de bord)](img/s04_2.png)

| Id | Texte (« Le tableau de bord doit… ») | Type |
| --- | --- | --- |
| REQ-00 | centraliser, afficher, enregistrer et transmettre les données du bord et de la mission | Globale |
| REQ-01 | afficher la position, le cap, la vitesse, le vent et la profondeur | F |
| REQ-02 | afficher la tension, le courant et la charge des batteries | F |
| REQ-03 | enregistrer toutes les mesures avec leur date et leur heure | F |
| REQ-04 | enregistrer les fiches de prélèvement de microplastiques | F |
| REQ-05 | déclencher une alarme sonore et visuelle en cas de haut-fond, de batterie faible ou de dérive au mouillage | F |
| REQ-06 | envoyer chaque jour un rapport à terre par satellite | F |
| REQ-07 | rafraîchir les données de navigation au moins 1 fois par seconde | NF performance |
| REQ-08 | consommer moins de 10 W | NF énergie |
| REQ-09 | fonctionner de −10 °C à +50 °C avec 95 % d'humidité | NF environnement |
| REQ-10 | produire un rapport quotidien de moins de 2 ko | NF coût de transmission |
| REQ-11 | protéger les réglages par un mot de passe | NF sécurité |
| REQ-12 | conserver 12 mois de données | NF capacité |

Relations attendues :

- contenance : REQ-01 à REQ-12 reliées à REQ-00, ⊕ côté REQ-00 ;
- REQ-07 «deriveReqt» vers REQ-01 ; REQ-10 «deriveReqt» vers REQ-06 ; REQ-12 «deriveReqt» vers REQ-03.

Astuce de mise en page : REQ-00 en haut, les F sur une ligne, les NF sur la ligne du dessous, chaque exigence dérivée sous sa source.

### Exercice 4.4

| Paire | Flèche | Mot-clé |
| --- | --- | --- |
| (a) | REQ-07 → REQ-01 | «deriveReqt» |
| (b) | Modem Iridium → REQ-06 | «satisfy» |
| (c) | Saisir un prélèvement → REQ-04 | «refine» |
| (d) | Test de consommation → REQ-08 | «verify» |

Toutes les flèches sont en pointillés, tête ouverte, et pointent vers l'exigence de référence.
