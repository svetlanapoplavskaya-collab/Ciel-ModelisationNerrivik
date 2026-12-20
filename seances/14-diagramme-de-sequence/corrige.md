# Séance 14 — Diagramme de séquence : corrigé

Corrigé des exercices de la [séance 14](cours.html).

### Exercice 14.1

- **Synchrone** : profondeur(4,2 m) (instruments vers tableau de bord), acquitter() (équipier vers tableau de bord).
- **À soi-même** : comparer au seuil (5 m), couper le son et bandeau orange, noter l'alarme au journal.
- **Retour** : retirer le bandeau (cause disparue).

### Exercice 14.2

1. loop. 2. opt. 3. alt. 4. ref.

### Exercice 14.3

![L'alarme de profondeur se déclenche, puis l'équipier l'acquitte, ou la sirène sonne après 2 min (corrigé : diagramme de séquence du tableau de bord)](img/corrige.png)

| N° | De → vers | Message |
| --- | --- | --- |
| 1 | Instruments → Tableau de bord | profondeur(4,2 m) |
| 2 | Tableau de bord → lui-même | comparer au seuil (5 m) : hors seuil |
| 3 | Tableau de bord → Équipier | afficher le bandeau rouge + son |
| alt [acquittement en moins de 2 min] | Équipier → Tableau de bord | acquitter() ; puis couper le son, bandeau orange ; noter l'alarme et l'heure au journal |
| alt [aucun acquittement en 2 min] | Tableau de bord → lui-même | déclencher la sirène du cockpit ; puis acquitter() par l'équipier |
| fin | Instruments → Tableau de bord, puis retour vers l'équipier | profondeur(7,5 m) ; retirer le bandeau (cause disparue) |

Points de vigilance : le tableau de bord reste une boîte noire ; les deux branches du alt sont séparées par un pointillé ; chaque message correspond à une étape de la fiche UC3.
