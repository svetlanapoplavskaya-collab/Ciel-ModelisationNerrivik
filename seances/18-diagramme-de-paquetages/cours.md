# Séance 18 — Diagramme de paquetages

## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait organiser un modèle en paquetages, tracer les dépendances entre eux et relier tous les diagrammes du projet.

**Prérequis** : tous les diagrammes vus aux séances 3 à 17. **Matériel** : tableau, fiche d'exercices élève imprimée.

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–12 min | Cours | Rôle, éléments, exemple de la station météo |
| 12–20 min | Cours | Ranger un modèle, erreurs fréquentes |
| 20–25 min | Exercice 18.1 | Dans quel paquetage ? |
| 25–30 min | Exercice 18.2 | Quelle dépendance ? |
| 30–45 min | Exercice 18.3 | Paquetages du tableau de bord sur la fiche élève |
| 45–60 min | Correction et bilan du modèle | Au tableau |

## Cours

### 1. À quoi sert le diagramme de paquetages ?

C'est un diagramme **SysML et UML** d'organisation. Il montre **comment le modèle est rangé** : chaque paquetage est un dossier qui regroupe des diagrammes et des éléments. Quand le modèle grossit, il permet à l'équipe de savoir où chercher et qui travaille sur quoi.

### 2. Les éléments

| Élément | Notation | Exemple (station météo) |
| --- | --- | --- |
| Paquetage | Dossier à onglet, nom dedans ou sur l'onglet | Exigences |
| Contenance | Éléments dessinés dans le dossier, ou ⊕ côté conteneur | Matériel contient bdd, ibd, par |
| Dépendance | Flèche pointillée, tête ouverte, du dépendant vers ce dont il dépend | Besoin → Exigences |
| «import» | Le paquetage utilise les éléments de l'autre sans les recopier | Logiciel «import» Comportement |
| «refine», «satisfy», «allocate» | Les liens de traçabilité, posés entre paquetages | Matériel «satisfy» Exigences |

### 3. Exemple : la station météo connectée

![Le modèle de la station météo est rangé en 5 paquetages reliés par des dépendances (diagramme de paquetages)](img/cours.png)

Lire le diagramme : le besoin précise les exigences («refine») ; le matériel les satisfait («satisfy») ; le logiciel est alloué sur le matériel («allocate») et reprend le comportement («import»).

### 4. Ranger un modèle

1. Un paquetage par grande question : exigences, besoin, comportement, structure matérielle, logiciel.
2. Chaque diagramme du projet va dans un seul paquetage.
3. Les dépendances vont du besoin vers la solution : ce qui précise ou réalise pointe vers ce qui est précisé ou réalisé.
4. Le diagramme de paquetages se fait au début (pour s'organiser) et se met à jour à la fin (pour vérifier).

### 5. Erreurs fréquentes

- Un diagramme rangé dans deux paquetages.
- Une flèche de dépendance dans le mauvais sens.
- Des dépendances qui tournent en rond (A dépend de B qui dépend de A).
- Un paquetage par diagramme : on range, on ne recopie pas la liste.

### À retenir

Dossiers à onglet, flèches pointillées du dépendant vers l'indépendant, mots-clés «import», «refine», «satisfy», «allocate».


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d'exercices élève imprimée, en binôme.

**Exercice 18.1 — Dans quel paquetage ? (5 min)** Ranger chaque diagramme du projet : contexte · exigences · cas d'utilisation · fiches des cas · activité · séquence · états-transitions · BDD · IBD · paramétrique · classes · déploiement. Paquetages : Exigences, Contexte et besoin, Comportement, Structure, Logiciel et déploiement.

**Exercice 18.2 — Quelle dépendance ? (5 min)** Associer chaque phrase à «refine», «satisfy» ou «allocate».

1. Les cas d'utilisation précisent les exigences.
2. Les blocs du BDD réalisent les exigences.
3. Les logiciels s'exécutent sur les blocs matériels.

**Exercice 18.3 — Les paquetages du tableau de bord (15 min)** Sur la fiche élève, les cinq dossiers sont placés. Écrire leur nom et les diagrammes qu'ils contiennent, puis tracer les dépendances avec leur mot-clé.
