# Séance 8 — Diagramme de déploiement


## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait dessiner un diagramme de déploiement : matériels, systèmes d'exploitation, fichiers déployés et liens nommés par leur protocole.

**Prérequis** : BDD (séance 7), notions de réseau (Wi-Fi, HTTP, liaison série). **Matériel** : tableau, fiche d’exercices élève imprimée.

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–15 min | Cours | Rôle, éléments (nœud, environnement, artefact, chemin de communication), exemple de la station météo |
| 15–20 min | Cours | Démarche et erreurs fréquentes |
| 20–25 min | Exercice 8.1 | Classer : matériel, logiciel ou liaison ? |
| 25–30 min | Exercice 8.2 | Associer chaque élément à sa notation |
| 30–45 min | Exercice 8.3 | Déploiement du tableau de bord sur la fiche élève |
| 45–60 min | Correction | Au tableau |

## Cours

### 1. À quoi sert le diagramme de déploiement ?

C'est un diagramme **UML**. Il montre **sur quel matériel s'exécute chaque logiciel** et **comment les matériels communiquent**. Il répond aux questions de l'administrateur réseau : quoi installer, où, et par quel réseau.

### 2. Les éléments

| Élément | Notation | Exemple (station météo) |
| --- | --- | --- |
| Nœud matériel | Cube 3D «device» | Passerelle (Raspberry Pi) |
| Environnement d'exécution | Nœud «executionEnvironment» dessiné dans le device | Linux |
| Artefact | Rectangle «artifact» dans son nœud | firmware.bin, base\_mesures |
| Lien de communication | Trait plein **sans flèche**, nommé par le support ou le protocole | LoRa, 4G / HTTPS |

Variante : un artefact dessiné hors de son nœud lui est relié par une flèche pointillée «deploy».

### 3. Exemple : une station météo connectée

![Les logiciels de la station météo sont répartis sur 4 matériels (déploiement d'une station météo connectée)](img/s08_1.png)

Lire le diagramme : le firmware tourne sur la station ; les mesures partent en LoRa vers la passerelle, qui les relaie en 4G vers le serveur ; le serveur les stocke et les sert en HTTPS à l'application du smartphone.

### 4. La démarche

1. Lister les matériels qui exécutent du logiciel (ils viennent du BDD et du contexte).
2. Pour chacun, son système d'exploitation s'il en a un.
3. Placer chaque programme, base de données ou page web dans le nœud où il s'exécute.
4. Relier les nœuds qui communiquent directement et écrire le protocole.

### 5. Erreurs fréquentes

- Relier deux nœuds qui ne communiquent pas directement (passer par l'intermédiaire).
- Mettre un artefact sur le mauvais nœud (la base de données sur le smartphone).
- Oublier le protocole sur un lien.
- Dessiner des composants sans logiciel (un capteur simple n'est pas un nœud).

### À retenir

Cube = matériel ; dedans, le système d'exploitation et les fichiers déployés ; traits sans flèche nommés par le protocole.


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d’exercices élève imprimée, en binôme.

**Exercice 8.1 — Nœud, environnement ou artefact ? (5 min)** Classer : Raspberry Pi 5 · Raspberry Pi OS · journal.db · tablette · Android · serveur\_web · modem Iridium · PostgreSQL · site\_web · api\_reception.

**Exercice 8.2 — Quel protocole sur quel lien ? (5 min)** Associer chaque lien à son support ou protocole : Wi-Fi / HTTP · série USB · Iridium SBD · HTTPS (Internet).

1. Raspberry Pi du tableau de bord ↔ tablette de l'équipage.
2. Raspberry Pi ↔ modem satellite.
3. Modem satellite ↔ serveur de l'association à terre.
4. Serveur à terre ↔ PC d'une classe partenaire.

**Exercice 8.3 — Déploiement du tableau de bord (15 min)** Sur la fiche élève, compléter le diagramme préparé (nœuds déjà placés) : le Raspberry Pi du tableau de bord (Linux ; service d'acquisition, base SQLite journal.db, serveur web, service de transmission), la tablette de l'équipage (navigateur), le modem Iridium, le serveur de l'association à terre (Linux ; API de réception, base PostgreSQL, site web) et le PC d'une classe partenaire (navigateur). Nommer chaque lien.
