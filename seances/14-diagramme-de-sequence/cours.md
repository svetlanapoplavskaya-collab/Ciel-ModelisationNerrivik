# Séance 14 — Diagramme de séquence

## Objectifs et déroulé

À la fin de l'heure, l'étudiant sait dessiner le diagramme de séquence système d'un cas d'utilisation : lignes de vie, messages, retours, messages internes et fragments.

**Prérequis** : description textuelle des cas d'utilisation (séance 6). **Matériel** : tableau, fiche d'exercices élève imprimée.

| Temps | Phase | Activité |
| --- | --- | --- |
| 0–15 min | Cours | Rôle, éléments, fragments, exemple du distributeur de billets |
| 15–20 min | Cours | Démarche et erreurs fréquentes |
| 20–25 min | Exercice 14.1 | Quel type de message ? |
| 25–30 min | Exercice 14.2 | Quel fragment ? |
| 30–45 min | Exercice 14.3 | Séquence « Acquitter une alarme » sur la fiche élève |
| 45–60 min | Correction | Au tableau |

## Cours

### 1. À quoi sert le diagramme de séquence ?

C'est un diagramme **SysML et UML** d'interaction. Il montre **les messages échangés entre participants, dans l'ordre du temps**. Le temps descend : on lit de haut en bas. En analyse, le système est une seule ligne de vie (séquence système, boîte noire) ; en conception, on montre les objets internes.

### 2. Les éléments

| Élément | Notation | Exemple (distributeur) |
| --- | --- | --- |
| Acteur | Bonhomme et pointillé vertical | Client |
| Ligne de vie | Rectangle « :Nom » et pointillé vertical | :Distributeur, :Banque |
| Message synchrone | Flèche pleine, tête pleine | saisirCode(code) |
| Retour | Flèche pointillée, tête ouverte | accord |
| Message à soi-même | Flèche qui revient sur la même ligne de vie | vérifier le solde |
| Activation | Rectangle étroit sur la ligne de vie | Le distributeur travaille |

### 3. Les fragments combinés

| Fragment | Sens | Garde |
| --- | --- | --- |
| alt | Plusieurs cas exclusifs, séparés par un pointillé | [accord = oui] / [accord = non] |
| opt | Une partie optionnelle | [ticket demandé] |
| loop | Une partie répétée | [3 essais au plus] |
| ref | Renvoi vers une autre séquence | ref S'authentifier |

### 4. Exemple : retirer de l'argent

![Le client, le distributeur et la banque échangent 7 messages ; un cadre alt sépare l'accord et le refus (diagramme de séquence d'un retrait)](img/cours.png)

Lire le diagramme : le client insère sa carte, le distributeur demande le code, le client le saisit. Le distributeur demande une autorisation à la banque. Selon la réponse (fragment alt), il rend la carte et les billets, ou affiche un refus.

### 5. La démarche

1. Partir de la fiche du cas d'utilisation.
2. Placer de gauche à droite : l'acteur principal, le système, les acteurs secondaires.
3. Chaque étape de la fiche devient un message (entre deux participants) ou un message à soi-même (traitement interne).
4. Les scénarios alternatifs et les exceptions deviennent des fragments alt ou opt ; les répétitions, des fragments loop.

### 6. Erreurs fréquentes

- Ouvrir le système en analyse (dessiner « :UniteCentrale » au lieu de « :TableauDeBord »).
- Des messages qui remontent le temps (une flèche oblique vers le haut).
- Un fragment alt sans garde.
- Un message entre deux acteurs : ils ne passent pas par le système, il n'a rien à faire dans le diagramme.

### À retenir

Lignes de vie en pointillés, messages pleins, retours pointillés, temps qui descend, fragments alt / opt / loop avec leurs gardes.


## Exercices

Fiche à imprimer : [fiche-exercices.pdf](fiche-exercices.pdf)

Sur la fiche d'exercices élève imprimée, en binôme.

**Exercice 14.1 — Quel type de message ? (5 min)** Pour chaque message du cas UC3 « Acquitter une alarme », cocher : synchrone, retour ou message à soi-même. profondeur(4,2 m) · comparer au seuil (5 m) · acquitter() · couper le son, bandeau orange · noter l'alarme au journal · retirer le bandeau (cause disparue).

**Exercice 14.2 — Quel fragment ? (5 min)** Associer chaque situation à alt, opt, loop ou ref.

1. Toutes les secondes, le tableau de bord lit les instruments.
2. Le coordinateur peut exporter les mesures en CSV s'il le souhaite.
3. L'équipier acquitte en moins de 2 min, sinon la sirène sonne.
4. Le scénario « S'authentifier » est décrit dans un autre diagramme.

**Exercice 14.3 — Séquence « Acquitter une alarme » (15 min)** Les trois lignes de vie sont placées sur la fiche élève (Équipier de quart, :TableauDeBord, :Instruments NMEA 2000). À partir de la fiche UC3, écrire et tracer les messages, puis le fragment alt avec ses deux gardes.
