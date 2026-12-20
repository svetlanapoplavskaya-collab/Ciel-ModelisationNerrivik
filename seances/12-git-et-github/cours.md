# Séance 12 — Git et GitHub : versionner et travailler à plusieurs


## Objectifs de la séance

À la fin de l'heure, l'étudiant sait décrire la vie d'un logiciel (livraison, maintenance, évolution), expliquer pourquoi on versionne, faire la différence entre Git et GitHub, écrire les commandes de base (clone, status, add, commit, log, push, pull), créer une branche, la fusionner et résoudre un conflit simple.

**Prérequis** : aucun. **Matériel** : tableau, feutres de 2 couleurs. **Format** : cours au tableau, exercices sur papier en binôme, correction au tableau. Les commandes se testent sur poste lors d'une séance de TP ultérieure.

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–5 min | Accroche | Le dossier « rapport\_final\_v3\_VRAI\_bis » : la classe liste ce qui ne va pas |
| 5–20 min | Cours A | Vie d'un logiciel et maintenance, pourquoi versionner, Git et GitHub, les 4 zones, les commandes de base, le message de commit |
| 20–30 min | Exercices | Ex. 12.1 Remettre les commandes dans l'ordre · Ex. 12.2 Où est le fichier ? |
| 30–42 min | Cours B | Branches, fusion, pull request sur GitHub, conflit, .gitignore |
| 42–52 min | Exercices | Ex. 12.3 Résoudre un conflit |
| 52–60 min | Correction | Au tableau, un binôme par exercice |

## Cours

### 1. La vie d'un logiciel

Un logiciel n'est pas terminé le jour où on le livre. Il est utilisé pendant des années, et pendant tout ce temps on le corrige et on le fait évoluer. Dans la plupart des entreprises, on passe plus de temps à **maintenir** des logiciels existants qu'à en écrire de nouveaux.

