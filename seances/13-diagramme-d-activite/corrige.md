# Séance 13 — Diagramme d'activité : corrigé

Corrigé des exercices de la [séance 13](cours.html).

### Exercice 13.1

Disque plein : nœud initial · rectangle arrondi : action · losange : décision · barre noire : fork · disque cerclé : nœud final · colonne titrée : couloir.

### Exercice 13.2

- **Actions** : Créer la fiche, Enregistrer la fiche, Confirmer la fin du trait, Saisir le n° de flacon.
- **Gardes** : [vitesse > 3 nœuds], [30 min écoulées], [GPS disponible].

### Exercice 13.3

![Le prélèvement au filet manta, du choix « Nouveau prélèvement » à l'enregistrement de la fiche (corrigé : diagramme d'activité du tableau de bord)](img/corrige.png)

| Couloir | Actions, dans l'ordre |
| --- | --- |
| Coordinateur scientifique | Choisir « Nouveau prélèvement » · Mettre le filet à l'eau, confirmer le début · Confirmer la fin du trait · Saisir le n° de flacon et valider |
| Tableau de bord | S'authentifier (include) · Créer la fiche : n°, heure, position · Afficher la durée et la vitesse · Enregistrer l'heure et la position de fin · Enregistrer la fiche |

Points de vigilance : la décision suit « Afficher la durée et la vitesse » ; [vitesse > 3 nœuds] affiche « Vitesse trop élevée » et revient à l'affichage (scénario alternatif 5a) ; [30 min écoulées] continue. Pour aller plus loin : l'exception 3a ajoute une décision après « Créer la fiche », avec [GPS indisponible] vers un nœud final.
