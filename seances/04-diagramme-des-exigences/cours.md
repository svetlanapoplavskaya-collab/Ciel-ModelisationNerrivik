# Séance 4 — Diagramme des exigences


## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait rédiger une exigence vérifiable, distinguer fonctionnelle et non fonctionnelle, et dessiner un diagramme des exigences avec contenance, deriveReqt et satisfy, flèches dans le bon sens.

**Prérequis** : séance 3 (contexte). **Matériel** : tableau, fiche d’exercices élève imprimée.

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–15 min | Cours | Exigence, F / NF, notation, relations, exemple du distributeur |
| 15–20 min | Exercice 4.1 | Corriger des exigences mal écrites |
| 20–24 min | Exercice 4.2 | F ou NF ? |
| 24–40 min | Exercice 4.3 | Exigences du tableau de bord sur la fiche élève |
| 40–45 min | Exercice 4.4 | Le sens des flèches |
| 45–60 min | Correction | Au tableau |

## Cours

### 1. Qu'est-ce qu'une exigence ?

Une **exigence** est une phrase qui dit ce que le système **doit** faire ou respecter. Elle a un **identifiant** (REQ-01) et un **texte** qui commence par « Le système doit… ». Elle dit **quoi**, jamais **comment** : elle ne choisit pas de solution technique.

Une bonne exigence est :

- **vérifiable** : on peut la tester et répondre oui ou non ;
- **précise** : pas de mots flous (rapide, simple, joli, robuste) ;
- **unique** : une seule idée par exigence ;
- **sans solution** : pas de marque, pas de composant imposé (sauf contrainte du client).

### 2. Fonctionnelle ou non fonctionnelle

| Type | Ce qu'elle dit | Exemple (distributeur de billets) |
| --- | --- | --- |
| Fonctionnelle (F) | Un service rendu | Le distributeur doit vérifier le code de la carte. |
| Non fonctionnelle (NF) : performance | Une vitesse, une durée, une précision | … servir les billets en moins de 30 s. |
| NF : environnement | Température, humidité, chocs | … fonctionner de −20 °C à +50 °C. |
| NF : énergie | Consommation, autonomie | … consommer moins de 200 W en veille. |
| NF : sécurité | Protection des personnes, des données | … ne jamais afficher le code saisi. |

Une exigence non fonctionnelle porte **toujours une valeur et une unité**.

### 3. La notation

Chaque exigence est un rectangle avec le mot-clé **«requirement»**, son identifiant et son texte. Les relations :

| Relation | Trait | Sens de la flèche | Signification |
| --- | --- | --- | --- |
| Contenance | Plein, **⊕ du côté de la mère** | Pas de flèche | L'exigence mère se décompose en filles |
| «deriveReqt» | Pointillé, flèche ouverte | De l'exigence **dérivée** vers la **source** | Une exigence plus précise est déduite d'une autre |
| «refine» | Pointillé, flèche ouverte | Du **cas d'utilisation** vers l'exigence | Le cas d'utilisation détaille l'exigence |
| «satisfy» | Pointillé, flèche ouverte | Du **bloc** vers l'exigence | Le bloc réalise l'exigence |
| «verify» | Pointillé, flèche ouverte | Du **test** vers l'exigence | Le test vérifie l'exigence |

Règle pour le sens : la flèche part toujours de l'élément qui **dépend** de l'exigence (qui la dérive, la précise, la réalise ou la teste) et pointe vers elle.

### 4. Exemple : le distributeur de billets

![Une exigence mère se décompose en exigences vérifiables (diagramme des exigences d'un distributeur de billets)](img/s04_1.png)

REQ-00 se décompose en 4 exigences (⊕ côté REQ-00). REQ-04 précise REQ-01 : la flèche va de REQ-04 vers REQ-01. Le bloc Lecteur de carte réalise REQ-01 : la flèche va du bloc vers l'exigence.

### 5. La démarche

1. Écrire l'exigence globale (REQ-00) : la finalité du système.
2. Lister les services rendus : une exigence fonctionnelle par service.
3. Lister les contraintes : performance, environnement, énergie, sécurité, avec un chiffre.
4. Numéroter, relier par contenance, ajouter les deriveReqt.

### 6. Erreurs fréquentes

- Exigence non vérifiable (« rapide »).
- Solution technique à la place du besoin (« utiliser un Raspberry Pi »).
- ⊕ dessiné du côté de la fille.
- Flèche deriveReqt dans le mauvais sens.
- Exigence non fonctionnelle sans unité.

### À retenir

Identifiant + « doit » + vérifiable ; NF = un chiffre et une unité ; ⊕ côté mère ; les flèches pointillées pointent vers l'exigence.


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d’exercices élève imprimée, en binôme, à partir de la présentation du tableau de bord du Bernick.

**Exercice 4.1 — Exigences mal écrites (5 min)** Réécrire chaque phrase pour en faire une exigence vérifiable, ou expliquer pourquoi ce n'en est pas une.

- (a) « L'affichage doit être rapide. »
- (b) « Le tableau de bord doit consommer peu. »
- (c) « Le tableau de bord doit utiliser un Raspberry Pi. »
- (d) « Le tableau de bord doit être facile à utiliser et afficher la profondeur. »

**Exercice 4.2 — F ou NF ? (4 min)** Classer chaque exigence en fonctionnelle (F) ou non fonctionnelle (NF), et donner la catégorie des NF.

1. Le tableau de bord doit déclencher une alarme en cas de haut-fond.
2. Le tableau de bord doit consommer moins de 10 W.
3. Le tableau de bord doit envoyer chaque jour un rapport à terre.
4. Le tableau de bord doit fonctionner avec 95 % d'humidité.
5. Les réglages doivent être protégés par un mot de passe.
6. Le tableau de bord doit enregistrer les fiches de prélèvement.

**Exercice 4.3 — Exigences du tableau de bord (15 min)** Sur la fiche élève, compléter le diagramme des exigences préparé : une exigence globale REQ-00 et au moins 9 exigences filles, dont 3 non fonctionnelles chiffrées. Ajouter la contenance et 3 relations deriveReqt.

**Exercice 4.4 — Le sens des flèches (4 min)** Pour chaque paire, dessiner la flèche pointillée dans le bon sens et écrire son mot-clé.

- (a) REQ-07 « rafraîchir la navigation 1 fois par seconde » et REQ-01 « afficher la navigation ».
- (b) Le bloc Modem Iridium et REQ-06 « envoyer un rapport à terre ».
- (c) Le cas d'utilisation « Saisir un prélèvement » et REQ-04 « enregistrer les fiches de prélèvement ».
- (d) Le test « mesurer la consommation pendant 1 h » et REQ-08 « consommer moins de 10 W ».
