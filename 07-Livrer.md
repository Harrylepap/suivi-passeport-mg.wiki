# 07. Livrer

## Les branches

| Branche | Rôle | Qui y écrit |
|---|---|---|
| `develop` | Reçoit toutes les contributions | Demandes de fusion |
| `main` | Version en service | Le mainteneur, en fusionnant `develop` |
| `sauvegarde` | Copies chiffrées des données | Le workflow de sauvegarde |

Une demande de fusion ouverte vers `main` depuis une autre branche que `develop` est refusée automatiquement. `main` et `develop` ne peuvent être ni supprimées ni réécrites par un envoi forcé.

## Le pipeline

```
Unitaires ──┬── Intégration ──┐
            └── API ──────────┴── Bout en bout ── Release ── Déploiement
```

| Étape | Déclencheur | Ce qui se passe |
|---|---|---|
| Unitaires | Tout envoi, toute demande de fusion | Règles de gestion du relevé et du Worker, couverture affichée |
| Intégration et API | Après les unitaires, en parallèle | Tesseract, base D1 locale, Worker démarré |
| Bout en bout | Après l'intégration et l'API | Scénarios Gherkin |
| Release | Envoi sur `main`, si tout a réussi | Release `v1.N` créée avec ses notes de version |
| Déploiement | Après la release | Migrations D1 appliquées, puis Worker publié et étiqueté du numéro de release |

Les niveaux rapides passent d'abord : une règle de gestion cassée est signalée en une minute, sans attendre le démarrage d'un Worker.

## Les migrations

Le schéma de D1 évolue par fichiers numérotés dans `worker/migrations/`. Une migration ne se modifie jamais une fois appliquée : on en ajoute une nouvelle. Le déploiement les applique avant de publier le Worker, si bien que le code ne rencontre jamais un schéma plus ancien que celui qu'il attend.

## Les dépendances

Tout est figé : versions Python dans `requirements.txt` et `requirements-dev.txt`, versions Node dans `package-lock.json`, versions des actions GitHub, image d'exécution `ubuntu-24.04`. Une montée de version est un changement comme un autre, testé par le pipeline.

## Les workflows

| Fichier | Rôle |
|---|---|
| `ci.yml` | Tests, release et déploiement |
| `check.yml` | Relevé, lancé à 11 h et 19 h par la tâche planifiée du Worker, ou à la main |
| `sauvegarde.yml` | Sauvegarde chiffrée du dimanche |
| `branche-cible.yml` | Refus des demandes de fusion vers `main` qui ne viennent pas de `develop` |

## Les secrets et variables

| Nom | Type | Usage |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | Secret | Relevé, alertes |
| `WORKER_URL` | Secret | Relevé, sauvegarde |
| `ADMIN_SECRET` | Secret | Relevé, sauvegarde |
| `TELEGRAM_CHAT_ID` | Secret | Alertes à l'administrateur |
| `CLOUDFLARE_API_TOKEN` | Secret | Déploiement, migrations, sauvegarde |
| `SAUVEGARDE_PHRASE` | Secret | Chiffrement des sauvegardes |
| `CONTACT` | Variable | Contact affiché par `/confidentialite` |

Les demandes de fusion venant d'un fork n'ont accès à aucun secret, et rien ne se déploie depuis une autre branche que `main`.
