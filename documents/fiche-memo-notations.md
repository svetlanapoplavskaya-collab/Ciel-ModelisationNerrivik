# Fiche mémo — Notations SysML et UML

BTS CIEL 1re année · Mission Nerrivik · exemples tirés du tableau de bord du Bernick

## Les règles à connaître par cœur

|                   |                                                                                                                                                                                                                                              |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Trait plein       | Lien structurel ou de communication : association, composition, connecteur, lien de déploiement, message.                                                                                                                                    |
| Trait pointillé   | Dépendance stéréotypée : «include», «extend», «deriveReqt», «refine», «satisfy», «verify», «trace», «deploy», «use», réalisation ; retour de message.                                                                                        |
| Triangle creux ▷  | Héritage / généralisation (trait plein) ou réalisation d'interface (pointillé). Pointe vers le parent.                                                                                                                                       |
| Losange plein ◆   | Composition, côté tout. La partie disparaît avec le tout.                                                                                                                                                                                    |
| Losange vide ◇    | Agrégation, côté ensemble. L'élément peut exister seul.                                                                                                                                                                                      |
| ⊕                 | Contenance d'exigences, côté exigence mère.                                                                                                                                                                                                  |
| Tête pleine ▶     | Message synchrone (séquence), flux d'énergie, de donnée ou de matière (IBD).                                                                                                                                                                 |
| Tête ouverte \>   | Dépendance, retour, message asynchrone, transition d'état.                                                                                                                                                                                   |
| Pas de flèche     | Association acteur–cas, association de contexte, lien de communication du déploiement.                                                                                                                                                       |
| Sens de la flèche | **Elle part de l'élément qui dépend, précise, hérite ou est dérivé**, et pointe vers celui dont il dépend : cas de base → inclus ; optionnel → base ; dérivée → source ; cas → exigence (refine) ; bloc → exigence (satisfy) ; fille → mère. |
| «mot-clé»         | Toujours entre guillemets « » : «system», «block», «requirement», «include», «extend», «deriveReqt», «refine», «satisfy», «verify», «device», «executionEnvironment», «artifact», «constraint», «interface».                                 |

## Vocabulaire

### Modélisation

| Terme                           | Définition                                                                                                                | Exemple                                        |
|---------------------------------|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|
| **Modèle**                      | Représentation simplifiée d'un système, faite de diagrammes cohérents entre eux.                                          | *Le projet Visual Paradigm du binôme*          |
| **Système**                     | Ensemble d'éléments qui interagissent pour rendre un service ; on l'étudie à l'intérieur de sa frontière.                 | *Le tableau de bord du Bernick*                |
| **Frontière**                   | Limite entre ce qui fait partie du système et ce qui lui est extérieur.                                                   | *La tablette est hors frontière*               |
| **Boîte noire / boîte blanche** | Boîte noire : on regarde ce que fait le système sans voir l'intérieur. Boîte blanche : on montre sa constitution interne. | *Contexte = boîte noire ; IBD = boîte blanche* |
| **Stéréotype**                  | Mot-clé entre guillemets « » qui précise la nature d'un élément ou d'une relation.                                        | *«block», «include»*                           |
| **Multiplicité**                | Nombre d'éléments possibles à une extrémité d'une relation : 1, 0..1, \*, 1..\*.                                          | *Bouton : 2*                                   |
| **Traçabilité**                 | Capacité à relier chaque exigence aux éléments qui la précisent, la réalisent et la vérifient.                            | *Matrice REQ × UC × blocs*                     |
| **Cohérence**                   | Un même élément porte le même nom et le même rôle dans tous les diagrammes.                                               | *« Équipier de quart » partout*                |

### Besoin et exigences

