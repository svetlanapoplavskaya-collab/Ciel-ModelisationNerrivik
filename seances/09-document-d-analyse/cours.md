# Séance 9 — Document d'analyse et traçabilité


## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait organiser un document d'analyse, présenter une figure avec son commentaire, construire une matrice de traçabilité et repérer les incohérences entre diagrammes.

**Prérequis** : tous les diagrammes prioritaires (séances 3 à 8). **Matériel** : tableau, corrigés des séances 3 à 8 imprimés.

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–18 min | Cours | Rôle du document, plan type, présentation des figures, matrice de traçabilité, liste de vérification |
| 18–21 min | Exercice 9.1 | Remettre le plan dans l'ordre |
| 21–31 min | Exercice 9.2 | Matrice de traçabilité |
| 31–39 min | Exercice 9.3 | Relire un extrait et trouver les défauts |
| 39–47 min | Exercice 9.4 | Rédiger le paragraphe d'introduction |
| 47–60 min | Correction | Au tableau |

## Cours

### 1. À quoi sert le document d'analyse ?

Il rassemble tout le modèle dans un ordre lisible par quelqu'un qui n'a pas suivi le projet : le client, un collègue, l'équipe qui codera ensuite. Chaque diagramme y est expliqué et relié aux autres.

### 2. Le plan type

![Le document d'analyse suit le chemin du besoin à la solution (plan type d'un document d'analyse en 8 parties)](img/s09_1.png)

On ajoute une page de garde (titre, auteurs, date, version) au début, et les limites de l'analyse à la fin.

### 3. Présenter une figure

- Chaque diagramme est une **figure numérotée et titrée** : « Figure 3 – Diagramme de contexte du distributeur ».
- Sous la figure, **2 à 3 lignes** qui disent ce qu'il faut y voir : le message, pas la description de chaque trait.
- Le texte renvoie à la figure par son numéro.

Exemple : *« Figure 3 – Le distributeur échange avec trois acteurs humains et deux systèmes externes. Le serveur de la banque est le seul à autoriser un retrait. »*

### 4. La matrice de traçabilité

C'est un tableau **exigences × éléments du modèle**. Pour chaque exigence, on indique le cas d'utilisation qui la précise («refine») et le bloc qui la réalise («satisfy»). Une ligne vide signale un oubli.

Exemple (distributeur de billets) :

| Exigence | Cas d'utilisation (refine) | Bloc (satisfy) |
| --- | --- | --- |
| REQ-01 Vérifier le code | S'authentifier | Lecteur de carte, clavier |
| REQ-02 Délivrer le montant | Retirer de l'argent | Module de distribution |
| REQ-03 Servir en moins de 30 s | Retirer de l'argent | Module de distribution |
| REQ-04 Bloquer après 3 codes faux | S'authentifier | Lecteur de carte |
| REQ-05 Fonctionner de −20 °C à +50 °C | — (contrainte) | Boîtier chauffé |

Une exigence d'environnement n'a souvent pas de cas d'utilisation : on le signale par un tiret, pas par une case vide.

### 5. La liste de relecture

- [ ] Les mêmes noms partout (acteurs, blocs, exigences).
- [ ] Aucune solution technique dans les exigences.
- [ ] Chaque acteur du contexte apparaît dans les cas d'utilisation.
- [ ] Chaque part de l'IBD est un bloc du BDD.
- [ ] Chaque exigence a une ligne remplie dans la matrice.
- [ ] Chaque figure est numérotée, titrée et commentée.

### À retenir

Un plan qui va du besoin à la solution ; une figure = un numéro, un titre, 2 à 3 lignes ; la matrice prouve que rien n'est oublié.


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d’exercices élève imprimée, en binôme, avec les corrigés des séances 3 à 8 (tableau de bord).

**Exercice 9.1 — Remettre le plan dans l'ordre (3 min)** Numéroter ces parties dans l'ordre du document d'analyse : Déploiement · Exigences · Conclusion · Contexte · Architecture (BDD, IBD) · Besoin · Traçabilité · Cas d'utilisation.

**Exercice 9.2 — Matrice de traçabilité (12 min)** Pour REQ-01 à REQ-06 du tableau de bord, indiquer le cas d'utilisation qui la précise et le bloc qui la satisfait.

**Exercice 9.3 — Trouver les incohérences (10 min)** Un binôme a rendu ce dossier. Trouver les 6 erreurs et les corriger.

1. Le contexte relie le serveur de l'association directement au tableau de bord.
2. Exigence REQ-13 : « Le tableau de bord doit utiliser SQLite. »
3. Le diagramme des cas d'utilisation contient « Lire le bus NMEA ».
4. La flèche «include» part de « S'authentifier » vers « Saisir un prélèvement ».
5. Le BDD compose la tablette de l'équipage dans TableauDeBord.
6. Le déploiement place l'artefact serveur\_web sur la tablette.

**Exercice 9.4 — Commenter une figure (8 min)** Rédiger le titre et le commentaire (2 à 3 lignes) de la figure « BDD du tableau de bord » pour le document d'analyse.
