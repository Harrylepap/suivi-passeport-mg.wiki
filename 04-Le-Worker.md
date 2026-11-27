# 04. Le Worker

## Pourquoi un Worker

Les réponses doivent partir à toute heure, en quelques millisecondes, pour un volume modeste et irrégulier. Un Worker Cloudflare s'exécute à la demande, au plus près de l'utilisateur, sans serveur à maintenir ni coût fixe : l'offre gratuite couvre 100 000 requêtes par jour.

## Le cycle d'un message

1. Telegram appelle `POST /webhook` avec le message.
2. Le Worker vérifie l'en-tête `X-Telegram-Bot-Api-Secret-Token`. Sans le bon secret, il répond 403 et s'arrête.
3. Il répond aussitôt 200 à Telegram, puis poursuit le traitement en arrière-plan avec `waitUntil`. Telegram n'attend jamais.
4. Il met à jour la fiche de la personne, interprète le message, consulte la base et répond par l'API Telegram.

## Le stockage

| Stockage | Clé | Contenu |
|---|---|---|
| KV | `annonces` | La base publiée par le relevé : affiches et numéros lus |
| KV | `abonne:<conversation>` | Un abonné ; ses numéros suivis sont dans les métadonnées de la clé |
| KV | `file:<fichier>` | L'identifiant Telegram d'une affiche déjà téléversée |
| KV | `rappel:<conversation>:<numéro>` | Un rappel de retrait en attente, avec la liste et la date de l'alerte |
| D1 | `personnes` | Identité Telegram et dates de visite |
| D1 | `evenements` | Arrivées, recherches, suivis, désinscriptions |

Pourquoi deux stockages : KV est lu à chaque message et doit être instantané, avec des valeurs simples. D1 est une base SQLite, faite pour être interrogée en SQL à des fins d'analyse. Mettre les abonnés dans D1 aurait ralenti chaque réponse ; mettre les événements dans KV aurait rendu toute analyse impossible.

## Les images

Une affiche n'est téléversée vers Telegram qu'une seule fois. Telegram renvoie alors un identifiant de fichier, conservé dans KV. Les envois suivants le réutilisent : ils sont plus rapides, et le site de l'Ambassade n'est plus sollicité.

## Les routes

| Route | Appelée par | Protection |
|---|---|---|
| `POST /webhook` | Telegram | Secret partagé avec Telegram |
| `PUT /admin/annonces` | Relevé | Secret d'administration |
| `GET /admin/abonnes` | Relevé, sauvegarde | Secret d'administration |
| `DELETE /admin/abonnes/<conversation>` | Relevé, si un abonné a bloqué le bot | Secret d'administration |
| `POST /admin/evenements` | Relevé, pour journaliser diffusions et alertes | Secret d'administration |
| `POST /admin/purge` | Relevé, à chaque passage | Secret d'administration |
| `POST /admin/rappels` | Relevé, après chaque alerte de suivi | Secret d'administration |
| `POST /admin/rappels/envoyer` | Exploitation, pour forcer l'envoi des rappels échus | Secret d'administration |

## La configuration

| Variable | Rôle |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Jeton du bot |
| `WEBHOOK_SECRET` | Secret attendu dans les appels de Telegram |
| `ADMIN_SECRET` | Secret attendu sur les routes d'administration |
| `CONTACT` | Contact affiché par `/confidentialite`, injecté au déploiement depuis une variable GitHub |
| `TELEGRAM_API` | Adresse de l'API Telegram ; remplacée par un simulateur dans les tests |

## Les tâches planifiées

| Heure de Paris | Action |
|---|---|
| 10 h | Lancement du relevé ; envoi des rappels de retrait arrivés à échéance |
| 19 h | Lancement du relevé |

Un rappel part quatorze jours après l'alerte de publication, puis il est effacé. `/stop` et la purge des inactifs effacent aussi les rappels en attente.

## Robustesse

- **Limite de recherches.** Au-delà de trente recherches en une heure, une conversation est priée de patienter. Le compte se fait dans D1, dont l'offre gratuite admet bien plus d'écritures que KV ; un compteur dans KV aurait épuisé son quota.

- **Bot bloqué.** Si un utilisateur a bloqué le bot, Telegram répond 403 : l'abonné est retiré, au lieu d'échouer indéfiniment à chaque diffusion.
- **Journalisation sans risque.** Une erreur d'écriture dans D1 est consignée dans les journaux mais n'empêche jamais la réponse à l'utilisateur.
- **Groupes ignorés.** Le bot ne répond qu'en conversation privée.
