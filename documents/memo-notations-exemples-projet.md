# Mémo des notations SysML et UML

BTS CIEL 1re année · Chaque notation est illustrée par le modèle du tableau de bord du voilier Bernick (mission Nerrivik).

## Les règles communes à tous les diagrammes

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

## Sommaire : 13 vues du même système

| Diagramme                                        | Langage                 | Question                                                                      | Exemple dans le projet                                                    |
|--------------------------------------------------|-------------------------|-------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| **Diagramme de contexte**                        | SysML (BDD de contexte) | Avec qui et avec quoi le tableau de bord est-il en contact direct ?           | «system» Tableau de bord du Bernick                                       |
| **Diagramme des exigences (req)**                | SysML                   | Que doit faire le tableau de bord, et avec quelles contraintes chiffrées ?    | REQ-08 : consommer moins de 10 W                                          |
| **Diagramme des cas d'utilisation (uc)**         | SysML et UML            | Quels services le tableau de bord rend-il à l'équipage ?                      | Acquitter une alarme, Saisir un prélèvement                               |
| **Description textuelle d'un cas d'utilisation** | Texte (fiche)           | Comment se déroule exactement le service « Saisir un prélèvement » ?          | Fiche UC5                                                                 |
| **Diagramme d'activité (act)**                   | SysML et UML            | Dans quel ordre se font les actions de « Saisir un prélèvement » ?            | « Créer la fiche : n°, heure, position »                                  |
| **Diagramme de séquence (sd)**                   | SysML et UML            | Quels messages s'échangent quand une alarme se déclenche puis est acquittée ? | :TableauDeBord, :Instruments NMEA 2000                                    |
| **Diagramme d'états-transitions (stm)**          | SysML et UML            | Par quels états passe une alarme du tableau de bord ?                         | Surveillance, Active, Sirène, Acquittée                                   |
| **Diagramme de définition de blocs (bdd)**       | SysML                   | De quels blocs le tableau de bord est-il composé ?                            | UniteCentrale, EcranTactile, ModemIridium…                                |
| **Diagramme de blocs internes (ibd)**            | SysML                   | Comment les blocs sont-ils reliés, et quels flux circulent ?                  | :UniteCentrale, :PasserelleNMEA2000                                       |
| **Diagramme paramétrique (par)**                 | SysML                   | Le tableau de bord tient-il son budget d'énergie ?                            | e : EnergieJournaliere {E = P × 24 h}                                     |
| **Diagramme de classes (UML)**                   | UML                     | Comment le logiciel du tableau de bord est-il organisé ?                      | Alarme : - type, - etat, + acquitter()                                    |
| **Diagramme de déploiement (UML)**               | UML                     | Sur quel matériel s'exécute chaque logiciel, et par quels réseaux ?           | Raspberry Pi 5, tablette, modem Iridium, serveur à terre, PC de la classe |
| **Diagramme de paquetages (pkg) et traçabilité** | SysML                   | Comment le modèle est-il rangé, et chaque exigence est-elle couverte ?        | Structure : bdd, ibd, par                                                 |

## Diagramme de contexte

SysML (BDD de contexte)Besoin · prioritaire

**Question :** Avec qui et avec quoi le tableau de bord est-il en contact direct ?

![](img/memo-notations-exemples-projet_img01.png)

| Symbole                                           | Nom               | Règle de notation                                                                            | Dans notre projet                                                                 |
|---------------------------------------------------|-------------------|----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| ![](img/memo-notations-exemples-projet_svg01.png) | Système étudié    | Bloc «system» au centre, **boîte noire** : on ne dessine pas ses composants.                 | «system» Tableau de bord du Bernick                                               |
| ![](img/memo-notations-exemples-projet_svg02.png) | Acteur humain     | Bonhomme nommé par son **rôle**, jamais par une personne.                                    | Équipier de quart, chef de bord, coordinateur scientifique                        |
| ![](img/memo-notations-exemples-projet_svg03.png) | Élément extérieur | Bloc «external» : autre système, réseau, environnement.                                      | Instruments NMEA 2000, sonde, moniteur de batteries, réseau Iridium, milieu marin |
| ![](img/memo-notations-exemples-projet_svg04.png) | Association       | Trait plein **sans flèche**, nommé par ce qui est échangé ; seulement si **contact direct**. | Moniteur — « fournit tension, courant, charge »                                   |

Piège : le serveur de l'association, les classes et le filet manta n'apparaissent pas, car ils ne touchent pas directement le tableau de bord.

## Diagramme des exigences (req)

