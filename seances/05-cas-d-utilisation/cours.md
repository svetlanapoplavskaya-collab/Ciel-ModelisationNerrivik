# Séance 5 — Diagramme des cas d'utilisation


## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait identifier les acteurs et les services rendus, dessiner un diagramme des cas d'utilisation et utiliser correctement «include», «extend» et la généralisation d'acteurs.

**Prérequis** : séances 3 et 4 (contexte, exigences). **Matériel** : tableau, fiche d’exercices élève imprimée.

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–15 min | Cours | Acteur, cas d'utilisation, frontière, relations, exemple du distributeur |
| 15–19 min | Exercice 5.1 | Vrai cas d'utilisation ou fonction technique ? |
| 19–23 min | Exercice 5.2 | Include ou extend ? |
| 23–42 min | Exercice 5.3 | Cas d'utilisation du tableau de bord sur la fiche élève |
| 42–60 min | Correction | Un binôme dessine au tableau, la classe vérifie chaque flèche |

## Cours

### 1. À quoi sert ce diagramme ?

Le diagramme des cas d'utilisation montre **les services que le système rend à ses utilisateurs**, vus de l'extérieur. Il répond à la question : « Qui fait quoi avec le système ? » Il ne dit pas comment le service est réalisé.

### 2. Les éléments

| Élément | Définition | Notation |
| --- | --- | --- |
| Acteur | Rôle joué par une personne ou un système extérieur qui interagit avec le système | Bonhomme (ou rectangle «actor» pour un système), **hors** du cadre |
| Acteur principal | Il déclenche le cas d'utilisation | Placé à gauche |
| Acteur secondaire | Il est sollicité par le système pendant le cas | Placé à droite |
| Cas d'utilisation | Service rendu à un acteur, avec un résultat observable | Ellipse, **verbe à l'infinitif** |
| Frontière | Limite du système | Grand rectangle nommé, les cas dedans |

### 3. Les relations

| Relation | Trait | Sens | Quand l'utiliser |
| --- | --- | --- | --- |
| Association | Plein, sans flèche | — | L'acteur participe au cas |
| «include» | Pointillé, flèche ouverte | Du cas **de base** vers le cas **inclus** | Le cas inclus est **toujours** exécuté |
| «extend» | Pointillé, flèche ouverte | Du cas **optionnel** vers le cas **de base** | Le cas optionnel s'ajoute **sous condition** (point d'extension) |
| Généralisation d'acteurs | Plein, triangle creux | De l'acteur **spécialisé** vers l'acteur **général** | Le spécialisé peut faire tout ce que fait le général, et plus |

Mémoire : « include = obligatoire, la flèche va vers ce qu'on inclut » ; « extend = optionnel, la flèche revient vers la base ».

### 4. Exemple : le distributeur de billets

![Chaque cas d'utilisation est un service rendu à un acteur (cas d'utilisation d'un distributeur de billets)](img/s05_1.png)

Retirer de l'argent inclut toujours S'authentifier. Imprimer un ticket ne se fait que si le client le demande : c'est une extension. Le client de la banque peut tout ce que fait un client, et en plus consulter son solde. Le serveur de la banque est un acteur secondaire.

### 5. La démarche

1. Reprendre les acteurs du diagramme de contexte.
2. Pour chaque acteur, se demander : « Qu'attend-il du système ? » → un cas d'utilisation par service.
3. Repérer les morceaux communs à plusieurs cas → «include» ; les options sous condition → «extend».
4. Dessiner la frontière, les cas dedans, les acteurs dehors, puis les relations.

### 6. Erreurs fréquentes

- Un cas d'utilisation qui est une fonction technique (« Lire la carte », « Écrire dans la base »).
- Des flèches sur les associations.
- «include» et «extend» dans le mauvais sens.
- Trop de cas d'utilisation : on vise 5 à 10 services, pas 30 actions.
- Un acteur oublié alors qu'il est dans le contexte.

### À retenir

Un cas = un service, verbe à l'infinitif ; acteurs dehors ; include = toujours, vers l'inclus ; extend = parfois, vers la base ; généralisation = triangle creux vers le général.


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d’exercices élève imprimée, en binôme, à partir de la présentation du tableau de bord du Bernick et du diagramme de contexte de la séance 3.

**Exercice 5.1 — Vrai cas d'utilisation ou fonction technique ? (4 min)** Classer chaque proposition et justifier en quelques mots.

(a) Consulter les données de navigation · (b) Convertir les trames NMEA · (c) Acquitter une alarme · (d) Écrire dans la base de données · (e) Saisir un prélèvement · (f) Allumer l'écran · (g) Envoyer le rapport quotidien

**Exercice 5.2 — Include ou extend ? (4 min)** Pour chaque phrase, choisir la relation, et dessiner la flèche entre les deux ellipses dans le bon sens.

1. Pour saisir un prélèvement, le coordinateur doit toujours s'authentifier.
2. En consultant l'historique, le coordinateur peut, s'il le demande, exporter les données en CSV.
3. Pour configurer les seuils d'alarme, le chef de bord doit toujours s'authentifier.
4. En envoyant le rapport, le chef de bord peut, si besoin, ajouter un commentaire libre.

**Exercice 5.3 — Cas d'utilisation du tableau de bord (17 min)** Sur la fiche élève, compléter le diagramme préparé : les acteurs du contexte, au moins 7 cas d'utilisation, au moins un «include», un «extend» et une généralisation d'acteurs (le chef de bord peut faire tout ce que fait un équipier de quart).
