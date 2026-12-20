# Séance 2 — Modéliser avec SysML / UML et exprimer le besoin


## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait à quoi sert chaque famille de diagrammes SysML et UML, sait écrire une user story, l'estimer en points et la classer en MoSCoW.

**Prérequis** : séance 1. **Matériel** : tableau, cartes de planning poker (1, 2, 3, 5, 8) découpées dans du papier. **Format** : cours au tableau, exercices sur papier, correction au tableau.

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–15 min | Cours A | Pourquoi modéliser ; SysML et UML ; les 3 familles de diagrammes |
| 15–22 min | Exercices | Ex. 2.1 Quel diagramme ? · Ex. 2.2 Reconnaître un diagramme |
| 22–30 min | Correction | Au tableau |
| 30–40 min | Cours B | User story, points, planning poker, MoSCoW |
| 40–52 min | Exercices | Ex. 2.3 Écrire des user stories · Ex. 2.4 Planning poker |
| 52–60 min | Correction | Au tableau |

## Cours

### A. Modéliser un système

**Modéliser**, c'est représenter un système avec des dessins normalisés pour le comprendre, l'expliquer à d'autres et vérifier qu'il répond au besoin **avant** de le fabriquer. Un modèle est un ensemble de diagrammes qui doivent être **cohérents** entre eux (mêmes noms, mêmes éléments).

- **UML** (Unified Modeling Language), normalisé par l'OMG en 1997, sert surtout à modéliser des **logiciels**.
- **SysML** (Systems Modeling Language), adopté par l'OMG en 2007, adapte UML aux **systèmes** complets : matériel, logiciel, énergie, mécanique.

### B. Les diagrammes SysML en 3 familles

| Famille | Diagrammes | Question à laquelle ils répondent |
| --- | --- | --- |
| Exigences | Exigences (req), cas d'utilisation (uc) | Que doit faire le système, et pour qui ? |
| Structure | Définition de blocs (bdd), blocs internes (ibd), paquetages (pkg), paramétrique (par) | De quoi est-il fait ? Comment ses parties sont-elles reliées ? |
| Comportement | Séquence (sd), activité (act), états-transitions (stm) | Comment fonctionne-t-il dans le temps ? |

![SysML range ses 9 diagrammes en 3 familles (les 9 diagrammes SysML en 3 familles)](img/s02_1.png)

On ajoute deux diagrammes très utilisés : le **diagramme de contexte** (dessiné avec un bdd, il montre le système et son environnement) et le **diagramme de déploiement** UML (où s'exécute le logiciel).

### C. La user story

Une user story exprime un besoin du point de vue d'un utilisateur :

> En tant que **&#60;rôle>**, je veux **&#60;action>** afin de **&#60;bénéfice>**.

Elle est accompagnée de **critères d'acceptation** : ce que le Product Owner vérifiera pour l'accepter.

### D. Estimer et classer

- **Points** : on estime l'effort relatif, pas des heures. Échelle utilisée : 1, 2, 3, 5, 8.&#32;
- **Planning poker** : chacun choisit une carte en secret, on retourne ensemble ; les deux extrêmes expliquent leur choix ; on revote jusqu'à se mettre d'accord.
- **MoSCoW** : **M**ust (obligatoire), **S**hould (important), **C**ould (si on a le temps), **W**on't (pas cette fois).

### À retenir

1. SysML = UML adapté aux systèmes ; 3 familles : exigences, structure, comportement.
2. Un modèle n'a de valeur que si ses diagrammes sont cohérents.
3. User story : rôle + action + bénéfice + critères d'acceptation.
4. Les points mesurent un effort relatif ; MoSCoW classe les priorités.


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

**Exercice 2.1 — Quel diagramme ? (4 min)** Pour chaque question sur le tableau de bord du Bernick, écrire le diagramme qui y répond.

1. Quelles cartes électroniques composent le tableau de bord ?
2. Avec qui le tableau de bord échange-t-il des informations ?
3. Le tableau de bord doit-il fonctionner à −10 °C ?
4. Que peut faire le coordinateur scientifique avec le tableau de bord ?
5. Sur quel matériel s'exécute le serveur web, et par quel réseau la tablette y accède-t-elle ?
6. Comment l'écran est-il relié à l'unité centrale, et que transporte ce câble ?

**Exercice 2.2 — Reconnaître un diagramme (3 min)** À partir de la description du dessin, donner le nom du diagramme.

- (a) Des ellipses dans un grand rectangle, reliées par des traits à des bonshommes placés dehors.
- (b) Des rectangles marqués «requirement», reliés par des traits avec un petit ⊕.
- (c) Des cubes en 3D reliés par des traits nommés « Wi-Fi / HTTP ».
- (d) Des rectangles avec de petits carrés sur leur bord, reliés par des flèches marquées E ou D.
- (e) Des lignes verticales en pointillés et des flèches horizontales numérotées de haut en bas.
- (f) Des rectangles aux coins arrondis reliés par des flèches marquées « événement \[condition\] ».

**Exercice 2.3 — Écrire des user stories (5 min)** Écrire une user story pour chaque besoin, avec un critère d'acceptation, puis la classer en MoSCoW.

- (a) L'équipier de quart veut voir la profondeur.
- (b) Le coordinateur scientifique veut récupérer ses mesures à terre.
- (c) Le chef de bord aimerait un affichage plus sombre la nuit.
- (d) Un équipier voudrait écouter de la musique sur le tableau de bord.

**Exercice 2.4 — Planning poker (5 min)** Avec les cartes 1, 2, 3, 5, 8, estimer en binôme les trois user stories (a), (b) et (c) de l'exercice 2.3. Noter l'estimation de chacun au premier tour, puis la valeur retenue après discussion.