SysMLBesoin · prioritaire

**Question :** Que doit faire le tableau de bord, et avec quelles contraintes chiffrées ?

![](img/memo-notations-exemples-projet_img02.png)

| Symbole                                           | Nom        | Règle de notation                                                     | Dans notre projet                                                            |
|---------------------------------------------------|------------|-----------------------------------------------------------------------|------------------------------------------------------------------------------|
| ![](img/memo-notations-exemples-projet_svg05.png) | Exigence   | Rectangle «requirement» : id + texte vérifiable « Le système doit… ». | REQ-08 : consommer moins de 10 W                                             |
| ![](img/memo-notations-exemples-projet_svg06.png) | Contenance | Trait plein, **⊕ côté exigence mère**.                                | REQ-00 ⊕ REQ-01 … REQ-12                                                     |
| ![](img/memo-notations-exemples-projet_svg07.png) | deriveReqt | Pointillé, flèche ouverte **de la dérivée vers la source**.           | REQ-07 (1 rafraîchissement / s) → REQ-01 ; REQ-12 → REQ-03 ; REQ-10 → REQ-06 |
| ![](img/memo-notations-exemples-projet_svg08.png) | refine     | Pointillé, **du cas d'utilisation vers l'exigence**.                  | Saisir un prélèvement → REQ-04                                               |
| ![](img/memo-notations-exemples-projet_svg09.png) | satisfy    | Pointillé, **du bloc vers l'exigence**.                               | ModemIridium → REQ-06                                                        |
| ![](img/memo-notations-exemples-projet_svg10.png) | verify     | Pointillé, **du test vers l'exigence**.                               | Mesure au wattmètre → REQ-08                                                 |

Repère : F = fonctionnelle (REQ-01 à 06, ce que le système fait) ; NF = non fonctionnelle (REQ-07 à 12, avec un chiffre et une unité).

## Diagramme des cas d'utilisation (uc)

SysML et UMLBesoin · prioritaire

**Question :** Quels services le tableau de bord rend-il à l'équipage ?

![](img/memo-notations-exemples-projet_img03.png)

| Symbole                                           | Nom               | Règle de notation                                                         | Dans notre projet                                            |
|---------------------------------------------------|-------------------|---------------------------------------------------------------------------|--------------------------------------------------------------|
| ![](img/memo-notations-exemples-projet_svg11.png) | Cas d'utilisation | Ellipse, **verbe à l'infinitif**, un service avec un résultat observable. | Acquitter une alarme, Saisir un prélèvement                  |
| ![](img/memo-notations-exemples-projet_svg12.png) | Frontière         | Rectangle nommé : cas dedans, **acteurs dehors**.                         | « Tableau de bord du Bernick »                               |
| ![](img/memo-notations-exemples-projet_svg13.png) | Association       | Trait plein sans flèche. Principal à gauche, secondaire à droite.         | Coordinateur — Saisir un prélèvement — Instruments NMEA 2000 |
| ![](img/memo-notations-exemples-projet_svg14.png) | «include»         | Pointillé **du cas de base vers le cas inclus** ; toujours exécuté.       | Configurer les seuils → S'authentifier                       |
| ![](img/memo-notations-exemples-projet_svg15.png) | «extend»          | Pointillé **du cas optionnel vers le cas de base** ; sous condition.      | Exporter en CSV → Consulter l'historique                     |
| ![](img/memo-notations-exemples-projet_svg16.png) | Généralisation    | Trait plein, **triangle creux vers l'acteur général**.                    | Chef de bord → Équipier de quart                             |

Piège : « Lire le bus NMEA » n'est pas un cas d'utilisation, c'est une fonction technique sans acteur humain.

## Description textuelle d'un cas d'utilisation

Texte (fiche)Besoin · prioritaire

**Question :** Comment se déroule exactement le service « Saisir un prélèvement » ?

