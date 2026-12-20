# Séance 3 — Diagramme de contexte


## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait dessiner un diagramme de contexte correct : le système en boîte noire, les seuls éléments en contact direct, des associations nommées sans flèche.

**Prérequis** : séance 2. **Matériel** : tableau, fiche d’exercices élève imprimée, fiche de présentation du tableau de bord du Bernick (sujet des exercices).

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–12 min | Cours | Rôle, contenu, notation, règles, démarche |
| 12–17 min | Exemple guidé | Contexte du distributeur de billets, construit avec la classe au tableau |
| 17–22 min | Exercice 3.1 | Qui touche le tableau de bord ? |
| 22–37 min | Exercice 3.2 | Compléter le contexte du tableau de bord sur la fiche élève |
| 37–47 min | Correction | Un binôme dessine au tableau, la classe corrige avec les règles |
| 47–55 min | Exercice 3.3 | Trouver les erreurs d'un contexte mal fait |
| 55–60 min | Correction | Au tableau |

## Cours

### 1. À quoi sert le diagramme de contexte ?

C'est le **premier diagramme** de l'analyse. Il délimite le système : il montre **ce qui est dedans** (le système, vu comme une boîte noire) et **tout ce qui interagit avec lui** depuis l'extérieur. Il répond à la question : « Avec qui et avec quoi le système est-il en contact ? »

Il n'est pas un diagramme officiel de SysML : on le dessine avec un diagramme de blocs (bdd).

### 2. Ce qu'on y met

| Élément | Ce que c'est | Notation | Exemple (distributeur de billets) |
| --- | --- | --- | --- |
| Système | Ce qu'on étudie, vu de l'extérieur | Rectangle «system» au centre | Distributeur de billets |
| Acteur humain | Un rôle joué par une personne | Bonhomme, nommé par le rôle | Client, technicien |
| Système externe | Un autre système en contact | Rectangle «external» | Serveur de la banque |
| Environnement | Le milieu physique qui agit sur le système | Rectangle «external» | Pluie et froid pour un distributeur en façade |
| Association | Le contact entre le système et un élément | **Trait plein, sans flèche**, avec un nom | « autorise le retrait » |

### 3. Les règles

1. **Contact direct seulement** : si un élément passe par un intermédiaire, il n'apparaît pas.
2. **Boîte noire** : on ne dessine rien à l'intérieur du système (pas de carte, pas de logiciel).
3. **Pas de flèche** sur les associations ; on écrit ce qui est échangé.
4. Un acteur est un **rôle**, jamais une personne (« Client », pas « Pierre »).
5. Un seul système au centre.

### 4. La démarche en 4 étapes

1. Lire le cahier des charges et souligner tout ce qui touche le système.
2. Pour chaque élément : est-il en contact direct ? Si non, le barrer.
3. Classer : acteur humain, système externe, environnement.
4. Dessiner, puis nommer chaque association par ce qui est échangé.

### 5. Exemple guidé : le distributeur de billets

Construit au tableau avec la classe.

- Système : `«system» Distributeur de billets`.
- Acteurs : **Client** (« insère sa carte, retire des billets »), **Technicien** (« entretient, répare »), **Convoyeur de fonds** (« recharge les billets »).
- Systèmes externes : **Serveur de la banque** (« autorise le retrait »), **Réseau électrique** (« alimente »).
- Pas dans le contexte : la banque du client (elle passe par le serveur), le commerçant d'à côté.

![Le distributeur touche 3 acteurs et 2 systèmes externes (diagramme de contexte du distributeur de billets)](img/s03_1.png)

### 6. Erreurs fréquentes

- Dessiner des flèches au lieu de traits.
- Mettre des composants internes autour du système.
- Ajouter des éléments qui ne touchent pas le système.
- Oublier l'environnement physique.
- Laisser des associations sans nom.

### À retenir

Boîte noire au centre, contact direct seulement, traits sans flèche nommés par l'échange, acteurs = rôles.


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

**Rappel du système.** Le tableau de bord du Bernick, à la table à cartes, reçoit position, cap, vitesse, vent et profondeur des instruments par le bus NMEA 2000, la température et la salinité de la sonde océanographique, la tension et le courant du moniteur de batteries. L'équipier de quart consulte la navigation et acquitte les alarmes ; le chef de bord règle les seuils et valide le rapport quotidien, envoyé à terre par le réseau satellite Iridium ; le coordinateur scientifique saisit ses prélèvements de microplastiques faits avec un filet manta. À terre, le serveur de l'association publie un site consulté par les classes partenaires et les sponsors. Le tableau de bord vit dans un air humide et salé, avec du roulis et du froid au Groenland.

**Exercice 3.1 — Qui touche le tableau de bord ? (5 min)** Pour chaque élément, dire s'il est en contact direct avec le tableau de bord, et si oui sa nature (acteur humain, système externe, environnement).

Chef de bord · équipier de quart · coordinateur scientifique · classes partenaires · instruments NMEA 2000 · sonde océanographique · moniteur de batteries · réseau satellite Iridium · serveur de l'association · filet manta · air humide et salé · sponsors.

**Exercice 3.2 — Contexte du tableau de bord (15 min)** Sur la fiche élève, compléter le diagramme de contexte préparé : nom des acteurs, mot-clé et nom des éléments externes, traits vers le système. Nommer chaque association.

**Exercice 3.3 — Trouver les erreurs (7 min)** Un binôme a rendu ce contexte. Trouver les 5 erreurs et les corriger.

1. Les associations sont des flèches qui partent du tableau de bord vers chaque acteur.
2. Un rectangle « Raspberry Pi » est relié au tableau de bord.
3. Les classes partenaires sont reliées au tableau de bord.
4. L'acteur s'appelle « Pierre ».
5. Le réseau Iridium est relié par un trait sans nom.
