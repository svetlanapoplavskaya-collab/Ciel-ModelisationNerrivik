# Mémo étudiant — Versionner un système d'information


## 1. Un système d'information, c'est quoi ?

Un **système d'information (SI)** est l'ensemble des moyens qui permettent à une organisation de collecter, stocker, traiter et transmettre ses informations : les **applications**, les **serveurs**, le **réseau** (switchs, routeurs, pare-feu, Wi-Fi), les **bases de données**, les **configurations**, la **documentation** et les **procédures**.

Chaque élément évolue à son rythme : on met à jour un serveur, on change une règle de pare-feu, on livre une nouvelle version d'une application. Un SI n'est jamais « terminé » : il vit pendant des années.

**Versionner un SI**, c'est pouvoir répondre à tout moment à quatre questions :

1. **Quoi ?** Quel est l'état exact de chaque élément en production ?
2. **Quand et qui ?** Qui a changé quoi, et à quelle date ?
3. **Pourquoi ?** Quelle demande ou quel incident a provoqué ce changement ?
4. **Comment revenir en arrière ?** Quelle était la version précédente qui fonctionnait ?

Sans versionnage, une panne après une modification devient une enquête : personne ne sait ce qui a changé.

## 2. Quoi versionner, et avec quoi ?

| Élément du SI | Comment on le versionne | Exemple d'outil |
| --- | --- | --- |
| Code des applications | Commits, branches, un tag par version livrée | Git, GitHub |
| Serveurs et machines virtuelles | « Infrastructure as code » : l'état voulu est décrit dans des fichiers rangés dans Git | Ansible, Terraform |
| Équipements réseau (switch, routeur, pare-feu) | Sauvegarde automatique des configurations dans Git, comparaison avant / après | Oxidized, RANCID, scripts |
| Structure des bases de données | Scripts de migration numérotés (V1, V2, V3…) rangés avec le code | Flyway, Liquibase |
| Données | **Pas avec Git** : sauvegardes et instantanés datés | Outil de sauvegarde, snapshots |
| Conteneurs, paquets | Chaque image porte un numéro de version dans un registre | Docker Hub, GitHub Packages |
| Documents, schémas, procédures | Fichiers dans Git, ou numéro de version et historique des révisions sur chaque document | Git, gestion documentaire |

**Numéro de version** : MAJEUR.MINEUR.CORRECTIF. v1.0.1 = correction, v1.1.0 = nouvelle fonction compatible, v2.0.0 = changement incompatible. Un SI entier peut aussi porter une version d'ensemble (exemple : « SI 2026.2 »), qui regroupe les versions de tous ses éléments.

### Le parcours d'un changement

![Tout changement passe par les environnements avant la production (le parcours d'un changement, de la demande à la production)](img/memo_si_1.png)

**Lire le schéma.** On ne modifie jamais directement la production. Une **demande de changement** décrit ce qu'on veut faire, pourquoi, les risques et la façon de revenir en arrière ; elle est validée avant d'agir. La modification est préparée et versionnée, testée en recette puis en préproduction, et seulement ensuite mise en production. La **base de configuration (CMDB)** est mise à jour : on sait toujours quelle version tourne où. En cas de problème, on revient à la version précédente.

## 3. Exemple : la configuration d'un switch

Lundi matin, les postes de la salle B12 n'ont plus accès au réseau. Vendredi, quelqu'un a modifié le switch de la salle. Grâce à la sauvegarde automatique des configurations dans Git, on compare la version d'avant et celle d'après :

```
$ git log --oneline -- switch-B12.cfg
a41c9e2 Sauvegarde automatique du vendredi 18 h
7d03b15 Sauvegarde automatique du jeudi 18 h

$ git diff 7d03b15 a41c9e2 -- switch-B12.cfg
 interface GigabitEthernet0/5
- switchport access vlan 10
+ switchport access vlan 20
```

En une minute, on voit la ligne fautive : le port 5 est passé du VLAN 10 au VLAN 20. On remet la configuration de jeudi, on vérifie que la salle fonctionne, puis on enregistre une demande de changement pour comprendre pourquoi cette modification avait été faite.

## 4. Vocabulaire

| Terme | Définition |
| --- | --- |
| Version | État d'un élément à un moment donné, identifié par un numéro |
| Commit | Version enregistrée dans Git, avec auteur, date et message |
| Tag (étiquette) | Nom donné à une version livrée : v1.0, v2.3.1 |
| Release | Version d'ensemble livrée en production, qui regroupe plusieurs éléments |
| Environnement | Lieu où tourne une version : développement, recette, préproduction, production |
| Demande de changement | Fiche qui décrit, justifie et fait valider une modification avant de la faire |
| CMDB | Base de configuration : la liste des éléments du SI, leurs versions et leurs liens |
| Retour arrière (rollback) | Remise en service de la version précédente après un problème |
| Infrastructure as code | Décrire serveurs et réseau dans des fichiers versionnés plutôt que par des clics |

## 5. Les règles d'or

- [ ] Je ne modifie jamais la production directement : je passe par une demande de changement.
- [ ] Tout ce qui se décrit dans un fichier (code, configuration, script, documentation) va dans Git.
- [ ] Chaque modification a un message clair : quoi et pourquoi.
- [ ] Chaque version mise en production porte un numéro ou un tag.
- [ ] Je prévois le retour arrière **avant** de faire le changement.
- [ ] Les données se sauvegardent, elles ne se versionnent pas dans Git.
- [ ] Aucun mot de passe ni clé dans un dépôt Git.

## Pour aller plus loin

- Le livre **Pro Git**, gratuit et en français : [git-scm.com/book/fr/v2](https://git-scm.com/book/fr/v2)
- La **documentation GitHub** en français : [docs.github.com/fr](https://docs.github.com/fr)
- **GitHub** : [github.com](https://github.com)