|                  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nom              | UC5 — Saisir un prélèvement                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Acteurs          | Coordinateur scientifique (principal) ; instruments NMEA 2000 (secondaire)                                                                                                                                                                                                                                                                                                                                                                                                    |
| Exigences        | REQ-03, REQ-04                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Précondition     | Le tableau de bord est en marche                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Déclencheur      | Le coordinateur choisit « Nouveau prélèvement »                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Scénario nominal | 1\. Le coordinateur choisit « Nouveau prélèvement ». 2. Le système exécute « S'authentifier ». 3. Le système crée une fiche (n°, heure, position de début). 4. Le coordinateur met le filet à l'eau et confirme le début. 5. Le système affiche la durée et la vitesse. 6. Le coordinateur confirme la fin au bout de 30 min. 7. Le système enregistre l'heure et la position de fin. 8. Le coordinateur saisit le n° de flacon et valide. 9. Le système enregistre la fiche. |
| Alternatif 5a    | Vitesse supérieure à 3 nœuds : le système affiche « Vitesse trop élevée pour le filet » ; retour en 5.                                                                                                                                                                                                                                                                                                                                                                        |
| Exception 3a     | Position GPS indisponible : le système refuse de créer la fiche ; fin du cas.                                                                                                                                                                                                                                                                                                                                                                                                 |
| Postcondition    | La fiche est enregistrée, datée et localisée                                                                                                                                                                                                                                                                                                                                                                                                                                  |

| Rubrique      | Règle d'écriture                                                                                     |
|---------------|------------------------------------------------------------------------------------------------------|
| Étapes        | Phrases courtes « Le coordinateur… » / « Le système… », numérotées, qui alternent acteur et système. |
| Inclusion     | Un «include» s'écrit comme une étape : « Le système exécute S'authentifier ».                        |
| Alternatif    | Numéroté par l'étape où il commence (5a) ; il **revient** dans le nominal.                           |
| Exception     | Numérotée de même (3a) ; elle **termine** le cas sans atteindre la postcondition.                    |
| Postcondition | Ce qui est vrai à la fin du scénario nominal : un résultat observable.                               |

## Diagramme d'activité (act)

SysML et UMLComportement · complément

**Question :** Dans quel ordre se font les actions de « Saisir un prélèvement » ?

![](img/memo-notations-exemples-projet_img04.png)

| Symbole                                           | Nom                | Règle de notation                                                                              | Dans notre projet                            |
|---------------------------------------------------|--------------------|------------------------------------------------------------------------------------------------|----------------------------------------------|
| ![](img/memo-notations-exemples-projet_svg17.png) | Nœuds              | Initial (disque plein), action (rectangle arrondi), décision (losange), final (disque cerclé). | « Créer la fiche : n°, heure, position »     |
| ![](img/memo-notations-exemples-projet_svg18.png) | Décision et gardes | Losange ; chaque sortie porte une **garde \[condition\]**.                                     | \[vitesse \> 3 nœuds\] / \[30 min écoulées\] |
| ![](img/memo-notations-exemples-projet_svg19.png) | Couloirs           | Une colonne par participant : qui fait l'action.                                               | Coordinateur scientifique \| Tableau de bord |

Repère : le diagramme d'activité redessine la fiche UC5 ; mêmes étapes, même ordre.

## Diagramme de séquence (sd)

SysML et UMLComportement · complément

**Question :** Quels messages s'échangent quand une alarme se déclenche puis est acquittée ?

![](img/memo-notations-exemples-projet_img05.png)

| Symbole                                           | Nom                | Règle de notation                                                                   | Dans notre projet                                       |
|---------------------------------------------------|--------------------|-------------------------------------------------------------------------------------|---------------------------------------------------------|
| ![](img/memo-notations-exemples-projet_svg20.png) | Ligne de vie       | Rectangle « :Participant » + pointillé vertical ; le temps descend.                 | :TableauDeBord, :Instruments NMEA 2000                  |
| ![](img/memo-notations-exemples-projet_svg21.png) | Message synchrone  | Trait plein, **tête pleine**.                                                       | acquitter()                                             |
| ![](img/memo-notations-exemples-projet_svg22.png) | Retour             | **Pointillé, tête ouverte** vers l'appelant.                                        | retirer le bandeau (cause disparue)                     |
| ![](img/memo-notations-exemples-projet_svg23.png) | Message à soi-même | Boucle sur la ligne de vie : traitement interne.                                    | comparer au seuil (5 m) : hors seuil                    |
| ![](img/memo-notations-exemples-projet_svg24.png) | Fragment alt       | Cadre **alt** : deux cas exclusifs, séparés par un pointillé, chacun avec sa garde. | \[en moins de 2 min\] / \[aucun acquittement en 2 min\] |

Repère : le tableau de bord reste une boîte noire (:TableauDeBord), on ne montre pas ses blocs internes.

## Diagramme d'états-transitions (stm)

SysML et UMLComportement · complément

**Question :** Par quels états passe une alarme du tableau de bord ?

![](img/memo-notations-exemples-projet_img06.png)

