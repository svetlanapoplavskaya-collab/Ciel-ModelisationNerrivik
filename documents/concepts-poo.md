# Les concepts de la POO – BTS CIEL 1re année


## 1. Pourquoi la programmation orientée objet ?

La programmation orientée objet (POO) organise un programme autour d’**objets** qui regroupent leurs **données** et les **actions** qui les manipulent. Ce cours présente les concepts sans langage particulier : les exemples sont écrits en pseudo-code et en UML, et s’appliquent ensuite à Python, Java, C# ou PHP.

### Programmation procédurale ou objet

En programmation **procédurale**, on écrit une suite de fonctions qui agissent sur des variables séparées. Quand le programme grossit, on ne sait plus quelle fonction modifie quelle donnée.

En programmation **objet**, on part des « choses » du système réel : un capteur, un routeur, un utilisateur. Chaque objet sait ce qu’il contient et ce qu’il sait faire.

| Approche | On se demande d’abord… | Exemple : gérer les capteurs d’un bâtiment |
| --- | --- | --- |
| Procédurale | Quelles actions faire ? | `lireTemperature(capteur1)`, `afficher(valeur1)` |
| Objet | Quels objets existent ? | `capteur1.mesurer()`, `capteur1.afficher()` |

### Une analogie : la télécommande

Vous utilisez une télécommande sans savoir comment fonctionne son circuit. Vous appuyez sur des boutons (l’interface), et l’appareil gère lui-même son fonctionnement interne. Un objet fonctionne de la même façon : on lui demande un service, il s’occupe du reste.

### Ce que la POO apporte

- **Lisibilité** : le code ressemble au système réel (un objet `Routeur` pour un routeur).
- **Réutilisation** : une classe écrite une fois sert à créer autant d’objets que nécessaire.
- **Maintenance** : une modification reste localisée dans une seule classe.
- **Sécurité des données** : un objet protège ses données contre les modifications incohérentes.
- **Travail en équipe** : chaque développeur peut prendre en charge une ou plusieurs classes.

### Le vocabulaire de base

| Terme | Définition courte |
| --- | --- |
| Classe | Modèle (plan) qui décrit des objets |
| Objet (instance) | Élément concret créé à partir d’une classe |
| Attribut | Donnée d’un objet (son état) |
| Méthode | Action que l’objet sait faire (son comportement) |
| Encapsulation | Protection des données internes de l’objet |
| Héritage | Création d’une classe à partir d’une autre |
| Polymorphisme | Un même appel produit un comportement adapté à chaque objet |

## 2. Classe et objet

Une **classe** est un modèle qui décrit ce qu’ont et ce que savent faire tous les objets d’un même type. Un **objet** est un exemplaire concret construit à partir de ce modèle.

![Une classe, plusieurs objets avec leurs propres valeurs (classe et objets · 1 classe, 3 instances)](img/poo_1.png)

La classe est écrite une seule fois ; chaque NOUVEAU crée un objet distinct qui garde ses propres valeurs.

### L’analogie du plan et de la maison

L’architecte dessine **un seul plan** (la classe). À partir de ce plan, on construit **plusieurs maisons** (les objets). Toutes ont la même structure, mais chacune a sa propre couleur de façade, son propre propriétaire et sa propre adresse.

| Plan (classe) | Maisons (objets) |
| --- | --- |
| Décrit : nombre de pièces, couleur, adresse | Maison 1 : 4 pièces, blanche, 12 rue des Lilas |
| N’existe que sur papier | Maison 2 : 4 pièces, jaune, 5 avenue Foch |
| Ne contient aucune valeur réelle | Chaque maison a ses propres valeurs |

### Exemple : un capteur de température

Dans une salle de classe connectée, on installe plusieurs capteurs. Ils fonctionnent tous de la même façon : on écrit donc **une classe** `CapteurTemperature`.

```
CLASSE CapteurTemperature
    ATTRIBUTS
        nom    : Chaîne
        valeur : Réel        // température en °C
    MÉTHODES
        mesurer()            // lit la température
        afficher()           // affiche nom et valeur
FIN CLASSE
```

Puis on crée **deux objets** (on dit aussi qu’on **instancie** la classe) :

```
capteurSalle  ← NOUVEAU CapteurTemperature("Salle B12")
capteurCouloir ← NOUVEAU CapteurTemperature("Couloir")

capteurSalle.mesurer()      // la salle mesure 21,5 °C
capteurCouloir.mesurer()    // le couloir mesure 17,0 °C

capteurSalle.afficher()     // Salle B12 : 21,5 °C
capteurCouloir.afficher()   // Couloir : 17,0 °C
```

Les deux objets ont la même structure, mais **chacun garde ses propres valeurs**. Mesurer dans la salle ne change pas la valeur du couloir.

### La notation pointée

On s’adresse à un objet avec un **point** : `objet.méthode()` ou `objet.attribut`. On peut lire `capteurSalle.mesurer()` comme « capteur de la salle, mesure ! ». On dit qu’on **envoie un message** à l’objet.

### La représentation UML

En UML, une classe se dessine comme un rectangle en trois cases : le nom, les attributs, puis les méthodes.

| CapteurTemperature |
| --- |
| - nom : Chaîne \<br> - valeur : Réel |
| + mesurer() \<br> + afficher() |

Le signe `-` signifie **privé** et `+` signifie **public** (voir la partie 4).

### À retenir

- Une classe est écrite **une fois** ; on peut en créer **autant d’objets** que nécessaire.
- Chaque objet possède **ses propres valeurs** d’attributs.
- Par convention, le nom d’une classe commence par une majuscule (`Routeur`), celui d’un objet par une minuscule (`routeurPrincipal`).

## 3. Attributs et méthodes

