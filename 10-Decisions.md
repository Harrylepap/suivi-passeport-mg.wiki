# 10. Décisions

Chaque décision suit la même forme : le contexte, le choix, et ce qu'on a accepté de perdre.

## Telegram plutôt que WhatsApp ou Messenger

**Contexte.** Il fallait une messagerie capable d'envoyer des annonces et des alertes à l'initiative du service.

**Choix.** Telegram : envois gratuits et illimités, bot créé en quelques minutes, aucune validation préalable.

**Accepté.** Une partie de la diaspora utilise davantage WhatsApp. Mais sur WhatsApp, chaque message envoyé à l'initiative du service est payant et soumis à des modèles validés par Meta ; sur Messenger, ces envois sont presque impossibles au-delà de 24 heures. Le cœur du service, prévenir les gens, y deviendrait coûteux ou impraticable.

## Deux briques plutôt qu'un serveur

**Contexte.** La lecture des affiches est lourde et rare ; les réponses sont légères et permanentes.

**Choix.** Le relevé sur GitHub Actions, les réponses sur un Worker Cloudflare. Voir [Architecture](02-Architecture).

**Accepté.** Deux environnements à configurer, et un relevé dont l'heure exacte n'est pas garantie.

## Deux relevés par jour

**Contexte.** L'Ambassade publie quelques fois par semaine, souvent en fin d'après-midi.

**Choix.** 10 h et 19 h, heure de Paris.

**Accepté.** Une liste attend le relevé suivant : quelques heures en journée, une quinzaine d'heures si elle paraît en soirée. En échange, le site de l'Ambassade n'est sollicité que deux fois par jour.

## Réveil par Cloudflare, relevé sur GitHub

**Contexte.** Planifié par GitHub Actions, le relevé est parti avec 7 à 9 heures de retard trois jours de suite.

**Choix.** Une tâche planifiée du Worker, ponctuelle, lance le workflow GitHub par son API. Le relevé reste sur GitHub, où Tesseract est disponible.

**Accepté.** Un jeton GitHub à renouveler chaque année, et une brique de plus dans la chaîne. Le relevé aurait pu migrer entièrement chez Cloudflare, mais Tesseract n'y tourne pas.

## Vote sur six lectures plutôt qu'une lecture unique

**Contexte.** Une seule lecture Tesseract produisait 232 numéros aberrants sur l'historique.

**Choix.** Trois tailles, deux modes, et un numéro retenu seulement si deux lectures concordent. Voir [Lire les affiches](03-Lire-les-affiches).

**Accepté.** Une lecture six fois plus longue, sans importance pour un traitement qui tourne deux fois par jour.

## KV pour les abonnés, D1 pour l'usage

**Contexte.** Chaque message lit l'abonné ; l'analyse d'usage exige du SQL.

**Choix.** KV pour ce qui est lu à chaque message, D1 pour ce qui s'analyse.

**Accepté.** Deux stockages à sauvegarder et à purger de façon cohérente.

## Annonces en texte, images à la demande

**Contexte.** Plusieurs affiches peuvent paraître le même jour, et la plupart des abonnés n'y figurent pas.

**Choix.** Un message texte par jour de publication ; l'image n'accompagne que la réponse à une recherche et l'alerte personnelle.

**Accepté.** Un abonné curieux doit envoyer son numéro ou ouvrir le site pour voir l'affiche.

## Base Git pour la mémoire du relevé

**Contexte.** Le relevé doit se souvenir des affiches déjà lues, sans base de données à lui.

**Choix.** `annonces.json`, versionné dans le dépôt et mis à jour par le workflow.

**Accepté.** Un commit à chaque nouvelle affiche. En échange, l'historique des lectures est consultable et corrigeable comme du code.

## Sauvegardes chiffrées dans le dépôt

**Contexte.** L'offre gratuite de D1 ne garde que sept jours d'historique, et le dépôt est public.

**Choix.** Export hebdomadaire chiffré dans une branche réécrite à chaque fois, quatre semaines conservées.

**Accepté.** Une phrase secrète à ne jamais perdre : sans elle, les sauvegardes sont illisibles.
