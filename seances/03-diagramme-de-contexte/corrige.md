# Séance 3 — Diagramme de contexte : corrigé

Corrigé des exercices de la [séance 3](cours.html).

### Exercice 3.1

| Élément | Contact direct ? | Nature |
| --- | --- | --- |
| Chef de bord, équipier de quart, coordinateur scientifique | Oui | Acteurs humains |
| Instruments NMEA 2000, sonde océanographique, moniteur de batteries | Oui | Systèmes externes (capteurs) |
| Réseau satellite Iridium | Oui | Système externe |
| Air humide et salé (milieu marin) | Oui | Environnement |
| Serveur de l'association | Non : il passe par le réseau Iridium | — |
| Classes partenaires, sponsors | Non : ils consultent le site web du serveur | — |
| Filet manta | Non : ses données sont saisies par le coordinateur | — |

### Exercice 3.2

![Le tableau de bord touche 3 acteurs, 4 systèmes externes et le milieu (corrigé : diagramme de contexte du tableau de bord du Bernick)](img/s03_2.png)

Au centre : `«system» Tableau de bord du Bernick`. Autour, 8 éléments reliés par un trait plein sans flèche :

| Élément | Notation | Nom de l'association |
| --- | --- | --- |
| Équipier de quart | Bonhomme | consulte navigation et énergie, acquitte les alarmes |
| Chef de bord | Bonhomme | règle les seuils, valide le rapport |
| Coordinateur scientifique | Bonhomme | saisit les prélèvements, exporte les mesures |
| Instruments NMEA 2000 | «external» | fournissent position, cap, vitesse, vent, profondeur |
| Sonde océanographique | «external» | fournit température et salinité |
| Moniteur de batteries | «external» | fournit tension, courant, charge |
| Réseau Iridium | «external» | achemine le rapport quotidien |
| Milieu marin | «external» | humidité, sel, roulis, froid |

Conseil de mise en page : acteurs humains à gauche, capteurs à droite, réseau en haut, environnement en bas.

Barème indicatif (si l'on note) : 8 éléments justes 4 pts, notation 2 pts, associations nommées 2 pts, aucun intrus 2 pts.

### Exercice 3.3

| Erreur | Correction |
| --- | --- |
| 1. Flèches | Traits pleins sans flèche : une association n'a pas de sens. |
| 2. Raspberry Pi | C'est un composant interne : il n'a rien à faire dans le contexte (boîte noire). Il apparaîtra dans le BDD. |
| 3. Classes partenaires | Pas de contact direct : elles passent par le site web. Les retirer. |
| 4. « Pierre » | Un acteur est un rôle : « Chef de bord » ou « Équipier de quart ». |
| 5. Trait sans nom | Nommer l'échange : « achemine le rapport quotidien ». |
