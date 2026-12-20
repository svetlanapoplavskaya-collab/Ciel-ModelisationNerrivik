# Séance 17 — Diagramme de classes

## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait lire et compléter un diagramme de classes : classes, attributs, opérations, visibilité, associations, multiplicités, composition et héritage.

**Prérequis** : description des cas d'utilisation (séance 6), BDD (séance 7), notions de programmation objet. **Matériel** : tableau, fiche d'exercices élève imprimée.

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–15 min | Cours | Rôle, éléments, relations, exemple du distributeur de billets |
| 15–20 min | Cours | Démarche et erreurs fréquentes |
| 20–25 min | Exercice 17.1 | Classe, attribut ou opération ? |
| 25–30 min | Exercice 17.2 | Quelle relation ? |
| 30–45 min | Exercice 17.3 | Classes du tableau de bord sur la fiche élève |
| 45–60 min | Correction | Au tableau |

## Cours

### 1. À quoi sert le diagramme de classes ?

C'est un diagramme **UML** de structure. Il montre **comment le logiciel est organisé** : les classes, ce qu'elles contiennent et comment elles sont reliées. C'est le plan du code : chaque classe deviendra une classe Java, C#, Python ou PHP.

### 2. Une classe

| Compartiment | Contenu | Exemple |
| --- | --- | --- |
| Nom | Nom au singulier, majuscule ; en italique si la classe est abstraite | Compte, *Operation* |
| Attributs | visibilité nom : type | - solde : float |
| Opérations | visibilité nom(paramètres) : type de retour | + debiter(m : float) |

Visibilité : **-** privé, **+** public, **#** protégé.

### 3. Les relations

| Relation | Notation | Sens | Exemple |
| --- | --- | --- | --- |
| Association | Trait plein, nommé | « est lié à » | Client — Compte |
| Multiplicité | Nombre à chaque bout : 1, 0..1, *, 1..* | Combien d'objets | 1 client possède 1..* comptes |
| Composition | Losange plein côté tout | « contient », la partie disparaît avec le tout | Compte ◆— Operation |
| Agrégation | Losange creux côté tout | « regroupe », la partie survit | Agence ◇— Distributeur |
| Héritage | Triangle creux vers la classe mère | « est un » | Retrait → Operation |
| Dépendance | Pointillé, flèche ouverte, «use» | « utilise » | Rapport «use» Journal |

### 4. Exemple : un distributeur de billets

![Un client possède des comptes ; chaque compte contient des opérations, retraits ou dépôts (diagramme de classes d'un distributeur)](img/cours.png)

Lire le diagramme : un client possède un ou plusieurs comptes ; chaque compte est lié à une carte. Un compte contient des opérations ; une opération est abstraite : c'est un retrait ou un dépôt, qui redéfinit executer().

### 5. La démarche

1. Relire les fiches des cas d'utilisation et souligner les **noms** : ce sont les classes candidates.
2. Les **valeurs** qui décrivent ces noms deviennent des attributs.
3. Les **verbes** deviennent des opérations.
4. Tracer les relations, puis écrire les multiplicités.
5. Regrouper ce qui se ressemble dans une classe mère.

### 6. Erreurs fréquentes

- Confondre classe et objet (« m1 » est un objet, « Mesure » est une classe).
- Mettre en attribut ce qui est une classe (« - capteur : Capteur » au lieu d'une association).
- Utiliser l'héritage pour « a un » au lieu de « est un ».
- Oublier les multiplicités.

### À retenir

Trois compartiments (nom, attributs, opérations), - privé / + public, triangle creux pour « est un », losange plein pour « contient », multiplicités à chaque bout.


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d'exercices élève imprimée, en binôme.

**Exercice 17.1 — Classe, attribut ou opération ? (5 min)** Classer : Alarme · valeur · acquitter() · Journal · unite · enregistrer() · FichePrelevement · flacon · envoyer().

**Exercice 17.2 — Quelle relation ? (5 min)** Pour chaque phrase, cocher association, composition, héritage ou dépendance, puis écrire les multiplicités si besoin.

1. Une sonde RS-485 est un capteur.
2. Le journal contient les mesures.
3. Un capteur produit des mesures.
4. Le rapport utilise le journal pour se construire.
5. La gestion des alarmes contient les alarmes.

**Exercice 17.3 — Les classes du tableau de bord (15 min)** Sur la fiche élève, les classes sont placées avec leur nom. Compléter les attributs et opérations manquants, puis tracer les relations avec leurs multiplicités.
