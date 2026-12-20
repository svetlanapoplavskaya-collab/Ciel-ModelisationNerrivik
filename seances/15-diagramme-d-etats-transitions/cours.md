# Séance 15 — Diagramme d'états-transitions

## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait dessiner le diagramme d'états-transitions d'un élément : états, transitions avec événement, garde et effet, activités entry / do / exit.

**Prérequis** : description des cas d'utilisation (séance 6), séquence (séance 14). **Matériel** : tableau, fiche d'exercices élève imprimée.

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–15 min | Cours | Rôle, éléments, exemple de la porte de garage |
| 15–20 min | Cours | Démarche et erreurs fréquentes |
| 20–25 min | Exercice 15.1 | État ou événement ? |
| 25–30 min | Exercice 15.2 | Décoder une transition |
| 30–45 min | Exercice 15.3 | États de l'alarme sur la fiche élève |
| 45–60 min | Correction | Au tableau |

## Cours

### 1. À quoi sert le diagramme d'états-transitions ?

C'est un diagramme **SysML et UML** de comportement. Il montre **la vie d'un élément** (un bloc, un objet) : les situations stables par lesquelles il passe et les événements qui le font changer. On l'utilise pour tout ce qui a des **modes** : une porte, une alarme, un feu, une machine.

### 2. Les éléments

| Élément | Notation | Exemple (porte de garage) |
| --- | --- | --- |
| État | Rectangle aux coins arrondis, nommé | Fermée, Ouverte |
| État initial | Disque plein | Au démarrage : Fermée |
| État final | Disque plein dans un cercle | Souvent absent : le système tourne en permanence |
| Transition | Flèche d'un état vers un autre | Fermée → Ouverture |
| Étiquette | **événement [garde] / effet** | obstacle [cellule coupée] / arrêter le moteur |
| Événement de temps | after (durée) | after (30 s) |
| Activités internes | entry / … · do / … · exit / … | entry / allumer la lampe |

Chaque partie de l'étiquette est facultative : un événement seul (« télécommande ») suffit souvent.

### 3. Exemple : une porte de garage

![La porte de garage passe par 4 états ; un obstacle fait remonter la porte (diagramme d'états-transitions)](img/cours.png)

Lire le diagramme : fermée, la porte s'ouvre sur un appui de télécommande. En fin de course haut, elle est ouverte et allume sa lampe. 30 s après, elle se referme. Si la cellule est coupée pendant la fermeture, le moteur s'arrête et la porte remonte.

### 4. La démarche

1. Choisir l'élément dont on suit la vie (une alarme, pas tout le système).
2. Lister ses situations stables : ce sont les états.
3. Pour chaque état, se demander : « qu'est-ce qui le fait changer ? » ; ce sont les événements.
4. Ajouter les gardes et les effets, puis les activités entry / do dans les états.
5. Vérifier que chaque état a une sortie (sauf l'état final) et qu'on peut l'atteindre.

### 5. Erreurs fréquentes

- Nommer un état par une action (« Ouvrir » au lieu de « Ouverture » ou « Ouverte »).
- Une transition sans événement alors que l'état attend quelque chose.
- Un état dont on ne peut pas sortir.
- Confondre ce diagramme avec un diagramme d'activité : ici, les cases sont des **situations**, pas des actions.

### À retenir

États arrondis, transitions étiquetées événement [garde] / effet, after (durée) pour le temps, entry / do dans les états.


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d'exercices élève imprimée, en binôme.

**Exercice 15.1 — État ou événement ? (5 min)** Classer : Surveillance · mesure hors seuil · Active · acquitter · after (2 min) · Sirène · cause disparue · Acquittée.

**Exercice 15.2 — Décoder une transition (5 min)** Pour chaque étiquette, écrire l'événement, la garde et l'effet (tiret si absent).

1. obstacle [cellule coupée] / arrêter le moteur
2. acquitter / couper la sirène
3. after (2 min)
4. cause disparue / retirer le bandeau

**Exercice 15.3 — Les états de l'alarme (15 min)** Les quatre états sont placés sur la fiche élève. À partir de la fiche UC3, écrire les activités dans les états, tracer les transitions et écrire leurs étiquettes.
