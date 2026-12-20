# Séance 18 — Diagramme de paquetages : corrigé

Corrigé des exercices de la [séance 18](cours.html).

### Exercice 18.1

| Paquetage | Diagrammes |
| --- | --- |
| Exigences | diagramme des exigences |
| Contexte et besoin | contexte, cas d'utilisation, fiches des cas |
| Comportement | activité, séquence, états-transitions |
| Structure | BDD, IBD, paramétrique |
| Logiciel et déploiement | classes, déploiement |

### Exercice 18.2

1. «refine». 2. «satisfy». 3. «allocate».

### Exercice 18.3

![Le modèle du tableau de bord est rangé en 5 paquetages, du besoin à la solution (corrigé : diagramme de paquetages)](img/corrige.png)

Dépendances : Contexte et besoin «refine» Exigences ; Comportement précise Contexte et besoin ; Structure «satisfy» Exigences ; Logiciel et déploiement «allocate» Structure.

Bilan du modèle : en 18 séances, chaque paquetage a été rempli. On relit la matrice de traçabilité (séance 9) : chaque exigence est précisée par un cas d'utilisation et satisfaite par un bloc.
