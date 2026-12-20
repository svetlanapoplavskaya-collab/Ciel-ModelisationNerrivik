# Séance 1 — Gérer un projet : cycle en V et Scrum


## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait expliquer la différence entre cycle en V et méthode agile, et nommer les rôles, artefacts et événements de Scrum.

**Prérequis** : aucun. **Matériel** : tableau, feutres. **Format** : cours au tableau, exercices sur papier en binôme, correction au tableau.

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–5 min | Accroche | Raconter un projet qui échoue (cours §1) ; la classe liste ce qui a manqué |
| 5–25 min | Cours | Projet, cascade et cycle en V, agilité et Scrum |
| 25–40 min | Exercices | Ex. 1.1 à 1.3 sur papier, en binôme |
| 40–55 min | Correction | Un binôme par exercice corrige au tableau |
| 55–60 min | Bilan | Chacun écrit les 3 mots les plus importants de la séance |

## Cours

### 1. Qu'est-ce qu'un projet ?

**Accroche.** Une équipe doit livrer le logiciel d'une borne de recharge avant l'ouverture d'un parking. Personne n'a écrit ce que le client voulait, le client découvre le produit la veille de l'ouverture, il manque le paiement par carte. Le projet est en retard et le produit ne convient pas.

Un **projet** est un ensemble d'activités qui a :

- un **objectif unique** (un produit ou un service à livrer : le **livrable**) ;
- un **début et une fin** ;
- des **ressources limitées** (personnes, argent, temps).

On le pilote avec trois contraintes qui se tiennent entre elles, le **triangle Qualité – Coût – Délai** : si on raccourcit le délai, il faut plus de moyens ou accepter moins de qualité.

Deux rôles : le **client** (maîtrise d'ouvrage, MOA) exprime le besoin et reçoit le produit ; le **réalisateur** (maîtrise d'œuvre, MOE) conçoit et fabrique.

### 2. Le modèle en cascade et le cycle en V

![Modèle en cascade : spécifications, analyse, design, développement, validation, déploiement](img/s01_1.png)

**Lire l'image :** les étapes s'enchaînent une seule fois, dans l'ordre, chacune attend la fin de la précédente ; le produit n'est livré qu'à la dernière. Le cycle en V reprend cette cascade et place un test en face de chaque étape.

On descend le V pour **définir et concevoir**, on le remonte pour **tester**. Chaque étape de descente a son test en face.

![Chaque étape de conception a son test en face (cycle en V · 3 étapes de conception, 3 niveaux de test)](img/s01_2.png)

| Descente (définir) | Bas du V | Remontée (vérifier) |
| --- | --- | --- |
| Spécification : quel est le besoin ? (exigences) |  | Recette : le client vérifie que le produit répond au besoin |
| Conception générale : quelle architecture ? |  | Tests d'intégration : les parties fonctionnent-elles ensemble ? |
| Conception détaillée : comment chaque partie ? |  | Tests unitaires : chaque partie fonctionne-t-elle seule ? |
|  | Réalisation (codage, câblage) |  |

- **Avantages** : étapes claires, documents complets, adapté quand le besoin est **stable** et quand une norme impose des tests formels.
- **Limites** : le client ne voit le produit qu'à la fin ; une erreur de spécification coûte très cher à corriger.

### 3. L'agilité et Scrum

Les méthodes **agiles** livrent le produit par petits morceaux, souvent, et s'adaptent aux retours du client. Elles privilégient les échanges entre personnes, un produit qui fonctionne, la collaboration avec le client et l'acceptation du changement.

![Méthodologie agile : trois sprints successifs, chacun avec planification, design, développement, test, révision et déploiement](img/s01_3.png)

**Lire l'image :** chaque sprint refait un petit cycle complet (de la planification au test) et se termine par un déploiement ; le sprint suivant repart de ce qui a été livré et des retours du client.

