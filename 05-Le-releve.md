# 05. Le relevé

## Ce qu'il fait

À chaque passage, `check.py` :

1. interroge une fois l'interface qui alimente la page des annonces ;
2. compare la liste reçue aux affiches connues dans `annonces.json` ;
3. télécharge et lit chaque nouvelle affiche ;
4. enregistre la base et la publie au Worker ;
5. annonce la publication aux abonnés, un message par jour de publication ;
6. alerte les personnes dont un numéro suivi vient de paraître ;
7. relit les affiches dont la lecture avait échoué ;
8. demande au Worker d'effacer les personnes inactives depuis 12 mois.
9. vérifie que le Worker répond et que Telegram lui transmet bien les messages ;
10. envoie à l'administrateur un bilan : les nouvelles affiches, ou « aucune nouvelle affiche » avec la date de la dernière publication, puis l'état du bot. Ce bilan sert aussi de témoin : son absence signale un relevé qui n'a pas tourné.

## Lire le site

La page des annonces est vide en HTML : le tableau est chargé ensuite par un appel `POST` à `liste_quittance`, qui renvoie du JSON. Le site ajoute devant ce JSON des avertissements PHP en HTML ; le relevé les ignore et lit à partir de `{"draw"`. Si la réponse ne contient plus de JSON ou plus aucune affiche, le relevé échoue bruyamment plutôt que de conclure qu'il n'y a rien de nouveau.

## Respecter le site source

Chaque passage fait une seule requête de liste. Une affiche est téléchargée au plus deux fois dans toute sa vie : par le relevé pour la lire, puis par le Worker au premier affichage. Les 136 affiches historiques ont été indexées une seule fois et ne sont plus jamais redemandées.

## La planification

Le relevé tourne à 11 h et à 19 h, heure de Paris. GitHub Actions ne connaît que l'heure UTC et ne garantit pas l'heure d'exécution : un passage prévu à 18 h UTC a déjà été lancé à 1 h 54. Le workflow est donc construit pour tolérer ces écarts :

| Mesure | Raison |
|---|---|
| Quatre créneaux UTC : 9 h, 10 h, 17 h, 18 h | Couvrir l'heure d'hiver et l'heure d'été |
| Déclenchement à 7 minutes après l'heure | Éviter l'heure pile, où la plateforme est saturée |
| Garde fondée sur le créneau prévu | Un passage en retard s'exécute quand même, et seuls les créneaux qui tombent à 11 h ou 19 h à Paris passent |
| Rattrapage naturel | Un passage manqué n'a pas de conséquence : le suivant traite toutes les affiches parues entre-temps |

## L'annonce aux abonnés

Les nouvelles affiches sont regroupées par jour de mise en ligne, lu dans le nom du fichier image (`form_affiche_20261124181658…`). Chaque jour donne un seul message texte, sans image :

```
3 nouvelles listes publiées le 24/11/2026
• BEG 2026-064 · 24 numéros
• BEG 2026-065 · 25 numéros
• BEG 2026-066 · 25 numéros

Publication précédente : le 19/11/2026
• BEG 2026-063 · 25 numéros

Envoyez votre numéro de quittance pour savoir s'il en fait partie.
[ Voir les listes officielles ]
```

L'image n'apporte rien à la majorité des abonnés, qui ne figurent pas sur la liste. Elle est réservée aux messages où elle sert à vérifier : la réponse à une recherche et l'alerte personnelle.

## L'ordre des écritures

Une affiche est enregistrée dans `annonces.json` avant d'être annoncée. En cas de panne au milieu d'une diffusion, personne ne reçoit la même annonce deux fois au passage suivant ; au pire, quelques abonnés manquent une annonce, mais ils restent prévenus de leurs propres numéros, et la recherche reste juste.

## Les options

| Option | Effet |
|---|---|
| (aucune) | Relevé complet |
| `--dry-run` | Affiche les nouvelles affiches sans rien envoyer ni enregistrer |
| `--publier` | Publie la base au Worker |
| `--setup` | Branche Telegram sur le Worker et définit le menu et la présentation du bot |

## La configuration

| Variable | Rôle |
|---|---|
| `TELEGRAM_BOT_TOKEN`, `WORKER_URL`, `ADMIN_SECRET` | Accès au bot et au Worker |
| `TELEGRAM_CHAT_ID` | Conversation de l'administrateur, pour les alertes |
| `SITE_ANNONCES_URL`, `TELEGRAM_API_URL`, `ANNONCES_JSON` | Adresses du site, de Telegram et de la base ; remplacées dans les tests |