| Symbole                                           | Nom                | Règle de notation                                                 | Dans notre projet                                               |
|---------------------------------------------------|--------------------|-------------------------------------------------------------------|-----------------------------------------------------------------|
| ![](img/memo-notations-exemples-projet_svg25.png) | État               | Rectangle arrondi : situation stable.                             | Surveillance, Active, Sirène, Acquittée                         |
| ![](img/memo-notations-exemples-projet_svg26.png) | Transition         | Flèche, étiquette **événement \[garde\] / effet**.                | acquitter / couper la sirène                                    |
| ![](img/memo-notations-exemples-projet_svg27.png) | Événement temporel | **after (durée)** : la transition se fait seule au bout du délai. | Active → Sirène : after (2 min)                                 |
| ![](img/memo-notations-exemples-projet_svg28.png) | Activités internes | **entry /** à l'entrée, **do /** pendant, **exit /** à la sortie. | Acquittée : entry / couper le son                               |
| ![](img/memo-notations-exemples-projet_svg29.png) | Initial et final   | Disque plein = départ ; disque cerclé = fin.                      | Départ vers Surveillance (pas de fin : surveillance permanente) |

## Diagramme de définition de blocs (bdd)

SysMLStructure · prioritaire

**Question :** De quels blocs le tableau de bord est-il composé ?

![](img/memo-notations-exemples-projet_img07.png)

| Symbole                                           | Nom             | Règle de notation                                                    | Dans notre projet                                    |
|---------------------------------------------------|-----------------|----------------------------------------------------------------------|------------------------------------------------------|
| ![](img/memo-notations-exemples-projet_svg30.png) | Bloc            | Rectangle «block» ; compartiment values avec valeurs et unités.      | UniteCentrale, EcranTactile, ModemIridium…           |
| ![](img/memo-notations-exemples-projet_svg31.png) | Valeur (values) | nom : unité = valeur.                                                | ModemIridium : conso : W = 1                         |
| ![](img/memo-notations-exemples-projet_svg32.png) | Composition     | Trait plein, **losange plein côté tout** ; multiplicité côté partie. | TableauDeBord ◆— UniteCentrale (1)                   |
| ![](img/memo-notations-exemples-projet_svg33.png) | Généralisation  | Triangle creux vers le bloc parent.                                  | Pas utilisée dans notre BDD (voir classes : Capteur) |
| ![](img/memo-notations-exemples-projet_svg34.png) | Multiplicité    | Nombre d'exemplaires, côté partie.                                   | 1 pour chacun des 11 blocs                           |

Piège : les instruments, la sonde et les tablettes sont extérieurs : ils restent dans le contexte, pas dans le BDD.

## Diagramme de blocs internes (ibd)

SysMLStructure · prioritaire

**Question :** Comment les blocs sont-ils reliés, et quels flux circulent ?

![](img/memo-notations-exemples-projet_img08.png)

| Symbole                                           | Nom            | Règle de notation                                                                      | Dans notre projet                                    |
|---------------------------------------------------|----------------|----------------------------------------------------------------------------------------|------------------------------------------------------|
| ![](img/memo-notations-exemples-projet_svg35.png) | Cadre et parts | Cadre « ibd \[block\] Nom » ; part « :Bloc » = un bloc du BDD.                         | :UniteCentrale, :PasserelleNMEA2000                  |
| ![](img/memo-notations-exemples-projet_svg36.png) | Port           | Petit carré sur le bord d'une part ou du cadre.                                        | port USB de l'unité centrale, port 12 V du cadre     |
| ![](img/memo-notations-exemples-projet_svg37.png) | Port du cadre  | L'extérieur entre par un port posé sur le cadre.                                       | bus NMEA 2000 → passerelle                           |
| ![](img/memo-notations-exemples-projet_svg38.png) | Flux E / D / M | Flèche pleine dans le sens du flux, nature **E** énergie, **D** donnée, **M** matière. | E : 12 V → Convertisseur → 5 V ; D : Modem → antenne |

Repère : toutes les données convergent vers :UniteCentrale ; un seul flux d'énergie entre par le convertisseur.

## Diagramme paramétrique (par)

SysMLStructure · complément

**Question :** Le tableau de bord tient-il son budget d'énergie ?

![](img/memo-notations-exemples-projet_img09.png)

| Symbole                                           | Nom                   | Règle de notation                                                      | Dans notre projet                     |
|---------------------------------------------------|-----------------------|------------------------------------------------------------------------|---------------------------------------|
| ![](img/memo-notations-exemples-projet_svg39.png) | Bloc de contrainte    | «constraint» avec équation ; paramètres = petits carrés.               | e : EnergieJournaliere {E = P × 24 h} |
| ![](img/memo-notations-exemples-projet_svg40.png) | Valeur reliée         | Rectangle de la valeur, avec le bloc qui la porte.                     | U : V = 12 (:Batteries du bord)       |
| ![](img/memo-notations-exemples-projet_svg41.png) | Connecteur de liaison | Trait plein reliant un paramètre à une valeur ou à un autre paramètre. | E de e relié à E de b : PartBatterie  |

Exemple chiffré : P = 10 W (REQ-08) donne E = 10 × 24 = 240 Wh par jour.

## Diagramme de classes (UML)

UMLLogiciel · complément

**Question :** Comment le logiciel du tableau de bord est-il organisé ?

![](img/memo-notations-exemples-projet_img10.png)

| Symbole                                           | Nom              | Règle de notation                                           | Dans notre projet                            |
|---------------------------------------------------|------------------|-------------------------------------------------------------|----------------------------------------------|
| ![](img/memo-notations-exemples-projet_svg42.png) | Classe           | Nom, attributs, opérations ; **-** privé, **+** public.     | Alarme : - type, - etat, + acquitter()       |
| ![](img/memo-notations-exemples-projet_svg43.png) | Classe abstraite | Nom en italique ou «abstract» : jamais instanciée.          | Capteur                                      |
| ![](img/memo-notations-exemples-projet_svg44.png) | Héritage         | Trait plein, **triangle creux vers la mère**.               | SondeRS485 → Capteur                         |
| ![](img/memo-notations-exemples-projet_svg45.png) | Association      | Trait plein, nom et multiplicités aux deux bouts.           | Capteur 1 —produit→ \* Mesure                |
| ![](img/memo-notations-exemples-projet_svg46.png) | Composition      | Losange plein côté tout.                                    | Journal ◆— Mesure ; GestionAlarmes ◆— Alarme |
| ![](img/memo-notations-exemples-projet_svg47.png) | Dépendance «use» | Pointillé, flèche ouverte, du client vers ce qu'il utilise. | Rapport «use» Journal                        |

## Diagramme de déploiement (UML)

UMLLogiciel · prioritaire

**Question :** Sur quel matériel s'exécute chaque logiciel, et par quels réseaux ?

![](img/memo-notations-exemples-projet_img11.png)

| Symbole                                           | Nom           | Règle de notation                                             | Dans notre projet                                                         |
|---------------------------------------------------|---------------|---------------------------------------------------------------|---------------------------------------------------------------------------|
| ![](img/memo-notations-exemples-projet_svg48.png) | Nœud «device» | Cube 3D : un matériel.                                        | Raspberry Pi 5, tablette, modem Iridium, serveur à terre, PC de la classe |
| ![](img/memo-notations-exemples-projet_svg49.png) | Environnement | «executionEnvironment» dans le device : OS, serveur logiciel. | Raspberry Pi OS, Android, Linux                                           |
| ![](img/memo-notations-exemples-projet_svg50.png) | Artefact      | «artifact» : fichier déployé dans son nœud.                   | acquisition, journal.db, serveur_web, transmission                        |
| ![](img/memo-notations-exemples-projet_svg51.png) | Lien          | Trait plein sans flèche, nommé par le protocole.              | Wi-Fi / HTTP ; série USB ; Iridium SBD ; HTTPS                            |

Piège : la tablette n'a pas d'application installée, seulement un navigateur ; le serveur web est sur le Raspberry Pi.

## Diagramme de paquetages (pkg) et traçabilité

SysMLOrganisation · complément

**Question :** Comment le modèle est-il rangé, et chaque exigence est-elle couverte ?

![](img/memo-notations-exemples-projet_img12.png)

| Symbole                                           | Nom                    | Règle de notation                                                                | Dans notre projet                                          |
|---------------------------------------------------|------------------------|----------------------------------------------------------------------------------|------------------------------------------------------------|
| ![](img/memo-notations-exemples-projet_svg52.png) | Paquetage              | Dossier à onglet qui regroupe des diagrammes.                                    | Structure : bdd, ibd, par                                  |
| ![](img/memo-notations-exemples-projet_svg53.png) | Dépendance             | Pointillé entre paquetages, avec son mot-clé.                                    | Contexte et besoin «refine» Exigences                      |
| ![](img/memo-notations-exemples-projet_svg54.png) | Matrice de traçabilité | Tableau exigence → cas («refine») → blocs («satisfy»). Une case vide = un oubli. | REQ-06 → Envoyer le rapport → ModemIridium, AntenneIridium |
