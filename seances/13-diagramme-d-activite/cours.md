# Séance 13 — Diagramme d'activité

## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait dessiner le diagramme d'activité d'un cas d'utilisation : actions, flux, décisions avec gardes, actions en parallèle et couloirs.

**Prérequis** : description textuelle des cas d'utilisation (séance 6). **Matériel** : tableau, fiche d'exercices élève imprimée.

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–15 min | Cours | Rôle, éléments, exemple du distributeur de billets |
| 15–20 min | Cours | Démarche et erreurs fréquentes |
| 20–25 min | Exercice 13.1 | Relier chaque symbole à son nom |
| 25–30 min | Exercice 13.2 | Action ou garde ? |
| 30–45 min | Exercice 13.3 | Activité « Saisir un prélèvement » sur la fiche élève |
| 45–60 min | Correction | Au tableau |

## Cours

### 1. À quoi sert le diagramme d'activité ?

C'est un diagramme **SysML et UML** de comportement. Il montre **l'enchaînement des actions** d'un service ou d'un traitement : dans quel ordre, avec quels choix et qui fait quoi. En analyse, il dessine un cas d'utilisation ; en conception, il dessine un algorithme.

### 2. Les éléments

| Élément | Notation | Rôle |
| --- | --- | --- |
| Nœud initial | Disque plein | Début de l'activité (un seul) |
| Action | Rectangle aux coins arrondis, verbe à l'infinitif | Une étape : « Saisir le code » |
| Flux de contrôle | Flèche pleine | Ordre des actions |
| Décision | Losange, une entrée, plusieurs sorties | Choix entre plusieurs chemins |
| Garde | Condition entre crochets sur chaque sortie | [code bon], [3 erreurs] |
| Fusion | Losange, plusieurs entrées, une sortie | Les chemins se rejoignent |
| Fork / join | Barre noire épaisse | Actions en parallèle, puis attente de toutes |
| Nœud final | Disque plein dans un cercle | Fin de toute l'activité |
| Couloir | Colonne titrée par un acteur ou un bloc | Qui réalise l'action |

### 3. Exemple : retirer de l'argent à un distributeur

![Le retrait d'argent avec deux couloirs, une décision et deux actions en parallèle (diagramme d'activité d'un distributeur de billets)](img/cours.png)

Lire le diagramme : le client insère sa carte et saisit son code ; le distributeur vérifie. Si le code est faux, on reboucle tant qu'il reste des essais ; après 3 erreurs, la carte est gardée. Si le code est bon, le distributeur débite le compte, puis rend la carte et compte les billets en même temps.

### 4. La démarche

1. Partir de la fiche du cas d'utilisation (scénario nominal).
2. Un couloir par acteur, un couloir pour le système.
3. Chaque étape de la fiche devient une action, dans le couloir de celui qui la fait.
4. Chaque scénario alternatif devient une décision avec ses gardes et un retour dans le flux.
5. Chaque exception devient une décision qui mène à un nœud final.

### 5. Erreurs fréquentes

- Une sortie de décision sans garde, ou deux gardes qui se recouvrent.
- Une action nommée par un nom (« Code ») au lieu d'un verbe (« Saisir le code »).
- Une action dans le mauvais couloir (le système qui « met le filet à l'eau »).
- Oublier le nœud final, ou une flèche qui ne mène nulle part.

### À retenir

Actions arrondies reliées par des flèches, losanges avec des gardes entre crochets, barres noires pour le parallèle, un couloir par participant.


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d'exercices élève imprimée, en binôme.

**Exercice 13.1 — Relier chaque symbole à son nom (5 min)** Nœud initial · action · décision · fork · nœud final · couloir.

**Exercice 13.2 — Action ou garde ? (5 min)** Classer : Créer la fiche · [vitesse > 3 nœuds] · Enregistrer la fiche · [30 min écoulées] · Confirmer la fin du trait · [GPS disponible] · Saisir le n° de flacon.

**Exercice 13.3 — Activité « Saisir un prélèvement » (15 min)** À partir de la fiche UC5 (séance 6), compléter le diagramme préparé sur la fiche élève : écrire les actions manquantes dans le bon couloir, les deux gardes de la décision, puis tracer les flux.
