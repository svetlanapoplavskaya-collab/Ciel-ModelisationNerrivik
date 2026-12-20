# Séance 16 — Diagramme paramétrique

## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait lire et compléter un diagramme paramétrique, et l'utiliser pour vérifier une exigence non fonctionnelle par le calcul.

**Prérequis** : diagramme des exigences (séance 4), BDD avec valeurs (séance 7). **Matériel** : tableau, calculatrice, fiche d'exercices élève imprimée.

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–15 min | Cours | Rôle, éléments, exemple de la station météo |
| 15–20 min | Cours | Démarche et erreurs fréquentes |
| 20–25 min | Exercice 16.1 | Valeur, paramètre ou contrainte ? |
| 25–35 min | Exercice 16.2 | Calculer le bilan d'énergie |
| 35–45 min | Exercice 16.3 | Diagramme paramétrique sur la fiche élève |
| 45–60 min | Correction | Au tableau |

## Cours

### 1. À quoi sert le diagramme paramétrique ?

C'est un diagramme **SysML** de structure. Il relie des **valeurs** du modèle par des **équations** pour vérifier qu'une exigence chiffrée est tenue : consommation, autonomie, débit, masse. On fait le calcul **avant** d'acheter le matériel.

### 2. Les éléments

| Élément | Notation | Exemple (station météo) |
| --- | --- | --- |
| Bloc de contrainte | Rectangle arrondi «constraint», équation entre accolades | conso : EnergieConsommee {Ec = P × 24 h} |
| Paramètre | Petit carré sur le bord du bloc de contrainte | P, Ec |
| Propriété de valeur | Rectangle « nom : unité = valeur » | P : W = 2 |
| Connecteur de liaison | Trait plein entre un paramètre et une valeur ou un autre paramètre | P relié à la consommation des capteurs |

Les valeurs viennent des blocs du BDD (compartiment values) ; les limites viennent des exigences non fonctionnelles.

### 3. Exemple : une station météo solaire

![L'énergie produite par le panneau (80 Wh) couvre l'énergie consommée (48 Wh) (diagramme paramétrique d'une station météo)](img/cours.png)

Lire le diagramme : les capteurs et la radio consomment 2 W, soit 2 × 24 = 48 Wh par jour. Le panneau de 20 W reçoit 4 h de soleil, soit 20 × 4 = 80 Wh par jour. 80 ≥ 48 : la station est autonome.

### 4. La démarche

1. Choisir l'exigence chiffrée à vérifier (« consommer moins de 10 W »).
2. Lister les grandeurs utiles et leur unité.
3. Écrire une équation par bloc de contrainte.
4. Relier chaque paramètre à la valeur qui le fournit.
5. Calculer et comparer à l'exigence ; si ça ne tient pas, changer un composant.

### 5. Erreurs fréquentes

- Oublier les unités, ou mélanger W et Wh (puissance et énergie).
- Relier un paramètre à une mauvaise valeur.
- Écrire l'équation à côté du bloc au lieu de la mettre entre accolades dedans.
- Calculer sans conclure : il faut toujours comparer à l'exigence.

### À retenir

Blocs «constraint» avec leur équation, petits carrés pour les paramètres, traits vers les valeurs ; on calcule puis on compare à l'exigence.


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d'exercices élève imprimée, en binôme. Hypothèses : le tableau de bord consomme P = 10 W ; les batteries du bord sont en U = 12 V et ont une capacité C = 200 Ah.

**Exercice 16.1 — Valeur, paramètre ou contrainte ? (5 min)** Classer : U : V = 12 · {E = P × 24 h} · E · C : Ah = 200 · {part = E / (U × C)} · P.

**Exercice 16.2 — Le bilan d'énergie (10 min)**

1. Calculer l'énergie consommée par jour E.
2. Calculer l'énergie stockée dans les batteries U × C.
3. Calculer la part de la batterie utilisée chaque jour.
4. Combien de jours les batteries tiennent-elles seules, sans recharge ?
5. REQ-08 limite la consommation à 10 W. Que se passe-t-il si on ajoute un écran de 4 W ?

**Exercice 16.3 — Le diagramme paramétrique du tableau de bord (10 min)** Sur la fiche élève, les valeurs et les deux blocs de contrainte sont placés. Écrire les équations et les noms des paramètres, puis tracer les connecteurs.
