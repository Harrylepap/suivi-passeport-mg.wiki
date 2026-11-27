# 11. Installer

Cette page explique comment faire tourner sa propre instance du service, par exemple pour un autre consulat.

## Prérequis

- un bot Telegram créé auprès de BotFather ;
- un compte Cloudflare et un compte GitHub, en offre gratuite ;
- Node.js 24, Python 3.11 ou plus récent, Tesseract.

## Structure du dépôt

```
check.py                             point d'entrée du relevé
releve/                              relevé : site, lecture des affiches, diffusion, bilan
annonces.json                        base des affiches et des numéros lus
requirements.txt                     dépendances Python, versions figées
requirements-dev.txt                 dépendances de test : behave, coverage
tests/unitaires/                     tests unitaires du relevé
tests/integration/                   tests d'intégration du relevé
tests/outils/                        site, Telegram et Worker simulés ou locaux
tests/fixtures/                      affiches de référence et numéros attendus
features/                            scénarios Gherkin de bout en bout
worker/src/index.js                  réponses aux messages (Worker Cloudflare)
worker/migrations/                   schéma de la base D1
worker/test/                         tests unitaires, d'intégration et d'API du Worker
worker/wrangler.toml                 configuration du Worker
analytics/requetes.sql               requêtes d'analyse d'usage
assets/                              bannière, diagrammes de séquence, captures de tests
outils/visuels.py                    génère la bannière et les diagrammes de séquence
outils/captures.py                   lance les quatre niveaux de tests et en tire les captures
docs/registre-des-traitements.md     registre RGPD
.github/workflows/check.yml          relevé planifié
.github/workflows/ci.yml             tests, release et déploiement
.github/workflows/sauvegarde.yml     sauvegarde hebdomadaire chiffrée
.github/workflows/branche-cible.yml  contrôle de la branche des contributions
```

## 1. Créer le stockage et déployer le Worker

```
cd worker
npm ci
npx wrangler login
npx wrangler kv namespace create passeport-bot
npx wrangler d1 create passeport-bot
```

Reporter les deux identifiants obtenus dans `wrangler.toml`, puis :

```
npx wrangler d1 migrations apply passeport-bot --remote
npx wrangler deploy
```

## 2. Définir les secrets du Worker

```
npx wrangler secret put TELEGRAM_BOT_TOKEN
npx wrangler secret put WEBHOOK_SECRET
npx wrangler secret put ADMIN_SECRET
```

`WEBHOOK_SECRET` et `ADMIN_SECRET` sont deux chaînes aléatoires. La première authentifie les appels de Telegram, la seconde ceux du relevé.

## 3. Publier la base et brancher Telegram

Avec `TELEGRAM_BOT_TOKEN`, `WORKER_URL`, `ADMIN_SECRET` et `WEBHOOK_SECRET` dans l'environnement :

```
pip install -r requirements.txt
python check.py --publier
python check.py --setup
```

## 4. Configurer le dépôt GitHub

| Nom | Type | Rôle |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | Secret | Jeton du bot |
| `WORKER_URL` | Secret | Adresse du Worker |
| `ADMIN_SECRET` | Secret | Secret partagé avec le Worker |
| `TELEGRAM_CHAT_ID` | Secret | Conversation de l'administrateur, pour les alertes |
| `CLOUDFLARE_API_TOKEN` | Secret | Jeton Cloudflare avec les droits Workers, KV et D1 en écriture |
| `SAUVEGARDE_PHRASE` | Secret | Phrase secrète de chiffrement des sauvegardes |
| `CONTACT` | Variable | Pseudo Telegram affiché par `/confidentialite` pour les demandes RGPD |

Enfin, un jeton GitHub à fins précises, limité au dépôt et à la permission « Actions » en écriture, à enregistrer dans le Worker : `npx wrangler secret put GITHUB_DISPATCH_TOKEN`. C'est lui qui permet à la tâche planifiée de lancer le relevé.

Le relevé, la sauvegarde et le pipeline démarrent ensuite seuls. Le relevé peut aussi se lancer à la main depuis l'onglet Actions.

## Développer en local

Les secrets locaux du Worker se placent dans `worker/.dev.vars`, exclu de git. Pour lancer les tests, voir [Tester](06-Tester).

## Licences des composants

Le code est sous licence MIT. Les listes et les images restent la propriété de l'Ambassade de Madagascar en France.

| Composant | Usage | Licence |
|---|---|---|
| Tesseract | Reconnaissance de caractères | Apache 2.0 |
| Pillow | Traitement des images | MIT-CMU |
| NumPy | Calcul sur les pixels | BSD 3 clauses |
| behave | Scénarios Gherkin | BSD 2 clauses |
| coverage | Mesure de couverture | Apache 2.0 |
| Wrangler | Déploiement du Worker | MIT ou Apache 2.0 |
