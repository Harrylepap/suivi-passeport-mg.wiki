# Passeport Madagascar Paris, le wiki

Le [README du dépôt](https://github.com/Harrylepap/suivi-passeport-mg) présente le service et son ingénierie en un coup d'œil. Ce wiki donne le reste : le mode d'emploi pour les utilisateurs, le fonctionnement détaillé de chaque brique, la façon d'exploiter le service au quotidien, et les décisions qui l'ont façonné.

## Pour qui

- **Vous attendez votre passeport** : commencez par [Utiliser le bot](01-Utiliser-le-bot).
- **Vous voulez comprendre la technique** : suivez l'ordre des pages, de l'[architecture](02-Architecture) au [déploiement](07-Livrer).
- **Vous exploitez le service** : tout est dans [Exploiter](08-Exploiter).
- **Vous voulez votre propre instance** : suivez [Installer](11-Installer).

## Les pages

| | Page | La question qu'elle traite |
|---|---|---|
| 01 | [Utiliser le bot](01-Utiliser-le-bot) | Comment savoir si mon passeport est prêt ? |
| 02 | [Architecture](02-Architecture) | Quelles briques, et pourquoi ce découpage ? |
| 03 | [Lire les affiches](03-Lire-les-affiches) | Comment extraire des numéros fiables d'images hétérogènes ? |
| 04 | [Le Worker](04-Le-Worker) | Comment répondre instantanément, sans serveur ? |
| 05 | [Le relevé](05-Le-releve) | Comment surveiller le site deux fois par jour sans le solliciter ? |
| 06 | [Tester](06-Tester) | Quel test, à quel niveau, pour prouver quoi ? |
| 07 | [Livrer](07-Livrer) | Comment passe-t-on d'un commit à la production ? |
| 08 | [Exploiter](08-Exploiter) | Que faire quand quelque chose ne va pas ? |
| 09 | [Données personnelles](09-Donnees-personnelles) | Quelles données, combien de temps, quels droits ? |
| 10 | [Décisions](10-Decisions) | Pourquoi les choses sont-elles ainsi ? |
| 11 | [Installer](11-Installer) | Comment faire tourner sa propre instance ? |

## Contribuer

Une erreur, une idée, un cas que le bot gère mal : ouvrez une issue sur le dépôt. Les contributions de code se proposent sur la branche `develop`, voir [CONTRIBUTING](https://github.com/Harrylepap/suivi-passeport-mg/blob/main/CONTRIBUTING.md).
