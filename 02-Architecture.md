# 02. Architecture

## Pourquoi deux briques

Le service fait deux choses aux besoins opposés.

| | Lire les affiches | Répondre aux messages |
|---|---|---|
| Fréquence | Deux fois par jour | À tout moment |
| Durée | Plusieurs secondes par image | Quelques millisecondes |
| Dépendances | Tesseract, Pillow, NumPy | Aucune |
| Exigence | Exactitude | Disponibilité |

Les réunir sur un même serveur obligerait à payer une machine allumée en permanence pour un calcul qui ne tourne que quelques minutes par jour. Les séparer permet de placer chacune là où elle coûte le moins.

## Vue d'ensemble

```mermaid
flowchart LR
    U([Utilisateur]) <-->|messages| TG[API Telegram]
    TG -->|webhook signé| W[Cloudflare Worker]
    W <--> KV[(Workers KV)]
    W <--> D1[(D1 SQLite)]
    W -.->|tâche planifiée, 10 h et 19 h| R
    S[Site de l'Ambassade] -->|1 requête| R[GitHub Actions : relevé]
    R -->|base des numéros| W
    R -->|annonces, alertes| TG
    R -->|annonces.json| G[(Dépôt Git)]
    D1 -.->|chaque dimanche, chiffré| B[(Branche sauvegarde)]
```

## Les briques

| Brique | Rôle | Hébergement | Détail |
|---|---|---|---|
| Relevé (`check.py`) | Détecte les nouvelles affiches, les lit, publie la base, diffuse | GitHub Actions | [Le relevé](05-Le-releve), [Lire les affiches](03-Lire-les-affiches) |
| Worker (`worker/src/index.js`) | Répond aux messages et aux boutons | Cloudflare Workers | [Le Worker](04-Le-Worker) |
| Workers KV | Base des numéros, abonnés et numéros suivis, identifiants d'images | Cloudflare | [Le Worker](04-Le-Worker) |
| D1 | Identité des utilisateurs et événements d'usage | Cloudflare | [Données personnelles](09-Donnees-personnelles) |
| `annonces.json` | Mémoire du relevé : affiches connues et numéros lus | Dépôt Git | [Le relevé](05-Le-releve) |
| Branche `sauvegarde` | Copies chiffrées de D1 et des abonnés | Dépôt Git | [Exploiter](08-Exploiter) |

## Les flux

**Une recherche.** Telegram transmet le message au Worker, qui accuse réception immédiatement, puis consulte la base dans KV, journalise la recherche dans D1 et répond par l'API Telegram.

**Un relevé.** GitHub Actions lance `check.py`, qui interroge le site une fois, compare la liste à `annonces.json`, télécharge et lit les nouvelles affiches, publie la base au Worker, annonce la publication aux abonnés et alerte ceux dont un numéro vient de paraître.

Les deux flux sont détaillés, étape par étape, dans les diagrammes de séquence du [README](https://github.com/Harrylepap/suivi-passeport-mg#déroulé).

## Ce qui ne passe jamais par le dépôt

Le dépôt est public. Il ne contient ni secret ni donnée d'utilisateur en clair : les secrets vivent dans les coffres de GitHub et de Cloudflare, les données d'utilisateurs dans KV et D1, et les sauvegardes y sont chiffrées.
