# Séance 9 — Document d'analyse et traçabilité : corrigé

Corrigé des exercices de la [séance 9](cours.html).

### Exercice 9.1

1 Besoin · 2 Exigences · 3 Contexte · 4 Cas d'utilisation · 5 Architecture (BDD, IBD) · 6 Déploiement · 7 Traçabilité · 8 Conclusion.

Variante acceptée : le contexte avant les exigences (on délimite le système, puis on dit ce qu'il doit faire).

### Exercice 9.2

| Exigence | Cas d'utilisation (refine) | Bloc (satisfy) |
| --- | --- | --- |
| REQ-01 Navigation | Consulter les données de navigation | PasserelleNMEA2000, EcranTactile |
| REQ-02 Énergie | Surveiller l'énergie | CableVEDirect, EcranTactile |
| REQ-03 Enregistrement | Consulter l'historique | UniteCentrale, StockageSSD |
| REQ-04 Prélèvements | Saisir un prélèvement | UniteCentrale |
| REQ-05 Alarmes | Acquitter une alarme | Buzzer, EcranTactile |
| REQ-06 Rapport | Envoyer le rapport quotidien | ModemIridium, AntenneIridium |

### Exercice 9.3

| Erreur | Correction |
| --- | --- |
| 1 | Pas de contact direct : le serveur passe par le réseau Iridium. Le retirer du contexte. |
| 2 | Solution technique : exprimer le besoin (« conserver 12 mois de données »). |
| 3 | Fonction technique, pas un service rendu à un acteur : la retirer. |
| 4 | Sens inversé : «include» va du cas de base (Saisir un prélèvement) vers le cas inclus. |
| 5 | La tablette est extérieure au système : elle n'est pas une partie du BDD. |
| 6 | Le serveur web s'exécute sur le Raspberry Pi ; la tablette n'héberge que le navigateur. |

### Exercice 9.4

Exemple attendu :

> **Figure 6 – Le tableau de bord est construit autour d'une unité centrale et de 10 sous-ensembles.** Trois blocs recueillent les données des instruments, de la sonde et des batteries ; trois autres les affichent et les transmettent (écran, Wi-Fi, modem satellite). Les instruments et les tablettes, extérieurs au système, n'y figurent pas.

Critères : un numéro, un titre qui donne le message, 2 à 3 lignes qui expliquent sans décrire chaque trait.
