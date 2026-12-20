# Séance 2 — Modéliser avec SysML / UML et exprimer le besoin : corrigé

Corrigé des exercices de la [séance 2](cours.html).

### Exercice 2.1

| Question | Diagramme | Pourquoi |
| --- | --- | --- |
| 1. Cartes électroniques | Définition de blocs (bdd) | Décrit la composition du système |
| 2. Avec qui il échange | Contexte | Montre le système et son environnement |
| 3. −10 °C | Exigences | Contrainte non fonctionnelle à vérifier |
| 4. Ce que fait le coordinateur | Cas d'utilisation | Services rendus à un acteur |
| 5. Matériel du serveur web, réseau | Déploiement | Où s'exécute le logiciel et par quel lien |
| 6. Câble écran–unité centrale | Blocs internes (ibd) | Connexions et flux entre parties |

### Exercice 2.2

(a) Cas d'utilisation. (b) Exigences (⊕ = contenance). (c) Déploiement. (d) Blocs internes (ibd) : petits carrés = ports, E = énergie, D = donnée. (e) Séquence. (f) États-transitions.

### Exercice 2.3

| Besoin | User story | Critère d'acceptation | MoSCoW |
| --- | --- | --- | --- |
| (a) | En tant qu'équipier de quart, je veux voir la profondeur en temps réel afin d'éviter les hauts-fonds. | Profondeur affichée en mètres, mise à jour chaque seconde | Must (sécurité) |
| (b) | En tant que coordinateur scientifique, je veux exporter mes mesures afin de les analyser à terre. | Fichier CSV avec date, heure, position, valeur | Should |
| (c) | En tant que chef de bord, je veux un affichage sombre la nuit afin de garder ma vision nocturne. | Mode nuit activable en un appui | Could |
| (d) | En tant qu'équipier, je veux écouter de la musique afin de me détendre. | — | Won't (hors du besoin de la mission) |

Erreurs fréquentes : oublier le « afin de » (le bénéfice) ; écrire une solution technique (« je veux un écran OLED ») au lieu d'un besoin.

### Exercice 2.4

Il n'y a pas une seule bonne réponse : ce qui compte, c'est la discussion. Valeurs de référence : (a) profondeur en temps réel = 2 ; (b) export CSV = 3 ; (c) affichage de nuit = 2.

- Si un étudiant vote 1 et l'autre 8, chacun explique : souvent, celui qui vote haut a pensé à une difficulté (le format du fichier exporté), celui qui vote bas l'a oubliée.
- On compare toujours à une story de référence : « l'export est plus long que l'affichage, car il faut choisir les colonnes et tester le fichier. »