![Cascade et itératif : construire une voiture pièce par pièce ou livrer à chaque étape un moyen de transport utilisable](img/s01_4.png)

**Lire l'image :**

- **Cascade (cycle en V)** : on construit pièce par pièce ; le client n'a rien d'utilisable avant la fin.
- **Itératif (Scrum)** : chaque livraison est déjà utilisable et s'améliore grâce aux retours du client.

**Scrum** est le cadre agile le plus utilisé. On travaille en **sprints** : des périodes de durée fixe (souvent 2 à 4 semaines) qui produisent chacune un **incrément** utilisable.

![Un sprint transforme des items du backlog en incrément validé (cycle d'un sprint Scrum)](img/s01_5.png)

| Catégorie | Élément | Rôle |
| --- | --- | --- |
| Rôles | Product Owner (PO) | Porte le besoin du client, classe les priorités, accepte ou refuse le travail |
|  | Scrum Master | Fait respecter le cadre, anime les rituels, aide à lever les blocages |
|  | Équipe de développement | Réalise le travail ; s'organise elle-même |
| Artefacts | Backlog produit | Liste classée de tout ce qu'il faut produire |
|  | Backlog de sprint | Ce que l'équipe s'engage à faire pendant ce sprint |
|  | Incrément | Résultat terminé à la fin du sprint |
| Événements | Sprint | Période fixe qui contient tous les autres événements |
|  | Sprint planning | Choisir les items du backlog et les découper en tâches |
|  | Daily | Point de quelques minutes : fait, à faire, blocages |
|  | Revue de sprint | Montrer l'incrément au PO, qui l'accepte ou non |
|  | Rétrospective | Améliorer la façon de travailler pour le sprint suivant |

La **Definition of Done** est la liste des critères qu'un item doit remplir pour être « Terminé ». Le **Kanban** est le tableau qui montre où en est chaque item (À faire → En cours → À valider → Terminé).

### À retenir

1. Un projet = un objectif, un début, une fin, des ressources limitées.
2. Cycle en V : on définit en descendant, on teste en remontant ; chaque étape a son test.
3. Scrum : 3 rôles, 3 artefacts, 5 événements.
4. Le PO dit **quoi** et dans quel ordre ; l'équipe dit **comment**.
5. Un item n'est terminé que s'il respecte la Definition of Done.


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d’exercices élève imprimée, en binôme. Les réponses sont corrigées au tableau.

**Exercice 1.1 — V ou Scrum ? (5 min)** Pour chaque situation, choisir la démarche la plus adaptée et justifier en une phrase.

1. Le client de la mission ne sait pas encore quelles données il veut voir sur le tableau de bord.
2. Le câblage électrique du bateau doit être certifié avant le départ, selon une norme figée.
3. L'équipage veut tester l'affichage pendant les navigations d'essai et donner son avis tous les quinze jours.
4. Le fabricant du modem satellite impose un protocole d'essais en 6 étapes, décrit à l'avance.

**Exercice 1.2 — Le cycle en V (4 min)** Sur la fiche élève, écrire dans les cases du V : spécification, conception générale, conception détaillée, réalisation, tests unitaires, tests d'intégration, recette. Relier chaque étape de descente à son test.

**Exercice 1.3 — Scrum dans une équipe (6 min)** Classer chaque élément dans la bonne colonne : *Rôle*, *Artefact*, *Événement*, *Outil*.

Situation : trois développeurs réalisent l'application d'un club de voile en Scrum, avec un représentant du club.

Le représentant du club · le développeur qui anime les réunions et lève les blocages · les trois développeurs · la liste classée de toutes les fonctionnalités voulues · la réunion de 10 minutes chaque matin · le tableau À faire / En cours / Terminé · la version de l'application livrée au bout de 2 semaines · la démonstration au club en fin de sprint · la réunion « comment mieux travailler ? » · les fonctionnalités choisies pour ces 2 semaines.