| Terme                               | Définition                                                                              | Exemple                          |
|-------------------------------------|-----------------------------------------------------------------------------------------|----------------------------------|
| **Besoin**                          | Ce que l'utilisateur ou le client attend, exprimé avec ses mots.                        | *« Voir la profondeur la nuit »* |
| **Exigence**                        | Phrase vérifiable « Le système doit… », avec un identifiant ; dit quoi, jamais comment. | *REQ-07 : rafraîchir 1 fois/s*   |
| **Exigence fonctionnelle (F)**      | Service que le système doit rendre.                                                     | *Afficher la position*           |
| **Exigence non fonctionnelle (NF)** | Performance ou contrainte chiffrée : énergie, environnement, sécurité, coût, délai.     | *Moins de 10 W*                  |
| **Solution technique**              | Choix de réalisation ; n'a pas sa place dans une exigence.                              | *« Utiliser un Raspberry Pi »*   |
| **Critère d'acceptation**           | Condition à remplir pour qu'un livrable ou une exigence soit accepté.                   | *« 7 UC minimum »*               |

### Cas d'utilisation

| Terme                             | Définition                                                                        | Exemple                       |
|-----------------------------------|-----------------------------------------------------------------------------------|-------------------------------|
| **Acteur**                        | Rôle joué par une personne ou un système extérieur qui interagit avec le système. | *Coordinateur scientifique*   |
| **Acteur principal / secondaire** | Le principal déclenche le cas ; le secondaire est sollicité par le système.       | *Équipier / Instruments NMEA* |
| **Cas d'utilisation**             | Service rendu à un acteur, avec un résultat observable ; verbe à l'infinitif.     | *Acquitter une alarme*        |
| **Scénario nominal**              | Déroulement normal, étape par étape, sans problème.                               | *Étapes 1 à 9 de la fiche*    |
| **Scénario alternatif**           | Variante qui revient ensuite au scénario nominal.                                 | *5a : vitesse \> 3 nœuds*     |
| **Exception**                     | Problème qui termine le cas de façon anormale ou dégradée.                        | *3a : GPS indisponible*       |
| **Précondition / postcondition**  | État du système avant le début / après la fin du cas.                             | *Une alarme est active*       |
| **Point d'extension**             | Endroit et condition où un cas «extend» peut s'ajouter au cas de base.            | *Demande d'export*            |

### Structure

| Terme                         | Définition                                                                       | Exemple                 |
|-------------------------------|----------------------------------------------------------------------------------|-------------------------|
| **Bloc**                      | Élément de structure SysML : matériel, logiciel, humain ou donnée.               | *UniteCentrale*         |
| **Part**                      | Utilisation d'un bloc à l'intérieur d'un autre, notée « :NomDuBloc » dans l'IBD. | *:Buzzer*               |
| **Port**                      | Point d'entrée ou de sortie d'un bloc par lequel passent les flux.               | *Port USB*              |
| **Connecteur**                | Liaison entre deux ports dans l'IBD.                                             | *Câble HDMI*            |
| **Flux**                      | Ce qui circule : énergie (E), donnée ou information (D), matière (M).            | *E : 5 V ; M : eau*     |
| **Valeur (value)**            | Propriété chiffrée d'un bloc, avec son unité.                                    | *capacite : Ah = 2*     |
| **Composition**               | Relation tout-partie forte : la partie n'existe pas sans le tout.                | *TableauDeBord ◆ Ecran* |
| **Héritage / généralisation** | Un élément spécialisé reprend tout ce que définit un élément général.            | *SondeOcean → Capteur*  |

### Comportement et déploiement

| Terme                              | Définition                                                                                 | Exemple                     |
|------------------------------------|--------------------------------------------------------------------------------------------|-----------------------------|
| **Ligne de vie**                   | Participant d'un diagramme de séquence, avec son trait vertical (le temps).                | *:UniteCentrale*            |
| **Message synchrone / asynchrone** | Synchrone : l'émetteur attend la réponse. Asynchrone : il n'attend pas.                    | *lirePosition() / alerte()* |
| **Garde**                          | Condition entre crochets qui autorise une transition ou une branche.                       | *\[tension \< 11,8 V\]*     |
| **État**                           | Situation stable du système pendant laquelle il fait quelque chose ou attend un événement. | *Mouillage*                 |
| **Transition**                     | Passage d'un état à un autre : événement \[garde\] / action.                               | *acquitter / couperSon()*   |
| **Nœud**                           | Matériel (device) ou environnement d'exécution où le logiciel s'exécute.                   | *Raspberry Pi 5*            |
| **Artefact**                       | Fichier déployé sur un nœud : programme, base de données, page web.                        | *journal.db*                |
| **Protocole**                      | Règles d'échange sur un lien de communication.                                             | *HTTP, Iridium SBD*         |

