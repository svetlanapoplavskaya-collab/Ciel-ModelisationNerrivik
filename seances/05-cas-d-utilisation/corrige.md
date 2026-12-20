# Séance 5 — Diagramme des cas d'utilisation : corrigé

Corrigé des exercices de la [séance 5](cours.html).

### Exercice 5.1

| Proposition | Classement | Pourquoi |
| --- | --- | --- |
| (a) Consulter les données de navigation | Cas d'utilisation | L'équipier obtient un résultat (il voit sa position) |
| (b) Convertir les trames NMEA | Fonction technique | Traitement interne, aucun acteur ne le demande |
| (c) Acquitter une alarme | Cas d'utilisation | Action de l'équipier, résultat visible |
| (d) Écrire dans la base de données | Fonction technique | Moyen interne de réaliser un service |
| (e) Saisir un prélèvement | Cas d'utilisation | Service rendu au coordinateur |
| (f) Allumer l'écran | Fonction technique | Action matérielle, pas un service |
| (g) Envoyer le rapport quotidien | Cas d'utilisation | Service rendu au chef de bord, acteur secondaire Iridium |

### Exercice 5.2

| N° | Relation | Flèche |
| --- | --- | --- |
| 1 | «include» | Saisir un prélèvement → S'authentifier |
| 2 | «extend» | Exporter en CSV → Consulter l'historique (condition : demande d'export) |
| 3 | «include» | Configurer les seuils → S'authentifier |
| 4 | «extend» | Ajouter un commentaire → Envoyer le rapport (condition : besoin d'un commentaire) |

Indice pour les étudiants : « toujours » → include ; « peut, si… » → extend.

### Exercice 5.3

![Trois membres d'équipage utilisent 10 services du tableau de bord (corrigé : diagramme des cas d'utilisation du tableau de bord)](img/s05_2.png)

| Cas d'utilisation | Acteur principal | Acteur secondaire | Relation |
| --- | --- | --- | --- |
| UC1 Consulter les données de navigation | Équipier de quart | Instruments NMEA 2000 | — |
| UC2 Surveiller l'énergie | Équipier de quart | Moniteur de batteries | — |
| UC3 Acquitter une alarme | Équipier de quart | — | — |
| UC4 Activer la surveillance de mouillage | Équipier de quart | Instruments NMEA 2000 | — |
| UC5 Saisir un prélèvement | Coordinateur scientifique | Instruments NMEA 2000 | «include» UC9 |
| UC6 Consulter l'historique | Coordinateur scientifique | — | étendu par UC7 |
| UC7 Exporter les données en CSV | — | — | «extend» vers UC6 |
| UC8 Configurer les seuils d'alarme | Chef de bord | — | «include» UC9 |
| UC9 S'authentifier | — | — | inclus par UC5 et UC8 |
| UC10 Envoyer le rapport quotidien | Chef de bord | Réseau Iridium | — |

- Généralisation : Chef de bord → Équipier de quart (triangle creux vers l'équipier). Le chef de bord n'a donc pas besoin d'être relié à UC1 à UC4.
- Mise en page conseillée : acteurs humains à gauche, capteurs et Iridium à droite, UC9 au centre pour limiter les croisements.
- Points de vigilance à la correction : aucune flèche sur les associations ; tous les acteurs du contexte sont présents (sauf le milieu marin, qui n'est pas un acteur).