![Un logiciel vit des années après sa première livraison (la vie d'un logiciel : développement, livraison, utilisation, maintenance et évolution)](img/s12_1.png)

**Lire le schéma.** L'équipe développe puis livre une première version (v1.0). Les utilisateurs signalent des bugs et demandent de nouvelles fonctions : l'équipe repart en développement et livre une nouvelle version. Le cycle tourne jusqu'à la fin de vie du logiciel.

| Type de maintenance | Quand ? | Exemple (borne de recharge) |
| --- | --- | --- |
| Corrective | Un bug est découvert | La borne affiche un mauvais montant : on corrige le calcul |
| Évolutive | Le client demande une nouvelle fonction | Ajouter le paiement sans contact |
| Adaptative | L'environnement change | Nouveau modèle de lecteur de carte, nouvelle version du système d'exploitation |

**Numéroter les versions.** On utilise souvent la forme **MAJEUR.MINEUR.CORRECTIF** :

- **v1.0.1** : correction d'un bug, rien d'autre ne change (maintenance corrective).
- **v1.1.0** : nouvelle fonction, compatible avec l'existant (évolution).
- **v2.0.0** : changement important qui n'est plus compatible avec l'ancienne version.

Avec Git, on marque le commit livré par une étiquette : `git tag v1.0`. On saura toujours retrouver le code exact de chaque version livrée.

### 2. Pourquoi versionner ?

**Accroche.** Dans le dossier partagé d'une équipe, on trouve : *rapport.docx*, *rapport\_v2.docx*, *rapport\_final.docx*, *rapport\_final\_v3\_VRAI.docx*. Personne ne sait quelle version est la bonne, qui a modifié quoi, ni comment revenir à la version d'hier. Quand deux personnes modifient le même fichier en même temps, l'une écrase le travail de l'autre.

Un **gestionnaire de versions** enregistre l'historique de tous les fichiers d'un projet : chaque version enregistrée (un **commit**) garde la date, l'auteur, un message et l'état exact des fichiers. On peut comparer deux versions, revenir en arrière et travailler à plusieurs sans s'écraser.

Pendant la vie d'un logiciel, le versionnage permet de :

- **retrouver le code exact** de la version installée chez un client, pour reproduire et corriger son bug ;
- **corriger la v1.0** (v1.0.1) pendant que la v2.0 est en cours de développement, grâce aux branches ;
- **savoir qui a modifié quoi, quand et pourquoi**, grâce aux messages de commit (traçabilité) ;
- **revenir en arrière** à une version qui fonctionnait quand une modification casse tout ;
- **trouver le commit** qui a fait apparaître un bug ;
- **travailler à plusieurs** sans écraser le travail des autres ;
- **sauvegarder** le projet sur un serveur distant (GitHub) : un ordinateur en panne ne fait pas perdre le code.

![Gestion de versions locale (Pro Git)](img/s12_2.png)

**Gestion de versions locale (Pro Git).** Toutes les versions (*Version 1, 2, 3*) sont rangées dans une base sur un seul ordinateur (*Local Computer*). Si le disque tombe en panne, tout l'historique est perdu, et on ne peut pas travailler à plusieurs.

![Gestion de versions distribuée (Pro Git)](img/s12_3.png)

**Gestion de versions distribuée (Pro Git).** Avec Git, chaque ordinateur (*Computer A*, *Computer B*) possède une copie complète de l'historique, et un serveur (*Server Computer*, par exemple GitHub) sert de point de rendez-vous. Si une machine casse, l'historique existe encore sur les autres.

|  | Git | GitHub |
| --- | --- | --- |
| C'est | un logiciel installé sur ton ordinateur | un site web qui héberge des dépôts Git |
| Il sert à | enregistrer l'historique, créer des branches, fusionner | partager le dépôt, relire le code (pull requests), suivre les tâches |
| Fonctionne sans Internet ? | oui | non |

Git fonctionne sans GitHub ; GitHub ne fonctionne pas sans Git. Il existe d'autres hébergeurs (GitLab, Bitbucket).

### 3. Les 4 zones

![Un fichier passe par 4 zones avant d'être partagé (les 4 zones de Git et les commandes qui font passer de l'une à l'autre)](img/s12_4.png)

**Lire le schéma.** Un fichier modifié reste dans le répertoire de travail (1). `git add` le place dans l'index (2) : on choisit ce qui entrera dans la prochaine version. `git commit` enregistre une version dans le dépôt local (3), sur ton ordinateur. `git push` envoie tes commits sur GitHub (4) ; `git pull` récupère ceux des autres. Un commit non poussé n'existe que sur ton ordinateur.

![Les trois zones locales de Git (Pro Git)](img/s12_5.png)

**Les trois zones locales vues par Pro Git.** *Working Directory* = répertoire de travail ; *Staging Area* = index ; *.git directory* = dépôt local. *Stage Fixes* correspond à `git add`, *Commit* à `git commit`, *Checkout the project* à la récupération d'une version dans le répertoire de travail.

### 4. Les commandes de base

| Commande | Rôle |
| --- | --- |
| `git config --global user.name "Nom"` | Se présenter une fois pour toutes (avec `user.email`) |
| `git clone URL` | Copier un dépôt GitHub sur son ordinateur (la première fois) |
| `git init` | Créer un dépôt dans un dossier existant |
| `git status` | Voir l'état des fichiers : modifiés, indexés, non suivis |
| `git add fichier` | Mettre un fichier dans l'index (`git add .` : tous les fichiers) |
| `git commit -m "message"` | Enregistrer une version avec un message |
| `git log --oneline` | Afficher l'historique, un commit par ligne |
| `git diff` | Voir les lignes modifiées depuis le dernier commit |
| `git push` | Envoyer ses commits sur GitHub |
| `git pull` | Récupérer les commits des autres depuis GitHub |

![Cycle de vie de l'état d'un fichier (Pro Git)](img/s12_6.png)

**Ce que dit `git status` (Pro Git).** Un fichier peut être *Untracked* (non suivi : Git ne le connaît pas), *Unmodified* (identique au dernier commit), *Modified* (modifié, pas encore indexé) ou *Staged* (indexé, prêt pour le commit). *Add the file* = `git add` d'un nouveau fichier, *Edit the file* = modifier, *Stage the file* = `git add`, *Commit* = `git commit` : le fichier redevient *Unmodified*.

**Un bon message de commit** dit ce que fait la version, à l'infinitif, en une ligne : *Ajouter la lecture du capteur de vent*. À éviter : *modif*, *ça marche*, *aaa*. Règle : un commit = une modification qui a un sens, et le code compile.

### 5. Les branches

Une **branche** est une ligne de travail séparée. La branche principale s'appelle `main` : elle contient toujours une version qui fonctionne. Pour une nouvelle fonctionnalité, on crée une branche, on y fait ses commits sans gêner les autres, puis on la **fusionne** (merge) dans `main` quand elle est terminée.

![Une branche isole un travail, la fusion le ramène dans main (une branche créée depuis main, deux commits, puis une fusion)](img/s12_7.png)

**Lire le schéma.** Le temps va de gauche à droite. Après C2, on crée la branche `affichage` ; C3 et C4 sont faits sur cette branche, `main` ne les voit pas. La fusion crée C5, qui réunit les deux lignes : `main` contient maintenant tout le travail.

![Commit de fusion (Pro Git)](img/s12_8.png)

**La même idée dans Pro Git.** La branche `iss53` (correction d'un ticket) part de C2 et contient C3 et C5. Pendant ce temps, `master` (ancien nom de `main`) avance avec C4. La fusion crée C6, un commit qui a deux parents (C4 et C5). Dans Pro Git, les flèches pointent vers le commit parent, c'est-à-dire vers le passé.

| Commande | Rôle |
| --- | --- |
| `git branch` | Lister les branches (la branche courante est marquée \*) |
| `git switch -c nom` | Créer une branche et se placer dessus |
| `git switch nom` | Changer de branche |
| `git merge nom` | Fusionner la branche `nom` dans la branche courante |

### 6. Travailler à plusieurs avec GitHub

1. Chacun clone le dépôt (`git clone`).
2. Chacun crée sa branche pour sa tâche (`git switch -c affichage`).
3. Il fait ses commits, puis pousse sa branche (`git push -u origin affichage`).
4. Sur GitHub, il ouvre une **pull request** : une demande de fusion de sa branche dans `main`.
5. Un camarade relit le code, commente, puis accepte la fusion.
6. Tout le monde fait `git pull` sur `main` pour récupérer la nouvelle version.

![Ouverture d'une pull request sur GitHub (Pro Git)](img/s12_9.png)

**Une pull request sur GitHub (Pro Git).** En haut, la branche à fusionner et la branche cible ; le titre et la description expliquent la modification ; *Able to merge* indique qu'il n'y a pas de conflit ; en bas, les lignes supprimées (en rouge) et ajoutées (en vert) que le relecteur va vérifier avant de cliquer sur *Create pull request*, puis sur *Merge*.

**Le conflit.** Si deux personnes ont modifié les **mêmes lignes** d'un fichier, Git ne peut pas choisir : il signale un conflit et marque la zone dans le fichier.

```
<<<<<<< HEAD
const int VITESSE_MAX = 3;
=======
const int VITESSE_MAX = 4;
>>>>>>> affichage
```

Entre `<<<<<<<` et `=======` : la version de la branche courante. Entre `=======` et `>>>>>>>` : la version de l'autre branche. Pour résoudre : on garde la bonne version (après en avoir parlé avec le camarade), on **supprime les trois lignes de marqueurs**, puis `git add` et `git commit`.

**Le fichier .gitignore** liste ce que Git ne doit pas suivre : fichiers compilés (`*.o`, `*.exe`), dossiers de build, mots de passe et clés. On ne pousse jamais un secret sur GitHub.

### 7. Git et GitHub dans un projet agile Scrum

Dans un projet Scrum, le produit avance par **incréments** : à la fin de chaque sprint, l'équipe livre une version qui fonctionne. Git garde la trace de chaque incrément, et GitHub sert d'outil de suivi à toute l'équipe : backlog, tableau Kanban, relecture du code.

![Chaque sprint livre un incrément, marqué par un tag sur main (trois sprints, une branche par user story, un tag par incrément)](img/s12_10.png)

**Lire le schéma.** Pendant un sprint, chaque user story est développée sur sa propre branche. Quand elle respecte la Definition of Done, elle est fusionnée dans `main` par une pull request. À la fin du sprint, `main` contient l'incrément : on le marque d'un tag (v0.1, v0.2…) et c'est cette version qu'on montre en revue de sprint. La v1.0 est la première version livrée au client ; ensuite commence la maintenance (partie 1).

| Dans Scrum | Avec Git et GitHub |
| --- | --- |
| Backlog produit (user stories) | Les **issues** GitHub, une par user story, classées par priorité |
| Sprint backlog et Kanban | **GitHub Projects** : colonnes À faire, En cours, À valider, Terminé |
| Une user story en cours | Une **branche** à son nom : `us-12-affichage-vitesse` |
| Daily | Chacun dit sur quelle branche il avance ; on regarde les pull requests qui attendent une relecture |
| Definition of Done | Pull request relue par un camarade, code qui compile et testé, fusionnée dans `main` |
| Incrément | L'état de `main` à la fin du sprint, marqué par un **tag** |
| Revue de sprint | Démonstration à partir de `main`, jamais depuis une branche en cours |
| Rétrospective | L'historique (commits, pull requests restées longtemps ouvertes) montre ce qui a bloqué |

**Le parcours d'une user story**

1. Le Product Owner écrit la story dans une issue : *#12 En tant que skipper, je veux voir la vitesse en nœuds afin d'adapter les voiles.*
2. Au sprint planning, l'équipe la place dans la colonne À faire du sprint.
3. Un développeur la prend : `git switch -c us-12-affichage-vitesse`. La carte passe dans En cours.
4. Il fait ses commits, puis `git push -u origin us-12-affichage-vitesse` et ouvre une pull request « Closes #12 ». La carte passe dans À valider.
5. Un camarade relit, demande une correction si besoin, puis fusionne. L'issue #12 se ferme toute seule et la carte passe dans Terminé.
6. En fin de sprint : `git tag v0.2` puis `git push --tags`. L'incrément est prêt pour la revue.

Une story qui n'est pas terminée à la fin du sprint reste sur sa branche : elle n'entre pas dans l'incrément, et `main` reste une version qui fonctionne.

### À retenir

add → commit → push : on prépare, on enregistre, on partage. Une branche par tâche, une pull request pour fusionner dans `main`, et `git status` dès qu'on doute.

### Pour aller plus loin

- **Pro Git**, le livre de référence sur Git, gratuit et en français : [git-scm.com/book/fr/v2](https://git-scm.com/book/fr/v2). Chapitres conseillés : 1 (Démarrage rapide), 2 (Les bases de Git), 3 (Les branches avec Git).
- **GitHub**, pour créer son compte et ses dépôts : [github.com](https://github.com)
- **Documentation GitHub en français** (dépôts, pull requests, issues, Projects) : [docs.github.com/fr](https://docs.github.com/fr)
- **GitHub Skills**, des exercices guidés directement sur GitHub : [skills.github.com](https://skills.github.com)

*Les illustrations marquées « Pro Git » sont extraites du livre Pro Git de Scott Chacon et Ben Straub, sous licence Creative Commons BY-NC-SA 3.0.*


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d’exercices élève imprimée, en binôme. Les réponses sont corrigées au tableau.

**Exercice 12.1 — Remettre les commandes dans l'ordre (4 min)** Tom doit récupérer le dépôt de son équipe, corriger le fichier `capteur.cpp`, puis partager sa correction. Numéroter les actions dans le bon ordre.

- `git push`
- `git commit -m "Corriger le calcul de la vitesse"`
- `git clone https://github.com/equipe/bernick.git`
- Modifier `capteur.cpp` dans l'éditeur
- `git add capteur.cpp`
- `git status` (pour vérifier ce qui a changé)

**Exercice 12.2 — Où est la modification ? (5 min)** Pour chaque étape, indiquer dans quelle zone se trouve la dernière version de `capteur.cpp` : répertoire de travail, index, dépôt local ou GitHub.

1. Tom modifie `capteur.cpp` et enregistre le fichier.
2. Tom tape `git add capteur.cpp`.
3. Tom tape `git commit -m "Corriger le calcul de la vitesse"`.
4. Tom tape `git push`.
5. Question : Tom éteint son ordinateur juste après l'étape 3. Sa camarade Léa tape `git pull`. Récupère-t-elle la correction ? Pourquoi ?

**Exercice 12.3 — Résoudre un conflit (5 min)** Après `git merge reglages`, Git affiche un conflit dans `manta.cpp` :

```
<<<<<<< HEAD
const int DUREE_TRAIT = 30; // minutes
=======
const int DUREE_TRAIT = 20; // minutes
>>>>>>> reglages
```

Le protocole de la mission impose des traits de filet de 30 minutes. (a) Pourquoi Git n'a-t-il pas pu fusionner seul ? (b) Écrire le contenu de ces lignes une fois le conflit résolu. (c) Écrire les deux commandes qui terminent la fusion.