### Gestion de projet et Scrum

| Terme                           | Définition                                                                                     | Exemple                            |
|---------------------------------|------------------------------------------------------------------------------------------------|------------------------------------|
| **Cycle en V**                  | Démarche séquentielle : spécification et conception en descente, tests et recette en remontée. | *Certification d'un câblage*       |
| **Recette**                     | Vérification finale, avec le client, que le produit respecte les exigences.                    | *PV de recette*                    |
| **Scrum**                       | Cadre agile : on livre par incréments courts et on ajuste à chaque revue.                      | *5 sprints de 2 séances*           |
| **Product Owner**               | Porte le besoin du client, priorise le backlog, accepte les livrables.                         | *L'enseignante*                    |
| **Scrum Master**                | Fait respecter le cadre, anime les rituels, aide à lever les blocages.                         | *Un membre du binôme*              |
| **Backlog produit**             | Liste priorisée de tout ce qu'il faut produire (user stories).                                 | *NER-01 à NER-15*                  |
| **Backlog de sprint**           | Items choisis pour le sprint, découpés en tâches.                                              | *NER-07, NER-08, NER-12*           |
| **User story**                  | « En tant que… je veux… afin de… » : un besoin vu par un utilisateur.                          | *NER-05*                           |
| **Sprint / incrément**          | Période fixe de travail / résultat utilisable produit pendant le sprint.                       | *Sprint 3 : BDD, IBD, déploiement* |
| **Daily, revue, rétrospective** | Point quotidien de 3 min ; démonstration au PO ; amélioration de la façon de travailler.       | *Continuer / Arrêter / Commencer*  |
| **Definition of Done**          | Liste de critères pour qu'un item soit vraiment « Terminé ».                                   | *Relu, exporté, cohérent*          |
| **Kanban**                      | Tableau de colonnes (À faire, En cours, À valider, Terminé) qui montre l'avancement.           | *GitHub Projects*                  |
| **MoSCoW**                      | Priorités : Must (obligatoire), Should (important), Could (bonus), Won't (pas cette fois).     | *Classes = Could*                  |
| **Burndown**                    | Courbe des points restant à faire, séance après séance.                                        | *43 → 0 points*                    |

## Panorama de tous les diagrammes SysML et UML

