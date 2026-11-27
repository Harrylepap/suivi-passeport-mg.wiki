# 01. Utiliser le bot

## Pourquoi ce bot

L'Ambassade de Madagascar en France publie la liste des passeports prêts sous forme d'images, sans moteur de recherche ni notification. Pour savoir si son passeport est arrivé, il faut revenir sur le site et parcourir chaque affiche. Le bot fait ce travail à votre place.

Il est bénévole, gratuit et indépendant de l'Ambassade. Les [listes officielles](https://ambamad-paris.diplomatie.gov.mg/app/passeport/index.php/annonce) font toujours foi.

## Commencer

1. Ouvrez [@passeport_paris_mg_bot](https://t.me/passeport_paris_mg_bot) dans Telegram.
2. Appuyez sur **Démarrer**.
3. Envoyez votre numéro de quittance, par exemple `2026-61191`.

## Les réponses possibles

| Situation | Réponse du bot |
|---|---|
| Le numéro figure sur une liste | « ✅ 2026-61191 est publié », avec le nom de la liste et l'affiche |
| Le numéro n'est pas encore publié | « ❌ … n'est pas encore publié », et le bot le garde en mémoire pour vous prévenir |
| Vous avez envoyé le numéro sans l'année | Le bot le cherche quand même ; pour le suivre, il faut l'envoyer avec l'année |
| Votre message ne contient pas de numéro | Le bot vous rappelle le mode d'emploi |

## Les commandes

| Commande | Effet |
|---|---|
| `/start` | Présente le service |
| `/derniere` | Renvoie la dernière liste publiée, avec son affiche |
| `/suivis` | Montre vos numéros suivis, avec un bouton pour retirer chacun |
| `/aide` | Rappelle le mode d'emploi |
| `/confidentialite` | Explique les données enregistrées et vos droits |
| `/stop` | Vous désinscrit et efface toutes vos données |

## Ce que vous recevez sans rien demander

- **Une annonce par jour de publication** : la liste des affiches parues ce jour-là, avec leur nombre de numéros, et le rappel de la publication précédente.
- **Une alerte personnelle** quand un numéro que vous suivez apparaît, avec l'affiche qui le contient.
- **Un rappel deux semaines plus tard**, pour penser à retirer votre passeport, avec les horaires de retrait.

Le bot vérifie le site à 10 h et à 19 h, heure de Paris. Une liste publiée à 14 h vous est donc signalée vers 19 h.

## Questions fréquentes

**Le bot dit que mon numéro n'est pas publié, mais je le vois sur le site.**
La lecture des images est automatique et peut, rarement, manquer un numéro. Fiez-vous à l'affiche officielle, et signalez le cas : c'est ainsi que la lecture s'améliore.

**Le bot me demande de patienter.**
Au-delà de trente recherches en une heure, le bot fait une pause pour se protéger des abus. Les commandes restent disponibles.

**Combien de numéros puis-je suivre ?**
Cinq. Retirez-en un avec `/suivis` pour en ajouter un autre.

**Je n'ai pas Telegram.**
Le service n'existe que sur Telegram pour l'instant. L'application est gratuite sur téléphone et sur ordinateur.

**Le bot est-il officiel ?**
Non. Il est bénévole et indépendant de l'Ambassade, qui reste seule compétente pour la délivrance des passeports.

**Je ne veux plus rien recevoir.**
Envoyez `/stop`. Votre inscription et toutes vos données sont effacées immédiatement.
