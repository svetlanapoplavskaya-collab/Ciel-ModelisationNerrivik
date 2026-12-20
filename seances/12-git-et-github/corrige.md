# Séance 12 — Git et GitHub : versionner et travailler à plusieurs : corrigé

Corrigé des exercices de la [séance 12](cours.html).

### Exercice 12.1

1. `git clone https://github.com/equipe/bernick.git` · 2. Modifier `capteur.cpp` · 3. `git status` · 4. `git add capteur.cpp` · 5. `git commit -m "Corriger le calcul de la vitesse"` · 6. `git push`.

`git status` peut aussi se placer entre add et commit (pour vérifier l'index) : accepter. Erreurs fréquentes : commit avant add (rien n'est enregistré), push avant commit (rien n'est envoyé).

### Exercice 12.2

| Étape | Zone |
| --- | --- |
| 1. Modifier et enregistrer | Répertoire de travail |
| 2. `git add` | Index |
| 3. `git commit` | Dépôt local (sur l'ordinateur de Tom) |
| 4. `git push` | GitHub (dépôt distant) |

5. Non. Après l'étape 3, le commit n'existe que dans le dépôt local de Tom. `git pull` lit GitHub, où la correction n'est pas encore arrivée. Il faut que Tom fasse `git push`.

### Exercice 12.3

(a) Les deux branches ont modifié la **même ligne** : Git ne peut pas savoir quelle valeur garder.

(b) Une seule ligne reste, sans aucun marqueur :

```
const int DUREE_TRAIT = 30; // minutes
```

(c) `git add manta.cpp` puis `git commit -m "Résoudre le conflit sur DUREE_TRAIT"`.

Erreur fréquente : laisser une ligne `=======` ou `>>>>>>>` dans le fichier, ce qui empêche le programme de compiler. On relit toujours le fichier avant `git add`.

### Bilan (2 min)

Chaque binôme écrit, sans regarder le cours, les trois commandes pour partager une modification (add, commit, push) et la commande pour récupérer celle des autres (pull).