| Diagramme                          | Langage                           | Famille                                | Rôle : à quoi il sert                                                               | Point de vue                          | Statique / dynamique      | Phase                                      | Dans la séquence | Exemple (tableau de bord)                     |
|------------------------------------|-----------------------------------|----------------------------------------|-------------------------------------------------------------------------------------|---------------------------------------|---------------------------|--------------------------------------------|------------------|-----------------------------------------------|
| Contexte                           | SysML (BDD ou IBD de contexte)    | Structure                              | Délimiter le système et montrer tout ce qui est en contact direct avec lui          | Fonctionnel externe (frontière)       | Statique                  | Analyse du besoin                          | Prioritaire      | Tableau de bord + équipage, capteurs, Iridium |
| Exigences (req)                    | SysML                             | Exigences                              | Lister ce que le système doit faire et respecter, et relier ces exigences au modèle | Fonctionnel et non fonctionnel        | Statique                  | Analyse du besoin                          | Prioritaire      | REQ-01 navigation, REQ-08 \< 10 W             |
| Cas d'utilisation (uc)             | SysML et UML                      | Exigences (SysML) / Comportement (UML) | Montrer les services rendus aux acteurs                                             | Fonctionnel                           | Statique (vue d'ensemble) | Analyse du besoin                          | Prioritaire      | Saisir un prélèvement                         |
| Description d'un cas d'utilisation | Texte (pas un diagramme)          | Exigences                              | Détailler le scénario nominal, les alternatifs et les exceptions                    | Fonctionnel                           | Dynamique                 | Analyse du besoin                          | Prioritaire      | Fiche « Saisir un prélèvement »               |
| Définition de blocs (bdd)          | SysML (≈ classes UML)             | Structure                              | Décomposer le système en blocs, avec multiplicités et valeurs                       | Structurel (organique)                | Statique                  | Conception générale                        | Prioritaire      | TableauDeBord ◆ UniteCentrale…                |
| Blocs internes (ibd)               | SysML (≈ structure composite UML) | Structure                              | Montrer les connexions internes : ports, connecteurs, flux E / D / M                | Structurel + flux                     | Statique                  | Conception générale et détaillée           | Prioritaire      | Passerelle → UniteCentrale (USB)              |
| Déploiement                        | UML                               | Structure                              | Répartir les logiciels sur les matériels et décrire le réseau                       | Structurel (architecture technique)   | Statique                  | Conception (architecture technique)        | Prioritaire      | Raspberry Pi, tablette, serveur à terre       |
| Paquetages (pkg)                   | SysML et UML                      | Structure                              | Ranger le modèle en dossiers                                                        | Organisation du modèle                | Statique                  | Toutes phases                              | Aperçu           | Exigences / Structure / Comportement          |
| Paramétrique (par)                 | SysML                             | Structure                              | Relier des grandeurs par des équations (contraintes physiques)                      | Non fonctionnel (performances)        | Statique                  | Conception, vérification                   | Complément       | t = E / P (autonomie)                         |
| Séquence (sd)                      | SysML et UML                      | Comportement (interaction)             | Montrer les messages échangés dans le temps pour un scénario                        | Fonctionnel                           | Dynamique                 | Analyse (séquence système) puis conception | Complément       | Saisir un prélèvement                         |
| Activité (act)                     | SysML et UML                      | Comportement                           | Montrer l'enchaînement des actions, décisions, parallélismes                        | Fonctionnel                           | Dynamique                 | Analyse et conception                      | Complément       | Envoyer le rapport quotidien                  |
| États-transitions (stm)            | SysML et UML                      | Comportement                           | Montrer les modes du système et les événements qui les font changer                 | Fonctionnel                           | Dynamique                 | Conception                                 | Complément       | Navigation, Mouillage, Alarme                 |
| Classes                            | UML                               | Structure                              | Décrire la structure du logiciel : classes, attributs, méthodes, relations          | Structurel (logiciel)                 | Statique                  | Conception détaillée                       | Complément       | Capteur, Mesure, Journal                      |
| Objets                             | UML                               | Structure                              | Montrer des instances et leurs valeurs à un instant donné                           | Structurel                            | Statique                  | Conception (validation)                    | Non traité       | m1 : Mesure = 12,4 V                          |
| Composants                         | UML                               | Structure                              | Découper le logiciel en composants reliés par des interfaces                        | Structurel (logiciel)                 | Statique                  | Conception générale                        | Non traité       | Acquisition, ServeurWeb, Transmission         |
| Structure composite                | UML                               | Structure                              | Montrer l'organisation interne d'une classe (équivalent de l'IBD)                   | Structurel                            | Statique                  | Conception détaillée                       | Non traité       | —                                             |
| Profils                            | UML                               | Structure                              | Étendre UML avec des stéréotypes (SysML est un profil d'UML)                        | —                                     | Statique                  | Outillage                                  | Non traité       | «block», «requirement»                        |
| Communication                      | UML                               | Interaction                            | Montrer les messages numérotés entre objets reliés                                  | Fonctionnel                           | Dynamique                 | Conception                                 | Non traité       | 1: lire(), 2: enregistrer()                   |
| Vue globale d'interaction          | UML                               | Interaction                            | Enchaîner plusieurs diagrammes de séquence comme une activité                       | Fonctionnel                           | Dynamique                 | Conception                                 | Non traité       | —                                             |
| Temps (timing)                     | UML                               | Interaction                            | Montrer l'évolution des états au fil du temps et les délais                         | Fonctionnel + non fonctionnel (temps) | Dynamique                 | Conception détaillée                       | Non traité       | Buzzer actif 30 min après le début            |

**Lecture.** Point de vue fonctionnel = *ce que fait* le système ; structurel (organique) = *de quoi il est fait* ; non fonctionnel = performances et contraintes chiffrées. Statique = ne dépend pas du temps ; dynamique = montre une évolution dans le temps. SysML compte 9 diagrammes (req, uc, bdd, ibd, pkg, par, sd, act, stm) ; UML 2 en compte 14. Le diagramme de contexte n'est pas un diagramme officiel : on le dessine avec un BDD ou un IBD. Lignes grisées = livrables prioritaires du projet.

## Diagramme de contexte (SysML, sous forme de BDD) prioritaire

| Symbole                                 | Nom               | Règle de notation                                                                       | Exemple (tableau de bord)       |
|-----------------------------------------|-------------------|-----------------------------------------------------------------------------------------|---------------------------------|
| ![](img/fiche-memo-notations_svg01.png) | Système étudié    | Bloc stéréotypé «system», au centre ; boîte noire.                                      | Tableau de bord du Bernick      |
| ![](img/fiche-memo-notations_svg02.png) | Acteur humain     | Bonhomme, nommé par son rôle (pas une personne).                                        | Équipier de quart, chef de bord |
| ![](img/fiche-memo-notations_svg03.png) | Élément extérieur | Bloc «external» : autre système, environnement, matière.                                | Réseau Iridium, milieu marin    |
| ![](img/fiche-memo-notations_svg04.png) | Association       | Trait plein **sans flèche**, nommé par ce qui est échangé. Seulement si contact direct. | « fournissent position, cap »   |

## Diagramme des exigences (req) prioritaire

| Symbole                                 | Nom                  | Règle de notation                                                              | Exemple (tableau de bord) |
|-----------------------------------------|----------------------|--------------------------------------------------------------------------------|---------------------------|
| ![](img/fiche-memo-notations_svg05.png) | Exigence             | Rectangle «requirement» : identifiant + texte vérifiable « Le système doit… ». | REQ-08 : moins de 10 W    |
| ![](img/fiche-memo-notations_svg06.png) | Contenance (contain) | Trait plein, **⊕ du côté de l'exigence mère**. Décompose une exigence.         | REQ-00 ⊕ REQ-01…REQ-12    |
| ![](img/fiche-memo-notations_svg07.png) | deriveReqt           | **Pointillé**, flèche ouverte **de l'exigence dérivée vers la source**.        | REQ-07 → REQ-01           |
| ![](img/fiche-memo-notations_svg08.png) | refine               | Pointillé, **du cas d'utilisation vers l'exigence** qu'il précise.             | UC5 → REQ-04              |
| ![](img/fiche-memo-notations_svg09.png) | satisfy              | Pointillé, **du bloc vers l'exigence** qu'il réalise.                          | ModemIridium → REQ-06     |
| ![](img/fiche-memo-notations_svg10.png) | verify               | Pointillé, **du cas de test vers l'exigence** vérifiée.                        | Test T3 → REQ-08          |
| ![](img/fiche-memo-notations_svg11.png) | trace                | Pointillé : lien de traçabilité général, sans sens précis.                     | Document → REQ-09         |

## Diagramme des cas d'utilisation (uc) prioritaire

| Symbole                                 | Nom                      | Règle de notation                                                                                        | Exemple (tableau de bord)                |
|-----------------------------------------|--------------------------|----------------------------------------------------------------------------------------------------------|------------------------------------------|
| ![](img/fiche-memo-notations_svg12.png) | Cas d'utilisation        | Ellipse, **verbe à l'infinitif** : un service rendu à un acteur (pas une fonction technique).            | Saisir un prélèvement                    |
| ![](img/fiche-memo-notations_svg13.png) | Frontière du système     | Rectangle nommé ; les cas dedans, **les acteurs dehors**.                                                | Tableau de bord                          |
| ![](img/fiche-memo-notations_svg14.png) | Association              | Trait plein **sans flèche** entre acteur et cas. Principal à gauche, secondaire à droite.                | Équipier — Acquitter une alarme          |
| ![](img/fiche-memo-notations_svg15.png) | «include»                | Pointillé, flèche ouverte **du cas de base vers le cas inclus** ; toujours exécuté.                      | Saisir un prélèvement → S'authentifier   |
| ![](img/fiche-memo-notations_svg16.png) | «extend»                 | Pointillé, flèche ouverte **du cas optionnel vers le cas de base** ; sous condition (point d'extension). | Exporter en CSV → Consulter l'historique |
| ![](img/fiche-memo-notations_svg17.png) | Généralisation d'acteurs | Trait plein, **triangle creux vers l'acteur général** ; le spécialisé hérite de ses cas.                 | Chef de bord → Équipier                  |

## Diagramme de définition de blocs (bdd) prioritaire

| Symbole                                 | Nom                       | Règle de notation                                                                                         | Exemple (tableau de bord)     |
|-----------------------------------------|---------------------------|-----------------------------------------------------------------------------------------------------------|-------------------------------|
| ![](img/fiche-memo-notations_svg18.png) | Bloc                      | Rectangle «block» avec compartiments : values (valeurs chiffrées avec unité), parts, operations.          | UniteCentrale, conso : W = 5  |
| ![](img/fiche-memo-notations_svg19.png) | Composition               | Trait plein, **losange plein côté tout** ; multiplicité côté partie. La partie n'existe pas sans le tout. | TableauDeBord ◆— EcranTactile |
| ![](img/fiche-memo-notations_svg20.png) | Agrégation (rare)         | Trait plein, **losange vide côté ensemble** ; l'élément peut exister seul.                                | Flotte ◇— Bateau              |
| ![](img/fiche-memo-notations_svg21.png) | Généralisation (héritage) | Trait plein, **triangle creux vers le bloc parent**.                                                      | CapteurNMEA → Capteur         |
| ![](img/fiche-memo-notations_svg22.png) | Multiplicités             | Écrites près du bloc concerné, côté partie pour une composition.                                          | Bouton : 2                    |

## Diagramme de blocs internes (ibd) prioritaire

| Symbole                                 | Nom                | Règle de notation                                                                                                                  | Exemple (tableau de bord)     |
|-----------------------------------------|--------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| ![](img/fiche-memo-notations_svg23.png) | Cadre et parts     | Cadre « ibd \[block\] Nom » ; une part = « :NomDuBloc », un bloc du BDD.                                                           | :UniteCentrale                |
| ![](img/fiche-memo-notations_svg24.png) | Port               | Petit carré sur le bord d'une part ou du cadre : point d'entrée ou de sortie.                                                      | Port USB, port 12 V           |
| ![](img/fiche-memo-notations_svg25.png) | Connecteur et flux | Connecteur = trait plein entre ports ; **flux = flèche pleine dans le sens du flux**, typé E (énergie), D (donnée) ou M (matière). | E : 5 V vers l'unité centrale |

## Diagramme de déploiement (UML) prioritaire

| Symbole                                 | Nom                       | Règle de notation                                                                            | Exemple (tableau de bord) |
|-----------------------------------------|---------------------------|----------------------------------------------------------------------------------------------|---------------------------|
| ![](img/fiche-memo-notations_svg26.png) | Nœud matériel             | Cube 3D «device».                                                                            | Raspberry Pi 5, tablette  |
| ![](img/fiche-memo-notations_svg27.png) | Environnement d'exécution | Nœud «executionEnvironment» placé dans un device : système d'exploitation, serveur logiciel. | Raspberry Pi OS, Android  |
| ![](img/fiche-memo-notations_svg28.png) | Artefact                  | Rectangle «artifact» (icône page) : fichier déployé, placé dans son nœud.                    | journal.db, serveur_web   |
| ![](img/fiche-memo-notations_svg29.png) | Lien de communication     | Trait plein **sans flèche** entre nœuds, nommé par le support / protocole.                   | Wi-Fi / HTTP, Iridium SBD |
| ![](img/fiche-memo-notations_svg30.png) | «deploy» (variante)       | Pointillé de l'artefact vers le nœud, si l'artefact est dessiné hors du nœud.                | firmware → Modem          |

## Compléments : séquence (sd) complément

| Symbole                                 | Nom                | Règle de notation                                                                                              | Exemple (tableau de bord) |
|-----------------------------------------|--------------------|----------------------------------------------------------------------------------------------------------------|---------------------------|
| ![](img/fiche-memo-notations_svg31.png) | Ligne de vie       | Rectangle « :Participant » + trait pointillé vertical ; barre d'activation pendant le traitement.              | :UniteCentrale            |
| ![](img/fiche-memo-notations_svg32.png) | Message synchrone  | **Trait plein, tête pleine** ; l'émetteur attend la réponse.                                                   | lirePosition()            |
| ![](img/fiche-memo-notations_svg33.png) | Retour             | **Pointillé, tête ouverte**, vers l'appelant.                                                                  | position                  |
| ![](img/fiche-memo-notations_svg34.png) | Message asynchrone | **Trait plein, tête ouverte** ; l'émetteur n'attend pas.                                                       | alerteVitesse()           |
| ![](img/fiche-memo-notations_svg35.png) | Fragments          | Cadre **loop \[condition\]** (répétition), **alt \[c\] / \[sinon\]** (alternative), **opt \[c\]** (optionnel). | loop \[toutes les 1 s\]   |

## Compléments : activité (act) et états-transitions (stm) complément

| Symbole                                 | Nom              | Règle de notation                                                                                                                                                    | Exemple (tableau de bord)     |
|-----------------------------------------|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------|
| ![](img/fiche-memo-notations_svg36.png) | Nœuds d'activité | Initial (rond plein), action (rectangle arrondi), décision / fusion (losange, gardes \[ \]), fork / join (barre), final (rond cerclé). Couloirs = qui fait l'action. | \[essais \< 3\]               |
| ![](img/fiche-memo-notations_svg37.png) | État             | Rectangle arrondi ; activités internes entry / do / exit.                                                                                                            | Mouillage                     |
| ![](img/fiche-memo-notations_svg38.png) | Transition       | Flèche pleine ouverte, étiquette **événement \[garde\] / action** ; temporel : after(30 min).                                                                        | acquitter \[mouillage actif\] |
| ![](img/fiche-memo-notations_svg39.png) | Initial et final | Rond plein = départ ; rond plein cerclé = fin.                                                                                                                       | —                             |

## Compléments : classes (UML) et paramétrique (par) complément

| Symbole                                 | Nom                      | Règle de notation                                                                                                                     | Exemple (tableau de bord)      |
|-----------------------------------------|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------|--------------------------------|
| ![](img/fiche-memo-notations_svg40.png) | Classe                   | 3 compartiments : nom, attributs, méthodes. Visibilité **+** public, **-** privé, **\#** protégé. Abstraite : italique ou {abstract}. | Capteur {abstract}             |
| ![](img/fiche-memo-notations_svg41.png) | Héritage                 | Trait plein, **triangle creux vers la classe mère**.                                                                                  | SondeOcean → Capteur           |
| ![](img/fiche-memo-notations_svg42.png) | Composition / agrégation | Comme en BDD : losange plein = composition, losange vide = agrégation, côté tout.                                                     | Journal ◆— Mesure              |
| ![](img/fiche-memo-notations_svg43.png) | Réalisation              | **Pointillé, triangle creux** vers l'interface implémentée.                                                                           | Ecran → «interface» Affichable |
| ![](img/fiche-memo-notations_svg44.png) | Dépendance               | Pointillé, flèche ouverte, du client vers ce qu'il utilise.                                                                           | Journal → Mesure               |
| ![](img/fiche-memo-notations_svg45.png) | Bloc de contrainte       | «constraint» avec équation entre accolades ; paramètres = petits carrés reliés aux valeurs.                                           | {t = E / P}                    |
