# Séance 6 — Description textuelle des cas d'utilisation


## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait rédiger la fiche complète d'un cas d'utilisation : acteurs, précondition, scénario nominal numéroté, scénarios alternatifs, exceptions, postcondition.

**Prérequis** : séance 5. **Matériel** : tableau, fiches vierges imprimées (modèle du cours).

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–12 min | Cours | Fiche type, règles d'écriture, exemple « Retirer de l'argent » |
| 12–27 min | Exercice 6.1 | Fiche « Saisir un prélèvement » |
| 27–37 min | Exercice 6.2 | Fiche « Acquitter une alarme » |
| 37–42 min | Exercice 6.3 | Trouver les défauts d'une fiche |
| 42–60 min | Correction | Au tableau, étape par étape |

## Cours

### 1. Pourquoi décrire un cas d'utilisation ?

Le diagramme dit **quels** services le système rend. La description dit **comment se déroule** un service, étape par étape, dialogue entre l'acteur et le système. Elle sert ensuite à dessiner les diagrammes de séquence, à programmer et à écrire les tests.

### 2. La fiche type

| Rubrique | Contenu |
| --- | --- |
| Nom et identifiant | UC-xx, verbe à l'infinitif |
| Acteurs | Principal (déclenche) et secondaires (sollicités) |
| Exigences liées | Les REQ-xx que le cas précise |
| Précondition | Ce qui doit être vrai avant de commencer |
| Déclencheur | L'événement qui lance le cas |
| Scénario nominal | Les étapes numérotées quand tout se passe bien |
| Scénarios alternatifs | Variantes notées 3a, 5a… qui **reviennent** dans le nominal |
| Exceptions | Problèmes qui **terminent** le cas de façon anormale |
| Postcondition | Ce qui est vrai à la fin |

### 3. Les règles d'écriture

1. Une ligne = une action, avec un sujet : « Le client… » ou « Le système… ».
2. Le système reste une **boîte noire** : pas de nom de composant ni de technologie (pas « la base SQL », pas « l'ESP32 »).
3. Un alternatif ou une exception porte le numéro de l'étape où il se produit, suivi d'une lettre (3a, 3b).
4. Un alternatif dit où il revient (« retour en 2 ») ; une exception dit comment le cas se termine.
5. Entre 5 et 10 étapes : au-delà, découper le cas.

### 4. Exemple : « Retirer de l'argent »

- **Acteurs** : client (principal), serveur de la banque (secondaire). **Exigences** : REQ-01, REQ-02.
- **Précondition** : le distributeur est en service et contient des billets. **Déclencheur** : le client insère sa carte.
- **Postcondition** : les billets sont délivrés, le compte est débité, la carte est rendue.

![Le scénario nominal déroule le cas sans problème ; les écarts s'y greffent (scénario de « Retirer de l'argent » avec un alternatif et deux exceptions)](img/s06_1.png)

### 5. Erreurs fréquentes

- Des étapes sans sujet (« Vérification du code »).
- Des détails techniques internes (« le microcontrôleur lit le port série »).
- Un alternatif qui ne dit pas où il revient.
- Confondre alternatif (on continue) et exception (on s'arrête).

### À retenir

Une fiche = acteurs, précondition, nominal numéroté, alternatifs qui reviennent, exceptions qui terminent, postcondition ; le système reste une boîte noire.


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d’exercices élève (fiches vierges imprimées), en binôme : un membre rédige, l'autre relit, puis on inverse pour l'exercice suivant.

**Exercice 6.1 — Fiche « Saisir un prélèvement » (15 min)** Le coordinateur scientifique enregistre un prélèvement de microplastiques : il s'authentifie, le tableau de bord crée une fiche avec un numéro, l'heure et la position de début, le coordinateur met le filet à l'eau, le tableau de bord affiche la durée et la vitesse du bateau ; au bout de 30 min le coordinateur confirme la fin, le tableau de bord enregistre l'heure et la position de fin ; le coordinateur saisit le numéro de flacon. Le filet se déchire si la vitesse dépasse 3 nœuds. Le GPS peut être indisponible.

Rédiger la fiche complète : acteurs, exigence liée, précondition, déclencheur, nominal, un alternatif, une exception, postcondition.

**Exercice 6.2 — Fiche « Acquitter une alarme » (10 min)** Quand une alarme se déclenche (son et bandeau rouge), l'équipier de quart l'acquitte : le son s'arrête, le bandeau reste orange tant que la cause dure, l'alarme est notée dans le journal. Si personne n'acquitte en 2 minutes, une sirène sonne dans le cockpit. Rédiger le nominal et une exception.

**Exercice 6.3 — Trouver les défauts (5 min)** Voici un extrait de fiche rendu par un binôme. Trouver 5 défauts.

1. Affichage du menu.
2. Le Raspberry Pi lit la trame NMEA sur le port USB.
3. L'équipier choisit « Mouillage » et le système mémorise la position et démarre la surveillance et allume le voyant.
4. Le système affiche « Surveillance active ».

Alternatif : GPS absent, le système affiche une erreur.
