# Séance 17 — Diagramme de classes : corrigé

Corrigé des exercices de la [séance 17](cours.html).

### Exercice 17.1

- **Classes** : Alarme, Journal, FichePrelevement.
- **Attributs** : valeur, unite, flacon.
- **Opérations** : acquitter(), enregistrer(), envoyer().

### Exercice 17.2

1. Héritage (SondeRS485 → Capteur). 2. Composition (Journal ◆— Mesure, *). 3. Association « produit », 1 capteur pour * mesures. 4. Dépendance «use». 5. Composition (GestionAlarmes ◆— Alarme, *).

### Exercice 17.3

![Trois capteurs héritent de Capteur ; le journal contient les mesures et les fiches de prélèvement (corrigé : diagramme de classes du tableau de bord)](img/corrige.png)

| Classe | Attributs | Opérations |
| --- | --- | --- |
| *Capteur* (abstraite) | - nom : String | + lireMesure() : Mesure |
| PasserelleNMEA, SondeRS485, MoniteurBatterie | — | + lireMesure() |
| Mesure | - date, - grandeur, - valeur, - unite | + horsSeuil(s : float) : bool |
| Journal | - fichier : String | + enregistrer(m), + exporterCSV(debut, fin) |
| GestionAlarmes | - seuils : Map | + verifier(m), + acquitter(a) |
| Alarme | - type, - heure, - etat | + acquitter() |
| Rapport | - date : Date | + construire(j), + envoyer() |
| FichePrelevement | - numero, - debut, fin, - positionDebut, positionFin, - flacon | + cloturer() |

Relations : héritage des trois capteurs vers Capteur ; Capteur 1 —produit→ * Mesure ; Journal ◆— * Mesure et ◆— * FichePrelevement ; GestionAlarmes ◆— * Alarme ; GestionAlarmes «use» Mesure ; Rapport «use» Journal.
