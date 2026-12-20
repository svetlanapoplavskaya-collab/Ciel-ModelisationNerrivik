# Séance 16 — Diagramme paramétrique : corrigé

Corrigé des exercices de la [séance 16](cours.html).

### Exercice 16.1

- **Valeurs** : U : V = 12, C : Ah = 200.
- **Contraintes** : {E = P × 24 h}, {part = E / (U × C)}.
- **Paramètres** : E, P.

### Exercice 16.2

1. E = 10 × 24 = **240 Wh par jour**.
2. U × C = 12 × 200 = **2 400 Wh**.
3. part = 240 / 2 400 = **0,10, soit 10 %** par jour.
4. 2 400 / 240 = **10 jours**.
5. P = 14 W : REQ-08 n'est plus tenue ; il faut choisir un écran moins gourmand ou réduire une autre consommation.

### Exercice 16.3

![La consommation du tableau de bord donne l'énergie par jour, puis la part de la batterie utilisée (corrigé : diagramme paramétrique du tableau de bord)](img/corrige.png)

| Bloc de contrainte | Équation | Paramètres reliés à |
| --- | --- | --- |
| e : EnergieJournaliere | E = P × 24 h | P ← conso de l'unité centrale, de l'écran et du Wi-Fi ; E → bloc b |
| b : PartBatterie | part = E / (U × C) | E ← bloc e ; U ← batteries du bord (12 V) ; C ← capacité ; part → partParJour |

Points de vigilance : le paramètre E de e est relié au paramètre E de b (même grandeur) ; l'unité est écrite à côté de chaque valeur.