Les **attributs** décrivent l’**état** d’un objet (ce qu’il est, ce qu’il contient) ; les **méthodes** décrivent son **comportement** (ce qu’il sait faire).

### Comment les trouver ?

Une astuce simple quand on lit un cahier des charges :

- les **noms** et les **adjectifs** donnent souvent des attributs (une couleur, une adresse IP, un état allumé) ;
- les **verbes** donnent souvent des méthodes (allumer, envoyer, mesurer).

### Exemple : une lampe connectée

> « Une lampe connectée possède un nom, un état (allumée ou éteinte) et une luminosité de 0 à 100 %. On peut l’allumer, l’éteindre et régler sa luminosité. »

| Attributs (état) | Type | Méthodes (comportement) |
| --- | --- | --- |
| nom | Chaîne | allumer() |
| estAllumee | Booléen | eteindre() |
| luminosite | Entier (0 à 100) | reglerLuminosite(niveau) |

```
CLASSE LampeConnectee
    ATTRIBUTS
        nom        : Chaîne
        estAllumee : Booléen
        luminosite : Entier

    MÉTHODE allumer()
        estAllumee ← VRAI
    FIN MÉTHODE

    MÉTHODE eteindre()
        estAllumee ← FAUX
    FIN MÉTHODE

    MÉTHODE reglerLuminosite(niveau : Entier)
        luminosite ← niveau
    FIN MÉTHODE
FIN CLASSE
```

Utilisation :

```
lampeBureau ← NOUVEAU LampeConnectee("Bureau")
lampeBureau.allumer()
lampeBureau.reglerLuminosite(60)
```

### Les méthodes agissent sur l’objet lui-même

Dans `allumer()`, on écrit `estAllumee ← VRAI` sans préciser de quelle lampe il s’agit. C’est implicite : la méthode agit sur **l’objet qui a reçu l’appel**. Si on appelle `lampeSalon.allumer()`, seule la lampe du salon s’allume.

