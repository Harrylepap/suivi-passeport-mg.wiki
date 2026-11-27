# 09. Données personnelles

## Ce qui est enregistré

| Donnée | Pourquoi | Où |
|---|---|---|
| Identifiant de conversation Telegram | Répondre, prévenir | KV et D1 |
| Prénom, nom et pseudonyme publics | Analyse d'usage | D1 |
| Langue de l'application | Analyse d'usage | D1 |
| Numéros suivis | Prévenir de leur publication | KV |
| Rappel de retrait | Rappeler d'aller retirer le passeport, quatorze jours après la publication | KV, effacé à l'envoi |
| Numéros recherchés, date et résultat | Analyse d'usage | D1 |

Ni numéro de téléphone, ni localisation, ni texte libre des messages. Telegram ne transmet d'ailleurs jamais le numéro de téléphone à un bot.

## Base légale

| Traitement | Base légale |
|---|---|
| Fonctionnement du service : recherche, suivi, annonces | Exécution du service demandé par la personne |
| Mesure d'usage et amélioration | Intérêt légitime, avec information et droit d'opposition |

## Information

La commande `/confidentialite` décrit les données enregistrées, leur usage, leur durée de conservation, les droits de chacun et le contact pour les exercer. Ce contact est défini par la variable GitHub `CONTACT` et injecté au déploiement.

## Durée de conservation

| Événement | Effet |
|---|---|
| Commande `/stop` | Effacement immédiat : inscription, numéros suivis, fiche, historique |
| 12 mois sans aucun message | Effacement automatique au relevé suivant, et un dernier message pour expliquer comment revenir |
| Sauvegardes | Quatre semaines au plus, sans historique |

## Sécurité

- Accès aux données réservé au compte Cloudflare de l'administrateur.
- Sauvegardes chiffrées en AES-256, dérivation de clé PBKDF2 à 600 000 itérations.
- Aucune donnée d'utilisateur ni aucun secret dans le dépôt public ou son historique.
- Tests exécutés avec des secrets et des identifiants fictifs.

## Registre

Le [registre des activités de traitement](https://github.com/Harrylepap/suivi-passeport-mg/blob/main/docs/registre-des-traitements.md) détaille chaque traitement, les hébergeurs et l'exercice des droits.
