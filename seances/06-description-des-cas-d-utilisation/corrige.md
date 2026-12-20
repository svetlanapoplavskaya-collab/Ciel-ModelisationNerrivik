# Séance 6 — Description textuelle des cas d'utilisation : corrigé

Corrigé des exercices de la [séance 6](cours.html).

### Exercice 6.1 — UC5 Saisir un prélèvement

| Rubrique | Contenu |
| --- | --- |
| Acteurs | Coordinateur scientifique (principal) ; instruments NMEA 2000 (secondaire, fournissent position et vitesse) |
| Exigences liées | REQ-03, REQ-04 |
| Précondition | Le tableau de bord est en marche |
| Déclencheur | Le coordinateur choisit « Nouveau prélèvement » |
| Postcondition | La fiche est enregistrée, datée et localisée |

**Scénario nominal**

1. Le coordinateur choisit « Nouveau prélèvement ».
2. Le système exécute « S'authentifier ».
3. Le système crée une fiche avec un numéro, l'heure et la position de début.
4. Le coordinateur met le filet à l'eau et confirme le début du trait.
5. Le système affiche la durée écoulée et la vitesse du bateau.
6. Le coordinateur confirme la fin du trait au bout de 30 min.
7. Le système enregistre l'heure et la position de fin.
8. Le coordinateur saisit le numéro de flacon et valide.
9. Le système enregistre la fiche.

**Alternatif 5a** : la vitesse dépasse 3 nœuds → le système affiche « Vitesse trop élevée pour le filet » ; retour en 5.

**Exception 3a** : position GPS indisponible → le système refuse de créer la fiche et affiche « Position indisponible, réessayer » ; fin du cas.

Variante acceptée : en 3a, enregistrer la dernière position connue avec la mention « position estimée » ; c'est alors un alternatif (on revient en 4).

### Exercice 6.2 — UC3 Acquitter une alarme

- **Acteur** : équipier de quart. **Exigence** : REQ-05. **Précondition** : une alarme est active.
- **Nominal** :
  1. Le système affiche le type d'alarme, la valeur mesurée et le seuil.
  2. L'équipier appuie sur « Acquitter ».
  3. Le système coupe le son et passe le bandeau en orange.
  4. Le système note l'alarme et l'heure d'acquittement dans le journal.
  5. Quand la cause disparaît, le système retire le bandeau.
- **Exception 2a** : personne n'acquitte en 2 min → le système déclenche la sirène du cockpit.
- **Postcondition** : l'alarme est tracée dans le journal.

### Exercice 6.3

| Défaut | Correction |
| --- | --- |
| Étape 1 sans sujet | « Le système affiche le menu. » |
| Étape 2 technique (Raspberry Pi, USB, trame) | À supprimer : c'est interne ; le système est une boîte noire |
| Étape 3 : plusieurs actions dans une ligne | Une ligne par action : choisir « Mouillage » ; mémoriser la position ; démarrer la surveillance |
| Alternatif sans numéro d'étape | Le numéroter (3a) |
| « Alternatif » qui ne revient pas dans le nominal | C'est une exception : dire comment le cas se termine, ou indiquer « retour en 3 » |
