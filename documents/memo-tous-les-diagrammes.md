# Mémo : tous les diagrammes SysML et UML

BTS CIEL 1re année · Chaque diagramme est classé et illustré par un exemple du tableau de bord du voilier Bernick (mission Nerrivik).

## Comment lire les classements

|                        |                                                                                                                                                                                                                                            |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Analyse / conception   | **Analyse** = le QUOI : le système vu de l'extérieur, sans choisir de composant. **Conception** = le COMMENT : de quoi il est fait, comment c'est relié, où tourne le logiciel. Certains diagrammes servent aux deux (séquence, activité). |
| Fonctionnel            | Décrit ce que le système **fait** : services, actions, messages, réactions. Exemple : « afficher la navigation ».                                                                                                                          |
| Non fonctionnel        | Décrit **comment bien** il doit le faire, avec un chiffre : performance, consommation, durée, environnement. Exemple : « moins de 10 W ».                                                                                                  |
| Structurel (organique) | Décrit **de quoi** le système est fait : blocs, classes, matériels, liaisons.                                                                                                                                                              |
| Organisation du modèle | Ne décrit pas le système mais la façon de ranger ou d'étendre le modèle (paquetages, profils).                                                                                                                                             |
| Statique / dynamique   | **Statique** : une photo, ce qui existe (structure, liste). **Dynamique** : un film, ce qui se passe dans le temps (ordre, états, messages).                                                                                               |
| Famille                | **Structure** (de quoi c'est fait), **Comportement** (ce qui se passe), **Exigences** (ce qui est demandé). En UML, les diagrammes d'**interaction** sont une sous-famille du comportement.                                                |
| Priorité               | **Prioritaire** : à savoir lire et compléter en évaluation. **Complément** : à savoir lire. **Non traité** : pour culture, à reconnaître.                                                                                                  |

## SysML : 9 diagrammes · UML : 14 diagrammes

**Structure**

Paquetages (pkg)

Définition de blocs (bdd) ≈ classes

Blocs internes (ibd) ≈ structure composite

Paramétrique (par)

Classes

Objets

Composants

Structure composite

Déploiement

Profils

**Comportement**

Cas d'utilisation (uc)

Activité (act)

États-transitions (stm)

Interaction

Séquence (sd)

Communication

Vue globale d'interaction

Temps (timing)

**Exigences**

Exigences (req)

Hors liste officielle

Contexte (un bdd ou un ibd)

Description textuelle d'un cas (texte)

Matrice de traçabilité (tableau)

Bleu : SysML seulement · Gris : UML seulement · Moitié bleu, moitié gris : dans les deux langages.

## Tableau récapitulatif

| N°  | Diagramme                                        | Langage                           | Phase                 | Point de vue                   | Statique / dynamique | Question                                                            | Exemple dans le projet                                          | BTS         |
|-----|--------------------------------------------------|-----------------------------------|-----------------------|--------------------------------|----------------------|---------------------------------------------------------------------|-----------------------------------------------------------------|-------------|
| 1   | **Diagramme de contexte**                        | SysML (bdd ou ibd de contexte)    | Analyse               | Fonctionnel                    | Statique             | Avec qui et avec quoi le système est-il en contact direct ?         | Le système au centre, en boîte noire.                           | Prioritaire |
| 2   | **Diagramme des exigences (req)**                | SysML                             | Analyse               | Fonctionnel et non fonctionnel | Statique             | Que doit faire le système, avec quelles contraintes mesurables ?    | REQ-01 à 06 : exigences fonctionnelles.                         | Prioritaire |
| 3   | **Diagramme des cas d'utilisation (uc)**         | SysML et UML                      | Analyse               | Fonctionnel                    | Statique             | Quels services le système rend-il à ses acteurs ?                   | 10 cas au verbe à l'infinitif.                                  | Prioritaire |
| 4   | **Description textuelle d'un cas d'utilisation** | Texte (pas un diagramme)          | Analyse               | Fonctionnel                    | Dynamique            | Comment se déroule précisément un service ?                         | Scénario nominal numéroté, alternatifs (5a) et exceptions (3a). | Prioritaire |
| 5   | **Diagramme d'activité (act)**                   | SysML et UML                      | Analyse et conception | Fonctionnel                    | Dynamique            | Dans quel ordre se font les actions, avec quels choix ?             | Couloirs : qui fait l'action.                                   | Complément  |
| 6   | **Diagramme de séquence (sd)**                   | SysML et UML                      | Analyse et conception | Fonctionnel                    | Dynamique            | Quels messages s'échangent, et dans quel ordre ?                    | Lignes de vie, messages synchrones et retours.                  | Complément  |
| 7   | **Diagramme d'états-transitions (stm)**          | SysML et UML                      | Conception            | Fonctionnel                    | Dynamique            | Par quels états passe un élément, et sur quels événements ?         | États Surveillance, Active, Sirène, Acquittée.                  | Complément  |
| 8   | **Diagramme de définition de blocs (bdd)**       | SysML (≈ classes UML)             | Conception            | Structurel (organique)         | Statique             | De quels blocs le système est-il composé ?                          | TableauDeBord composé de 11 blocs.                              | Prioritaire |
| 9   | **Diagramme de blocs internes (ibd)**            | SysML (≈ structure composite UML) | Conception            | Structurel (organique)         | Statique             | Comment les blocs sont-ils reliés, quels flux circulent ?           | Parts, ports et connecteurs.                                    | Prioritaire |
| 10  | **Diagramme paramétrique (par)**                 | SysML                             | Conception            | Non fonctionnel                | Statique             | Les contraintes chiffrées sont-elles tenues ?                       | Blocs «constraint» avec équations.                              | Complément  |
| 11  | **Diagramme de paquetages (pkg)**                | SysML et UML                      | Analyse et conception | Organisation du modèle         | Statique             | Comment le modèle est-il rangé ?                                    | Un dossier par famille de diagrammes.                           | Complément  |
| 12  | **Diagramme de classes**                         | UML                               | Conception            | Structurel (organique)         | Statique             | Comment le logiciel est-il organisé ?                               | Capteur abstraite, trois classes filles.                        | Complément  |
| 13  | **Diagramme de déploiement**                     | UML                               | Conception            | Structurel (organique)         | Statique             | Sur quel matériel tourne chaque logiciel, par quel réseau ?         | Nœuds «device» : Raspberry Pi, tablette, modem, serveur, PC.    | Prioritaire |
| 14  | **Diagramme d'objets**                           | UML                               | Conception            | Structurel (organique)         | Statique             | À un instant donné, quels objets existent et avec quelles valeurs ? | Nom souligné « objet : Classe ».                                | Culture     |
| 15  | **Diagramme de composants**                      | UML                               | Conception            | Structurel (organique)         | Statique             | Comment le logiciel est-il découpé en modules remplaçables ?        | Composants reliés par des interfaces.                           | Culture     |
| 16  | **Diagramme de structure composite**             | UML                               | Conception            | Structurel (organique)         | Statique             | Comment l'intérieur d'une classe est-il organisé ?                  | Parties internes et ports, comme l'IBD.                         | Culture     |
| 17  | **Diagramme de profils**                         | UML                               | Conception            | Organisation du modèle         | Statique             | Comment ajouter ses propres mots-clés au langage ?                  | «stereotype» qui étend une métaclasse.                          | Culture     |
| 18  | **Diagramme de communication**                   | UML                               | Conception            | Fonctionnel                    | Dynamique            | Qui envoie quel message à qui, et dans quel ordre ?                 | Même contenu qu'une séquence, présenté autrement.               | Culture     |
| 19  | **Diagramme de vue globale d'interaction**       | UML                               | Analyse et conception | Fonctionnel                    | Dynamique            | Comment plusieurs scénarios s'enchaînent-ils ?                      | Une activité dont les actions sont des séquences (ref).         | Culture     |
| 20  | **Diagramme de temps (timing)**                  | UML                               | Conception            | Fonctionnel et non fonctionnel | Dynamique            | Comment les états évoluent-ils dans le temps, avec quels délais ?   | Axe du temps horizontal, états empilés.                         | Culture     |

## Dans quel ordre les utilise-t-on ?

|                             |                                                                                                      |
|-----------------------------|------------------------------------------------------------------------------------------------------|
| 1\. Analyse du besoin       | contexte → exigences → cas d'utilisation → descriptions textuelles                                   |
| 2\. Analyse du comportement | activité, séquence système (boîte noire), vue globale d'interaction                                  |
| 3\. Conception matérielle   | bdd → ibd → paramétrique                                                                             |
| 4\. Conception logicielle   | composants, classes, objets, structure composite, séquence entre objets, états, communication, temps |
| 5\. Architecture technique  | déploiement                                                                                          |
| Toutes les phases           | paquetages (ranger), profils (étendre), matrice de traçabilité (vérifier)                            |

### 1.Diagramme de contexte

SysML (bdd ou ibd de contexte)StructureAnalyseFonctionnelStatiquePrioritaire en BTS

**Question :** Avec qui et avec quoi le système est-il en contact direct ?

![](img/memo-tous-les-diagrammes_img01.png)

**Dans notre projet :**

- Le système au centre, en boîte noire.
- Acteurs et éléments «external» autour, reliés par des associations nommées.
- Pas un diagramme officiel : c'est un bdd ou un ibd utilisé pour le contexte.

### 2.Diagramme des exigences (req)

SysMLExigencesAnalyseFonctionnel et non fonctionnelStatiquePrioritaire en BTS

**Question :** Que doit faire le système, avec quelles contraintes mesurables ?

![](img/memo-tous-les-diagrammes_img02.png)

**Dans notre projet :**

- REQ-01 à 06 : exigences fonctionnelles.
- REQ-07 à 12 : non fonctionnelles (10 W, 12 mois…).
- Liens ⊕, «deriveReqt», «refine», «satisfy», «verify».

### 3.Diagramme des cas d'utilisation (uc)

SysML et UMLComportement (SysML : exigences)AnalyseFonctionnelStatiquePrioritaire en BTS

**Question :** Quels services le système rend-il à ses acteurs ?

![](img/memo-tous-les-diagrammes_img03.png)

**Dans notre projet :**

- 10 cas au verbe à l'infinitif.
- «include» vers S'authentifier, «extend» Exporter en CSV.
- Le chef de bord hérite des cas de l'équipier.

### 4.Description textuelle d'un cas d'utilisation

Texte (pas un diagramme)ComportementAnalyseFonctionnelDynamiquePrioritaire en BTS

**Question :** Comment se déroule précisément un service ?

|               |                                                                                                                                                                                                                                  |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Cas           | UC5 Saisir un prélèvement                                                                                                                                                                                                        |
| Acteurs       | Coordinateur (principal), instruments NMEA 2000                                                                                                                                                                                  |
| Précondition  | Tableau de bord en marche                                                                                                                                                                                                        |
| Nominal       | 1\. Choisir « Nouveau prélèvement » · 2. S'authentifier · 3. Créer la fiche · 4. Confirmer le début · 5. Afficher durée et vitesse · 6. Confirmer la fin · 7. Enregistrer la fin · 8. Saisir le flacon · 9. Enregistrer la fiche |
| Alternatif 5a | Vitesse \> 3 nœuds : message, retour en 5                                                                                                                                                                                        |
| Exception 3a  | GPS indisponible : fiche refusée, fin                                                                                                                                                                                            |
| Postcondition | Fiche enregistrée, datée, localisée                                                                                                                                                                                              |

**Dans notre projet :**

- Scénario nominal numéroté, alternatifs (5a) et exceptions (3a).
- Préconditions et postconditions.
- Source des diagrammes d'activité et de séquence.

### 5.Diagramme d'activité (act)

SysML et UMLComportementAnalyse et conceptionFonctionnelDynamiqueComplément

**Question :** Dans quel ordre se font les actions, avec quels choix ?

![](img/memo-tous-les-diagrammes_img04.png)

**Dans notre projet :**

- Couloirs : qui fait l'action.
- Décision \[vitesse \> 3 nœuds\] : boucle.
- En analyse : un cas d'utilisation ; en conception : un algorithme.

### 6.Diagramme de séquence (sd)

SysML et UMLComportement (interaction)Analyse et conceptionFonctionnelDynamiqueComplément

**Question :** Quels messages s'échangent, et dans quel ordre ?

![](img/memo-tous-les-diagrammes_img05.png)

**Dans notre projet :**

- Lignes de vie, messages synchrones et retours.
- Fragment alt : acquittement en moins de 2 min ou sirène.
- En analyse : système en boîte noire ; en conception : entre objets.

### 7.Diagramme d'états-transitions (stm)

SysML et UMLComportementConceptionFonctionnelDynamiqueComplément

**Question :** Par quels états passe un élément, et sur quels événements ?

![](img/memo-tous-les-diagrammes_img06.png)

**Dans notre projet :**

- États Surveillance, Active, Sirène, Acquittée.
- Transitions événement \[garde\] / effet.
- after (2 min) : événement de temps.

### 8.Diagramme de définition de blocs (bdd)

SysML (≈ classes UML)StructureConceptionStructurel (organique)StatiquePrioritaire en BTS

**Question :** De quels blocs le système est-il composé ?

![](img/memo-tous-les-diagrammes_img07.png)

**Dans notre projet :**

- TableauDeBord composé de 11 blocs.
- Valeurs chiffrées : conso, débit, capacité.
- Équivalent UML : diagramme de classes.

### 9.Diagramme de blocs internes (ibd)

SysML (≈ structure composite UML)StructureConceptionStructurel (organique)StatiquePrioritaire en BTS

**Question :** Comment les blocs sont-ils reliés, quels flux circulent ?

![](img/memo-tous-les-diagrammes_img08.png)

**Dans notre projet :**

- Parts, ports et connecteurs.
- Flux E (énergie) et D (donnée) fléchés.
- Toutes les données convergent vers l'unité centrale.

### 10.Diagramme paramétrique (par)

SysMLStructureConceptionNon fonctionnelStatiqueComplément

**Question :** Les contraintes chiffrées sont-elles tenues ?

![](img/memo-tous-les-diagrammes_img09.png)

**Dans notre projet :**

- Blocs «constraint» avec équations.
- E = P × 24 h ; part = E / (U × C).
- Vérifie par le calcul REQ-08 (moins de 10 W).

### 11.Diagramme de paquetages (pkg)

SysML et UMLStructure (organisation)Analyse et conceptionOrganisation du modèleStatiqueComplément

**Question :** Comment le modèle est-il rangé ?

![](img/memo-tous-les-diagrammes_img10.png)

**Dans notre projet :**

- Un dossier par famille de diagrammes.
- Dépendances «refine», «satisfy», «allocate».
- Utile dès que le modèle grossit.

### 12.Diagramme de classes

UMLStructureConceptionStructurel (organique)StatiqueComplément

**Question :** Comment le logiciel est-il organisé ?

![](img/memo-tous-les-diagrammes_img11.png)

**Dans notre projet :**

- Capteur abstraite, trois classes filles.
- Compositions Journal ◆ Mesure, GestionAlarmes ◆ Alarme.
- Base de la programmation objet.

### 13.Diagramme de déploiement

UMLStructureConceptionStructurel (organique)StatiquePrioritaire en BTS

**Question :** Sur quel matériel tourne chaque logiciel, par quel réseau ?

![](img/memo-tous-les-diagrammes_img12.png)

**Dans notre projet :**

- Nœuds «device» : Raspberry Pi, tablette, modem, serveur, PC.
- Artefacts dans les nœuds.
- Liens nommés par protocole : Wi-Fi/HTTP, Iridium SBD, HTTPS.

### 14.Diagramme d'objets

UMLStructureConceptionStructurel (organique)StatiqueNon traité, pour culture

**Question :** À un instant donné, quels objets existent et avec quelles valeurs ?

![](img/memo-tous-les-diagrammes_img13.png)

**Dans notre projet :**

- Nom souligné « objet : Classe ».
- Valeurs réelles des attributs : 12.4 V, 4.2 m.
- Sert à vérifier un diagramme de classes sur un exemple.

### 15.Diagramme de composants

UMLStructureConceptionStructurel (organique)StatiqueNon traité, pour culture

**Question :** Comment le logiciel est-il découpé en modules remplaçables ?

![](img/memo-tous-les-diagrammes_img14.png)

**Dans notre projet :**

- Composants reliés par des interfaces.
- Rond : interface fournie ; demi-cercle : requise.
- Ici : Acquisition, Journal, ServeurWeb, Transmission.

### 16.Diagramme de structure composite

UMLStructureConceptionStructurel (organique)StatiqueNon traité, pour culture

**Question :** Comment l'intérieur d'une classe est-il organisé ?

![](img/memo-tous-les-diagrammes_img15.png)

**Dans notre projet :**

- Parties internes et ports, comme l'IBD.
- Ici : l'intérieur de GestionAlarmes.
- En SysML, on utilise l'IBD à la place.

### 17.Diagramme de profils

UMLStructure (extension du langage)ConceptionOrganisation du modèleStatiqueNon traité, pour culture

**Question :** Comment ajouter ses propres mots-clés au langage ?

![](img/memo-tous-les-diagrammes_img16.png)

**Dans notre projet :**

- «stereotype» qui étend une métaclasse.
- Ici : «CapteurMarin» avec indice IP et bus.
- SysML est un profil d'UML : «block», «requirement»…

### 18.Diagramme de communication

UMLComportement (interaction)ConceptionFonctionnelDynamiqueNon traité, pour culture

**Question :** Qui envoie quel message à qui, et dans quel ordre ?

![](img/memo-tous-les-diagrammes_img17.png)

**Dans notre projet :**

- Même contenu qu'une séquence, présenté autrement.
- Messages numérotés 1, 1.1, 2.
- Montre les liens entre objets.

### 19.Diagramme de vue globale d'interaction

UMLComportement (interaction)Analyse et conceptionFonctionnelDynamiqueNon traité, pour culture

**Question :** Comment plusieurs scénarios s'enchaînent-ils ?

![](img/memo-tous-les-diagrammes_img18.png)

**Dans notre projet :**

- Une activité dont les actions sont des séquences (ref).
- Décisions entre scénarios.
- Ici : une journée en mer.

### 20.Diagramme de temps (timing)

UMLComportement (interaction)ConceptionFonctionnel et non fonctionnelDynamiqueNon traité, pour culture

**Question :** Comment les états évoluent-ils dans le temps, avec quels délais ?

![](img/memo-tous-les-diagrammes_img19.png)

**Dans notre projet :**

- Axe du temps horizontal, états empilés.
- Contrainte de durée { ≤ 2 min }.
- Utile pour les systèmes temps réel.