Selon les langages, cet objet courant s’appelle `this` (Java, C#, PHP) ou `self` (Python).

### Paramètres et valeur de retour

Une méthode peut :

- **recevoir des paramètres** : `reglerLuminosite(niveau)` reçoit le niveau voulu ;
- **renvoyer une valeur** : une méthode `estAllumee() : Booléen` renvoie VRAI ou FAUX ;
- **ne rien renvoyer** : `allumer()` modifie l’objet sans rien renvoyer.

### À retenir

- Attributs = état, méthodes = comportement.
- Une méthode a accès aux attributs de l’objet sur lequel elle est appelée.
- Le problème de cet exemple : rien n’empêche `reglerLuminosite(250)`. La partie suivante règle ce problème.

## 4. L’encapsulation

L’encapsulation consiste à **cacher les attributs** d’un objet et à n’autoriser leur modification **qu’au travers de ses méthodes**. L’objet garantit ainsi que ses données restent toujours cohérentes.

![Seules les méthodes publiques touchent aux attributs privés (encapsulation · l'objet comme une capsule)](img/poo_2.png)

Le code extérieur passe toujours par une méthode publique ; c’est elle qui vérifie la valeur avant de modifier l’attribut privé.

### Le problème sans encapsulation

Si l’attribut `luminosite` est accessible directement, n’importe quel programme peut écrire :

```
lampeBureau.luminosite ← 250     // 250 % : valeur impossible !
lampeBureau.luminosite ← -10     // valeur négative !
```

L’objet se retrouve dans un état absurde, et le bug apparaîtra plus tard, loin de sa cause.

### Les niveaux de visibilité

| Visibilité | Symbole UML | Qui peut y accéder ? |
| --- | --- | --- |
| Public | `+` | Tout le programme |
| Privé | `-` | Uniquement les méthodes de la classe elle-même |
| Protégé | `#` | La classe et ses classes filles (voir l’héritage) |

**Règle d’usage** : les attributs sont **privés**, les méthodes utiles aux autres sont **publiques**.

### La solution : attributs privés et accesseurs

On rend `luminosite` privé, et on fournit deux méthodes publiques appelées **accesseurs** :

- un **getter** (accesseur en lecture) : `getLuminosite()` renvoie la valeur ;
- un **setter** (mutateur, accesseur en écriture) : `setLuminosite(niveau)` modifie la valeur **après vérification**.

```
CLASSE LampeConnectee
    PRIVÉ
        nom        : Chaîne
        estAllumee : Booléen
        luminosite : Entier

    PUBLIC
    MÉTHODE getLuminosite() : Entier
        RETOURNER luminosite
    FIN MÉTHODE

    MÉTHODE setLuminosite(niveau : Entier)
        SI niveau < 0 ALORS
            luminosite ← 0
        SINON SI niveau > 100 ALORS
            luminosite ← 100
        SINON
            luminosite ← niveau
        FIN SI
    FIN MÉTHODE
FIN CLASSE
```

Utilisation :

```
lampeBureau.setLuminosite(250)     // la lampe limite à 100
AFFICHER lampeBureau.getLuminosite()   // affiche 100
lampeBureau.luminosite ← 50        // ERREUR : attribut privé
```

### Pas de setter pour tout

On ne crée un setter que si la modification a un sens. Exemple : l’adresse MAC d’une carte réseau ne change pas ; elle aura un getter `getAdresseMac()` mais **pas de setter**. On dit que l’attribut est en **lecture seule**.

### Exemple CIEL : le mot de passe

Une classe `CompteUtilisateur` ne doit jamais exposer le mot de passe. Elle propose plutôt une méthode qui vérifie :

```
CLASSE CompteUtilisateur
    PRIVÉ
        identifiant  : Chaîne
        motDePasse   : Chaîne     // stocké sous forme hachée en réalité
        tentatives   : Entier

    PUBLIC
    MÉTHODE verifier(saisie : Chaîne) : Booléen
        SI tentatives ≥ 3 ALORS
            RETOURNER FAUX            // compte bloqué
        FIN SI
        SI saisie = motDePasse ALORS
            tentatives ← 0
            RETOURNER VRAI
        SINON
            tentatives ← tentatives + 1
            RETOURNER FAUX
        FIN SI
    FIN MÉTHODE
FIN CLASSE
```

Personne ne peut lire le mot de passe ni remettre le compteur de tentatives à zéro de l’extérieur : c’est l’objet qui applique la règle de sécurité.

### À retenir

- Attributs **privés**, méthodes utiles **publiques**.
- Le setter **contrôle** la valeur avant de la stocker.
- L’encapsulation protège l’objet contre les états incohérents et contre les accès non autorisés.

## 5. Constructeur et destructeur

Le **constructeur** est une méthode spéciale appelée automatiquement à la création d’un objet pour lui donner un état initial valide. Le **destructeur** est appelé automatiquement à sa destruction pour libérer ce qu’il utilisait.

### Pourquoi un constructeur ?

Sans constructeur, un objet peut naître « vide » : une lampe sans nom, avec une luminosité inconnue. Le constructeur garantit qu’**un objet est correct dès sa naissance**.

### Écrire un constructeur

```
CLASSE LampeConnectee
    PRIVÉ
        nom        : Chaîne
        estAllumee : Booléen
        luminosite : Entier

    PUBLIC
    CONSTRUCTEUR LampeConnectee(nomLampe : Chaîne)
        nom        ← nomLampe
        estAllumee ← FAUX          // une lampe neuve est éteinte
        luminosite ← 100
    FIN CONSTRUCTEUR
FIN CLASSE
```

```
lampeBureau ← NOUVEAU LampeConnectee("Bureau")
// à cet instant : nom = "Bureau", éteinte, luminosité 100
```

Le mot `NOUVEAU` réserve la mémoire **puis** appelle le constructeur avec les paramètres donnés.

### Plusieurs constructeurs

Une classe peut proposer plusieurs constructeurs, avec des paramètres différents :

| Constructeur | Utilisation | Résultat |
| --- | --- | --- |
| Par défaut, sans paramètre | `NOUVEAU LampeConnectee()` | nom « Sans nom », luminosité 100 |
| Avec le nom | `NOUVEAU LampeConnectee("Salon")` | nom « Salon », luminosité 100 |
| Avec nom et luminosité | `NOUVEAU LampeConnectee("Salon", 40)` | nom « Salon », luminosité 40 |

Un bon constructeur **utilise les setters** ou les mêmes contrôles qu’eux : `NOUVEAU LampeConnectee("Salon", 300)` doit donner une luminosité de 100, pas de 300.

### Le destructeur

Le destructeur sert à **libérer les ressources** que l’objet a ouvertes : un fichier, une connexion réseau, un port série. Il ne prend pas de paramètre et ne s’appelle pas directement.

```
CLASSE ConnexionReseau
    PRIVÉ
        adresseIP : Chaîne
        port      : Entier
        estOuverte : Booléen

    PUBLIC
    CONSTRUCTEUR ConnexionReseau(ip : Chaîne, p : Entier)
        adresseIP  ← ip
        port       ← p
        estOuverte ← ouvrirSocket(ip, p)
    FIN CONSTRUCTEUR

    DESTRUCTEUR
        SI estOuverte ALORS
            fermerSocket()
        FIN SI
    FIN DESTRUCTEUR
FIN CLASSE
```

Selon les langages, le destructeur est appelé à la fin du bloc où l’objet a été créé dans certains langages, ou plus tard par un **ramasse-miettes** qui supprime les objets inutilisés (Java, Python, C#). Dans ce second cas, on ferme souvent les ressources avec une méthode explicite comme `fermer()`.

### Le cycle de vie d’un objet

1. **Création** : `NOUVEAU` réserve la mémoire.
2. **Initialisation** : le constructeur donne les valeurs de départ.
3. **Utilisation** : on appelle ses méthodes.
4. **Destruction** : le destructeur libère les ressources, puis la mémoire est rendue.

### À retenir

- Le constructeur porte le **nom de la classe** et ne renvoie rien.
- Il garantit un **état initial valide**.
- Le destructeur **libère les ressources** (fichiers, connexions).

## 6. L’héritage

L’héritage permet de créer une nouvelle classe (la **classe fille**) à partir d’une classe existante (la **classe mère**). La classe fille récupère automatiquement les attributs et les méthodes de la mère, puis ajoute ce qui lui est propre.

![Routeur, Switch et PointAcces héritent de EquipementReseau (héritage · diagramme de classes UML, 1 mère et 3 filles)](img/poo_3.png)

Chaque fille possède nom, adresseIP, pinguer() et afficherInfos() sans les réécrire, et n’ajoute que ce qui lui est propre. Le triangle vide pointe vers la classe mère.

### La relation « est un »

On utilise l’héritage seulement si la phrase **« B est un A »** est vraie :

- un routeur **est un** équipement réseau → héritage correct ;
- un switch **est un** équipement réseau → héritage correct ;
- un routeur **est une** adresse IP → faux : le routeur **a** une adresse IP (c’est un attribut, pas de l’héritage).

### Exemple : les équipements d’un réseau

Tous les équipements réseau ont un nom, une adresse IP et un état (en ligne ou non). Chacun a aussi ses particularités.

```
CLASSE EquipementReseau
    PROTÉGÉ
        nom       : Chaîne
        adresseIP : Chaîne
        enLigne   : Booléen

    PUBLIC
    CONSTRUCTEUR EquipementReseau(n : Chaîne, ip : Chaîne)
        nom       ← n
        adresseIP ← ip
        enLigne   ← FAUX
    FIN CONSTRUCTEUR

    MÉTHODE pinguer() : Booléen
        // envoie un ping à adresseIP et renvoie le résultat
    FIN MÉTHODE

    MÉTHODE afficherInfos()
        AFFICHER nom, " - ", adresseIP
    FIN MÉTHODE
FIN CLASSE
```

```
CLASSE Routeur HÉRITE DE EquipementReseau
    PRIVÉ
        tableRoutage : Liste de Route

    PUBLIC
    CONSTRUCTEUR Routeur(n : Chaîne, ip : Chaîne)
        APPELER CONSTRUCTEUR EquipementReseau(n, ip)   // d'abord la mère
        tableRoutage ← liste vide
    FIN CONSTRUCTEUR

    MÉTHODE ajouterRoute(r : Route)
        ajouter r à tableRoutage
    FIN MÉTHODE
FIN CLASSE

CLASSE Switch HÉRITE DE EquipementReseau
    PRIVÉ
        nbPorts : Entier
    PUBLIC
    MÉTHODE creerVLAN(numero : Entier)
FIN CLASSE
```

Utilisation :

```
r1 ← NOUVEAU Routeur("R1", "192.168.1.1")
r1.pinguer()          // méthode héritée de EquipementReseau
r1.afficherInfos()    // méthode héritée
r1.ajouterRoute(...)  // méthode propre au routeur
```

### Ce que la fille hérite… ou pas

| Élément de la classe mère | Accessible dans la classe fille ? |
| --- | --- |
| Attribut ou méthode **public** (`+`) | Oui, et aussi depuis l’extérieur |
| Attribut ou méthode **protégé** (`#`) | Oui, mais pas depuis l’extérieur |
| Attribut ou méthode **privé** (`-`) | Non : la fille doit passer par les getters et setters |
| Constructeur | Non hérité : la fille appelle celui de la mère au début du sien |

### Redéfinir une méthode

La fille peut **redéfinir** une méthode de la mère pour l’adapter. Le switch affiche en plus son nombre de ports :

```
CLASSE Switch HÉRITE DE EquipementReseau
    MÉTHODE afficherInfos()          // redéfinition
        APPELER afficherInfos() DE EquipementReseau   // réutilise la version mère
        AFFICHER " - ", nbPorts, " ports"
    FIN MÉTHODE
FIN CLASSE
```

### Le vocabulaire équivalent

| Classe mère | Classe fille |
| --- | --- |
| Classe parente | Classe enfant |
| Super-classe | Sous-classe |
| Classe de base | Classe dérivée |
| Généralisation | Spécialisation |

En UML, l’héritage se dessine avec une **flèche à triangle vide** qui part de la fille et pointe vers la mère.

### À retenir

- L’héritage évite de **réécrire** le code commun.
- Il ne s’utilise que pour une relation **« est un »**.
- La fille **ajoute** ou **redéfinit**, elle ne retire rien.

## 7. Le polymorphisme

Le polymorphisme (« plusieurs formes ») permet d’envoyer **le même message** à des objets différents, chacun réagissant **à sa façon**. Le programme manipule des équipements « en général », et c’est chaque objet qui choisit la bonne version de la méthode.

![Un seul appel, trois comportements différents (polymorphisme · le même message envoyé à 3 objets)](img/poo_4.png)

La boucle envoie le même message à chaque équipement ; chacun exécute sa propre version de afficherInfos().

### Une analogie : « Fais ton bruit ! »

Un enfant dit à chaque animal de la ferme « fais ton bruit ». Il utilise la même phrase pour tous, mais le chien aboie, le chat miaule et la vache meugle. L’enfant n’a pas besoin de savoir quel animal il a devant lui.

### Exemple : superviser le réseau

Chaque classe fille redéfinit `afficherInfos()` :

| Classe | Ce qu’affiche `afficherInfos()` |
| --- | --- |
| EquipementReseau | nom et adresse IP |
| Routeur | nom, IP et nombre de routes |
| Switch | nom, IP et nombre de ports |
| PointAcces | nom, IP et nom du réseau Wi-Fi (SSID) |

Le programme de supervision range tous les équipements dans **une seule liste** de type `EquipementReseau` :

```
reseau : Liste de EquipementReseau

ajouter NOUVEAU Routeur("R1", "192.168.1.1")    à reseau
ajouter NOUVEAU Switch("SW1", "192.168.1.2")    à reseau
ajouter NOUVEAU PointAcces("AP1", "192.168.1.3") à reseau

POUR CHAQUE equipement DANS reseau FAIRE
    equipement.afficherInfos()     // même appel pour tous
FIN POUR
```

Résultat :

```
R1 - 192.168.1.1 - 4 routes
SW1 - 192.168.1.2 - 24 ports
AP1 - 192.168.1.3 - SSID : Lycee-Wifi
```

La boucle ne contient **aucun test** du type « si c’est un routeur alors… ». Si demain on ajoute une classe `PareFeu`, la boucle reste identique : il suffit d’écrire la classe.

### Pourquoi c’est utile

- **Moins de SI / SINON** : chaque classe porte son propre comportement.
- **Extensible** : ajouter un nouveau type ne modifie pas le code existant.
- **Lisible** : le programme principal décrit le « quoi », les classes gèrent le « comment ».

### Ne pas confondre redéfinition et surcharge

|  | Redéfinition | Surcharge |
| --- | --- | --- |
| Où ? | Dans une classe fille | Dans la même classe |
| Nom de la méthode | Identique | Identique |
| Paramètres | Identiques | Différents |
| But | Adapter le comportement hérité | Proposer plusieurs façons d’appeler |
| Exemple | `afficherInfos()` dans `Switch` | `envoyer(texte)` et `envoyer(texte, port)` |

C’est la **redéfinition** qui rend le polymorphisme possible.

### Remarque pour la suite

Dans certains langages (C# par exemple), il faut indiquer explicitement qu’une méthode peut être redéfinie (mot-clé `virtual`). Dans d’autres (Java, Python), c’est automatique. Le principe reste le même.

### À retenir

- Un même appel, des comportements différents selon l’objet réel.
- On manipule les objets à travers leur **classe mère**.
- Le polymorphisme repose sur l’**héritage** et la **redéfinition**.

## 8. Classes abstraites et interfaces

Une **classe abstraite** est une classe mère qu’on ne peut pas instancier : elle sert uniquement de modèle commun à ses filles. Elle peut contenir des **méthodes abstraites**, déclarées sans code, que chaque fille est **obligée** d’écrire.

### Le problème

Dans une station météo, on a des capteurs de température, d’humidité et de pression. Tous savent `lire()` une valeur, mais chacun le fait différemment (registre, protocole, unité). Un « capteur en général » ne sait rien lire : créer un objet `Capteur` n’aurait aucun sens.

### La solution : une classe abstraite

```
CLASSE ABSTRAITE Capteur
    PROTÉGÉ
        nom   : Chaîne
        unite : Chaîne

    PUBLIC
    MÉTHODE ABSTRAITE lire() : Réel          // pas de code ici

    MÉTHODE afficher()                       // méthode normale, commune
        AFFICHER nom, " : ", lire(), " ", unite
    FIN MÉTHODE
FIN CLASSE

CLASSE CapteurTemperature HÉRITE DE Capteur
    MÉTHODE lire() : Réel
        RETOURNER valeur lue sur la sonde, convertie en °C
    FIN MÉTHODE
FIN CLASSE

CLASSE CapteurHumidite HÉRITE DE Capteur
    MÉTHODE lire() : Réel
        RETOURNER valeur lue sur le bus I2C, en %
    FIN MÉTHODE
FIN CLASSE
```

```
c ← NOUVEAU Capteur()               // ERREUR : classe abstraite
t ← NOUVEAU CapteurTemperature()    // correct
t.afficher()                         // Extérieur : 8,5 °C
```

Remarquez que `afficher()` est écrite **une seule fois** dans la classe mère, et qu’elle appelle `lire()` : grâce au polymorphisme, c’est la version de la fille qui s’exécute.

### Ce qu’apporte une classe abstraite

- Elle **impose un contrat** : toute fille doit fournir `lire()`, sinon le programme est refusé.
- Elle **partage le code commun** (`afficher()`, les attributs).
- Elle **interdit** de créer un objet qui ne correspond à rien de concret.

En UML, le nom d’une classe abstraite et ses méthodes abstraites s’écrivent en *italique*.

### Et une interface ?

Une **interface** va plus loin : elle ne contient **que** des méthodes à fournir, sans attributs ni code. Elle décrit une **capacité** (« sait faire ») plutôt qu’une nature (« est un »).

```
INTERFACE Connectable
    MÉTHODE connecter(adresse : Chaîne) : Booléen
    MÉTHODE deconnecter()
FIN INTERFACE

CLASSE CapteurWifi HÉRITE DE Capteur IMPLÉMENTE Connectable
    ...
FIN CLASSE
```

|  | Classe abstraite | Interface |
| --- | --- | --- |
| Relation exprimée | « est un » | « sait faire » |
| Attributs | Oui | Non |
| Méthodes avec code | Oui | Non (en principe) |
| Instanciable | Non | Non |
| Exemple | `Capteur` | `Connectable`, `Imprimable` |

### À retenir

- Classe abstraite = modèle **non instanciable** avec au moins une méthode à compléter.
- Les filles **doivent** écrire les méthodes abstraites.
- Une interface = un **contrat** de méthodes, sans code.

## 9. Les relations entre classes

Les objets d’un programme travaillent ensemble : ils se **connaissent**, se **regroupent** ou se **composent**. UML distingue trois relations principales, en plus de l’héritage.

![Quatre relations entre classes, quatre symboles UML (relations UML · héritage, association, agrégation, composition)](img/poo_5.png)

Le losange se place toujours du côté du tout (la baie, le switch) ; les nombres aux extrémités sont les multiplicités.

### Association : « utilise » ou « connaît »

Deux classes sont liées, mais chacune existe indépendamment de l’autre.

*Exemple* : un `Technicien` intervient sur des `EquipementReseau`. Si le technicien quitte l’entreprise, les équipements existent toujours.

```
CLASSE Technicien
    PRIVÉ
        nom : Chaîne
    PUBLIC
    MÉTHODE redemarrer(e : EquipementReseau)
        e.redemarrer()
    FIN MÉTHODE
FIN CLASSE
```

### Agrégation : « contient » (lien faible)

Un objet regroupe d’autres objets, mais ceux-ci **peuvent vivre sans lui** et être déplacés ailleurs.

*Exemple* : une `Baie` (armoire réseau) contient des `Switch`. Si on démonte la baie, les switchs peuvent être installés dans une autre baie.

```
CLASSE Baie
    PRIVÉ
        switchs : Liste de Switch     // reçus de l'extérieur
    PUBLIC
    MÉTHODE installer(s : Switch)
        ajouter s à switchs
    FIN MÉTHODE
FIN CLASSE
```

### Composition : « est composé de » (lien fort)

Un objet est fait de parties qui **n’existent pas sans lui** : quand le tout est détruit, ses parties le sont aussi.

*Exemple* : un `Switch` est composé de `Port`. Un port n’a pas d’existence hors de son switch : il est créé par le constructeur du switch et détruit avec lui.

```
CLASSE Switch
    PRIVÉ
        ports : Liste de Port
    PUBLIC
    CONSTRUCTEUR Switch(nbPorts : Entier)
        POUR i DE 1 À nbPorts FAIRE
            ajouter NOUVEAU Port(i) à ports    // créés PAR le switch
        FIN POUR
    FIN CONSTRUCTEUR
FIN CLASSE
```

### Tableau de synthèse

| Relation | Phrase test | Durée de vie des parties | Symbole UML | Exemple |
| --- | --- | --- | --- | --- |
| Héritage | B **est un** A | — | flèche à triangle vide vers la mère | Routeur → EquipementReseau |
| Association | A **utilise** B | Indépendante | trait simple | Technicien — Equipement |
| Agrégation | A **contient** B | Indépendante | losange **vide** côté conteneur | Baie ◇— Switch |
| Composition | A **est composé de** B | Liée au tout | losange **plein** côté composé | Switch ◆— Port |

### Les multiplicités

Sur chaque extrémité d’un lien, UML indique **combien** d’objets sont concernés :

| Notation | Signification | Exemple |
| --- | --- | --- |
| `1` | exactement un | un port appartient à 1 switch |
| `0..1` | zéro ou un | une baie a 0 ou 1 onduleur |
| `*` ou `0..*` | zéro ou plusieurs | un technicien gère 0..\* équipements |
| `1..*` | au moins un | un switch a 1..\* ports |
| `8..48` | entre 8 et 48 | un switch a 8 à 48 ports |

### Comment choisir ?

1. La phrase « B **est un** A » est vraie ? → **héritage**.
2. Sinon, la partie peut-elle exister sans le tout ?
   - Non → **composition**.
   - Oui, et l’un regroupe l’autre → **agrégation**.
   - Oui, et ils collaborent seulement → **association**.

### À retenir

- **Préférer la composition à l’héritage** quand la relation est « a un » et non « est un ».
- Composition = losange plein, les parties meurent avec le tout.
- Agrégation = losange vide, les parties survivent.

## 10. Les piliers de la POO et les règles de conception

La POO repose sur **quatre piliers** : l’abstraction, l’encapsulation, l’héritage et le polymorphisme. Des **règles de conception** indiquent ensuite comment les utiliser pour obtenir des classes simples, solides et faciles à faire évoluer.

![Quatre piliers portent un programme objet solide (les piliers de la POO · 4 piliers sur 2 socles)](img/poo_6.png)

Les piliers reposent sur les notions de base (classes et objets) et sont guidés par les règles de conception présentées plus bas.

### Pilier 1 — L’abstraction

**Idée** : on ne garde d’un objet réel que ce qui est utile au programme, et on cache les détails compliqués derrière des méthodes simples.

**Exemple** : pour le logiciel de gestion du parc informatique du lycée, un ordinateur se résume à un numéro d’inventaire, une salle, une adresse IP et un système d’exploitation. Sa couleur ou son poids ne servent à rien : on ne les met pas dans la classe. De même, l’utilisateur appelle `capteur.lire()` sans savoir s’il y a un bus I2C ou une liaison série derrière.

**Règles de conception** :

- ne mettre dans une classe que les attributs et méthodes dont le **cahier des charges** a besoin ;
- montrer **ce que fait** l’objet (ses méthodes), cacher **comment** il le fait ;
- quand plusieurs classes partagent un même rôle, le décrire dans une **classe abstraite** ou une **interface** (partie 8).

### Pilier 2 — L’encapsulation

**Idée** : l’objet protège ses données ; on ne les modifie qu’en passant par ses méthodes, qui vérifient les valeurs (partie 4).

**Exemple** : `setLuminosite(250)` ramène la valeur à 100 ; le compteur de tentatives d’un compte utilisateur ne peut pas être remis à zéro de l’extérieur.

**Règles de conception** :

- tous les attributs sont **privés** par défaut ;
- on n’ajoute un getter que si l’extérieur a besoin de la valeur, et un setter que si la modification a un sens ;
- chaque setter et chaque constructeur **contrôle** les valeurs reçues ;
- une donnée sensible (mot de passe, clé) n’a **jamais** de getter.

### Pilier 3 — L’héritage

**Idée** : une classe fille reprend tout ce que fait sa classe mère et y ajoute ses particularités (partie 6).

**Exemple** : `Routeur`, `Switch` et `PointAcces` héritent de `EquipementReseau` le nom, l’adresse IP et `pinguer()`.

**Règles de conception** :

- n’hériter que si la phrase **« la fille est une sorte de mère »** est vraie ;
- une fille doit pouvoir **remplacer** sa mère partout sans provoquer de surprise ;
- limiter la profondeur à **2 ou 3 niveaux** : au-delà, le code devient difficile à suivre ;
- en cas de doute, préférer la **composition** (« a un ») à l’héritage (« est un »).

### Pilier 4 — Le polymorphisme

**Idée** : un même appel déclenche le comportement adapté à l’objet réel (partie 7).

**Exemple** : `equipement.afficherInfos()` affiche les routes pour un routeur, les ports pour un switch, le SSID pour un point d’accès.

**Règles de conception** :

- manipuler les objets à travers leur **classe mère** ou leur **interface** ;
- remplacer les longues suites de « SI c’est un routeur… SINON SI c’est un switch… » par une **méthode redéfinie** dans chaque classe ;
- une méthode redéfinie garde le **même sens** que la méthode de la mère : `afficherInfos()` affiche, elle ne supprime rien.

### Les autres notions importantes

| Notion | Idée | Exemple |
| --- | --- | --- |
| Composition | Un objet est construit à partir d’autres objets | Un `Switch` a des `Port` |
| Cohésion forte | Une classe s’occupe d’**une seule chose** | `Journal` ne fait qu’enregistrer des évènements |
| Couplage faible | Les classes dépendent le moins possible les unes des autres | `Superviseur` connaît `Capteur`, pas le détail de chaque capteur |
| Interface (contrat) | Liste des méthodes qu’une classe s’engage à fournir | `Connectable` : `connecter()`, `deconnecter()` |
| Surcharge | Même nom de méthode, paramètres différents | `envoyer(texte)` et `envoyer(texte, port)` |
| Modularité | Le programme est découpé en classes indépendantes | Un étudiant code `Journal`, un autre `Capteur` |
| Réutilisation | Une classe écrite une fois sert dans plusieurs programmes | `CompteUtilisateur` réutilisé dans plusieurs projets |

### Les principes SOLID

SOLID regroupe cinq règles de conception très utilisées en entreprise. Chaque lettre correspond à un principe.

| Lettre | Principe | En clair | Exemple CIEL |
| --- | --- | --- | --- |
| S | Responsabilité unique | Une classe = une seule raison de changer | `CapteurTemperature` mesure ; `Journal` enregistre ; `Alerte` prévient le technicien |
| O | Ouvert / fermé | On ajoute des classes sans modifier le code qui marche | Ajouter `PareFeu` ne modifie pas la boucle de supervision |
| L | Substitution (Liskov) | Une fille peut remplacer sa mère sans surprise | Tout `Routeur` fonctionne là où un `EquipementReseau` est attendu |
| I | Ségrégation des interfaces | Plusieurs petites interfaces plutôt qu’une énorme | `Connectable` et `Configurable` plutôt qu’une interface à 15 méthodes |
| D | Inversion des dépendances | Dépendre d’une abstraction, pas d’une classe précise | `Superviseur` utilise `Capteur`, pas `CapteurTemperature` |

### Les règles de bon sens

| Règle | Signification | À éviter | À faire |
| --- | --- | --- | --- |
| DRY (*Don’t Repeat Yourself*) | Ne pas écrire deux fois le même code | Le même contrôle de 0 à 100 copié dans 3 méthodes | Un seul setter qui contrôle, réutilisé partout |
| KISS (*Keep It Simple*) | Rester simple | Une hiérarchie de 5 niveaux pour 3 capteurs | Une classe abstraite et ses filles |
| YAGNI (*You Aren’t Gonna Need It*) | Ne coder que ce qui est demandé | Une méthode `exporterEnPDF()` que personne n’a demandée | Attendre que le besoin apparaisse |
| Loi de Déméter | Ne parler qu’à ses voisins directs | `baie.getSwitch(2).getPort(5).desactiver()` | `baie.desactiverPort(2, 5)` |

### Les règles de nommage

- **Classes** : un nom commun au singulier, avec une majuscule (`Capteur`, `CompteUtilisateur`).
- **Objets et attributs** : un nom en minuscule (`capteurSalle`, `adresseIP`).
- **Méthodes** : un verbe à l’infinitif (`mesurer()`, `envoyerAlerte()`).
- **Booléens** : une question (`estAllume`, `estConnecte`).
- **Pas d’abréviation obscure** : `nbTentatives` plutôt que `nt`.

### Ma check-list avant de valider une classe

1. Ma classe a-t-elle **une seule responsabilité** que je peux résumer en une phrase ?
2. Tous mes attributs sont-ils **privés** ?
3. Mes setters et mon constructeur **vérifient-ils** les valeurs ?
4. Mon héritage passe-t-il le test **« est un »** ?
5. Ai-je évité les **SI / SINON** sur le type des objets ?
6. Ai-je du **code copié-collé** que je pourrais regrouper ?
7. Mes noms de classes, d’attributs et de méthodes sont-ils **clairs** ?

### Exercice d’application — Repérer les règles non respectées

Voici la classe écrite par un étudiant :

```
CLASSE Station
    PUBLIC
        temperature : Réel
        motDePasseAdmin : Chaîne

    MÉTHODE lireTemperature()
    MÉTHODE envoyerEmail(destinataire : Chaîne)
    MÉTHODE imprimerRapportPDF()
    MÉTHODE traiter(objet)
        SI objet est un CapteurTemperature ALORS ...
        SINON SI objet est un CapteurHumidite ALORS ...
        FIN SI
    FIN MÉTHODE
FIN CLASSE
```

Indiquer au moins quatre règles non respectées et proposer une correction.

- Corrigé de l'exercice d'application
  1. **Encapsulation** : `temperature` et `motDePasseAdmin` sont publics. Il faut les rendre privés, avec un getter contrôlé pour la température et aucun getter pour le mot de passe.
  2. **Responsabilité unique (S)** : la classe mesure, envoie des e-mails et imprime des rapports. On sépare en `Station`, `Notificateur` et `Rapport`.
  3. **Polymorphisme (O)** : la méthode `traiter()` teste le type des capteurs. On crée une classe abstraite `Capteur` avec `lire()`, et on appelle simplement `capteur.lire()`.
  4. **YAGNI** : `imprimerRapportPDF()` n’est pas demandée par le cahier des charges ; on ne l’écrit pas maintenant.
  5. **Nommage** : `traiter(objet)` ne dit pas ce qu’elle fait ; un nom comme `relever(capteur)` est plus clair.

## 11. Synthèse et exercices corrigés

### Récapitulatif des quatre piliers

| Pilier | En une phrase | Mot-clé à retenir |
| --- | --- | --- |
| Abstraction | On ne garde d’un objet réel que ce qui est utile au programme | Classe |
| Encapsulation | L’objet cache ses données et contrôle leur modification | Privé / public |
| Héritage | Une classe fille reprend et complète une classe mère | « est un » |
| Polymorphisme | Un même appel s’adapte à l’objet réel | Redéfinition |

### Les erreurs fréquentes

- **Confondre classe et objet** : `CapteurTemperature` est le modèle, `capteurSalle` est l’objet.
- **Mettre les attributs en public** : n’importe qui peut alors casser l’objet.
- **Un setter qui ne vérifie rien** : il n’apporte alors aucune protection.
- **Hériter pour « récupérer du code »** : si la phrase « est un » est fausse, il faut une association ou une composition.
- **Oublier d’appeler le constructeur de la mère** dans celui de la fille.
- **Tester le type des objets** (« si c’est un routeur alors… ») au lieu d’utiliser le polymorphisme.

### Exercice 1 — Classe et encapsulation

Écrire en pseudo-code la classe `Thermostat` : il possède une température de consigne comprise entre 5 °C et 30 °C (19 °C à la création). On peut lire la consigne, la modifier, l’augmenter ou la diminuer de 0,5 °C.

- Corrigé de l'exercice 1

  ```
  CLASSE Thermostat
      PRIVÉ
          consigne : Réel
  
      PUBLIC
      CONSTRUCTEUR Thermostat()
          consigne ← 19
      FIN CONSTRUCTEUR
  
      MÉTHODE getConsigne() : Réel
          RETOURNER consigne
      FIN MÉTHODE
  
      MÉTHODE setConsigne(t : Réel)
          SI t < 5 ALORS consigne ← 5
          SINON SI t > 30 ALORS consigne ← 30
          SINON consigne ← t
          FIN SI
      FIN MÉTHODE
  
      MÉTHODE augmenter()
          setConsigne(consigne + 0,5)
      FIN MÉTHODE
  
      MÉTHODE diminuer()
          setConsigne(consigne - 0,5)
      FIN MÉTHODE
  FIN CLASSE
  ```

  Points de correction : attribut privé ; constructeur à 19 °C ; contrôle des bornes dans le setter ; `augmenter()` et `diminuer()` réutilisent le setter, donc les bornes sont respectées partout.

### Exercice 2 — Trouver la bonne relation

Pour chaque couple, indiquer : héritage, association, agrégation ou composition.

1. `Smartphone` et `Batterie` (non amovible)
2. `Imprimante` et `EquipementReseau`
3. `Salle` et `Ordinateur`
4. `Utilisateur` et `Imprimante` (il lance une impression)
5. `Ticket` (d’incident) et `Commentaire`

- Corrigé de l'exercice 2
  1. **Composition** : la batterie intégrée fait partie du smartphone et n’a pas de vie propre dans le système.
  2. **Héritage** : une imprimante réseau **est un** équipement réseau.
  3. **Agrégation** : une salle contient des ordinateurs, qui peuvent être déplacés dans une autre salle.
  4. **Association** : l’utilisateur se sert de l’imprimante, chacun existe sans l’autre.
  5. **Composition** : si on supprime le ticket, ses commentaires disparaissent avec lui.

### Exercice 3 — Héritage et polymorphisme

Une application gère les alarmes d’un bâtiment. Toutes les alarmes ont un nom et une méthode `declencher()`. Une `AlarmeSonore` déclenche une sirène, une `AlarmeSMS` envoie un SMS au gardien, une `AlarmeLumineuse` fait clignoter un gyrophare.

1. Écrire la classe mère. Doit-elle être abstraite ? Justifier.
2. Écrire la classe `AlarmeSMS`.
3. Écrire le code qui déclenche toutes les alarmes d’une liste.

- Corrigé de l'exercice 3
  1. Oui, `Alarme` est **abstraite** : une alarme « en général » ne sait pas se déclencher, et chaque fille doit fournir `declencher()`.

  ```
  CLASSE ABSTRAITE Alarme
      PROTÉGÉ
          nom : Chaîne
      PUBLIC
      CONSTRUCTEUR Alarme(n : Chaîne)
          nom ← n
      FIN CONSTRUCTEUR
      MÉTHODE ABSTRAITE declencher()
  FIN CLASSE
  ```

  2.

  ```
  CLASSE AlarmeSMS HÉRITE DE Alarme
      PRIVÉ
          numero : Chaîne
      PUBLIC
      CONSTRUCTEUR AlarmeSMS(n : Chaîne, num : Chaîne)
          APPELER CONSTRUCTEUR Alarme(n)
          numero ← num
      FIN CONSTRUCTEUR
      MÉTHODE declencher()
          envoyerSMS(numero, "Alarme : " + nom)
      FIN MÉTHODE
  FIN CLASSE
  ```

  3.

  ```
  alarmes : Liste de Alarme
  POUR CHAQUE a DANS alarmes FAIRE
      a.declencher()       // polymorphisme : sirène, SMS ou gyrophare
  FIN POUR
  ```

  Points de correction : appel du constructeur de la mère ; aucun test de type dans la boucle ; ajouter une `AlarmeMail` ne modifierait pas la boucle.

### Exercice 4 — Lire un diagramme de classes

À partir de la notation UML ci-dessous, répondre aux questions.

| *Capteur* (abstraite) |
| --- |
| # nom : Chaîne \<br> - valeur : Réel |
| + getValeur() : Réel \<br> + *lire()* |

1. Que signifient `#`, `-` et `+` ?
2. Pourquoi `lire()` est-elle en italique ?
3. Peut-on écrire `c ← NOUVEAU Capteur()` ?
4. Une classe fille peut-elle modifier directement `valeur` ?

- Corrigé de l'exercice 4
  1. `#` protégé (classe et filles), `-` privé (classe seule), `+` public (tout le monde).
  2. Elle est **abstraite** : sans code, chaque fille doit l’écrire.
  3. Non : la classe est abstraite, on ne peut pas l’instancier.
  4. Non : `valeur` est privé. La fille ne peut que la lire avec `getValeur()`. Pour la modifier, il faudrait un setter ou passer l’attribut en protégé.
