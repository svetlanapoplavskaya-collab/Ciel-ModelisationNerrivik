# Séance 15 — Diagramme d'états-transitions : corrigé

Corrigé des exercices de la [séance 15](cours.html).

### Exercice 15.1

- **États** : Surveillance, Active, Sirène, Acquittée.
- **Événements** : mesure hors seuil, acquitter, after (2 min), cause disparue.

### Exercice 15.2

| Étiquette | Événement | Garde | Effet |
| --- | --- | --- | --- |
| obstacle [cellule coupée] / arrêter le moteur | obstacle | cellule coupée | arrêter le moteur |
| acquitter / couper la sirène | acquitter | — | couper la sirène |
| after (2 min) | after (2 min) | — | — |
| cause disparue / retirer le bandeau | cause disparue | — | retirer le bandeau |

### Exercice 15.3

![L'alarme passe de Surveillance à Active, puis à Sirène ou Acquittée, et revient en Surveillance (corrigé : diagramme d'états de l'alarme)](img/corrige.png)

| De | Vers | Étiquette |
| --- | --- | --- |
| (initial) | Surveillance | — |
| Surveillance | Active | mesure hors seuil |
| Active | Sirène | after (2 min) |
| Active | Acquittée | acquitter |
| Sirène | Acquittée | acquitter / couper la sirène |
| Acquittée | Surveillance | cause disparue / retirer le bandeau |

Activités : Surveillance « do / comparer chaque mesure aux seuils » ; Active « entry / son + bandeau rouge » ; Sirène « entry / sirène du cockpit » ; Acquittée « entry / couper le son, noter au journal » et « do / bandeau orange ». Pas d'état final : la surveillance ne s'arrête pas.
