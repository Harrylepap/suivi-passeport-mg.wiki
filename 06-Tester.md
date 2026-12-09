# 06. Tester

La stratégie est celle de l'[engineering playbook](https://github.com/Harrylepap/engineering-playbook/blob/main/03-tester.md). Cette page montre comment elle s'applique ici.

## Une question par niveau

| Niveau | La question | Ce qu'il touche | Où | Tests |
|---|---|---|---|---|
| Unitaire `*Test` | Cette règle de gestion est-elle juste ? | Une fonction, sans réseau ni base | `tests/unitaires/`, `worker/test/unitaire/` | 35 |
| Intégration `*IT` | Ce composant parle-t-il correctement à ses dépendances ? | Tesseract réel et site simulé ; Worker et base D1 locale | `tests/integration/`, `worker/test/integration/` | 11 |
| API `*ApiScenario` | Le contrat tient-il, vu de l'extérieur ? | Le Worker démarré, appelé comme Telegram | `worker/test/api/` | 19 |
| Bout en bout | Le parcours utilisateur fonctionne-t-il ? | Relevé, lecture des affiches et Worker réels | `features/` | 6 scénarios |

## Les partenaires simulés

| Partenaire | Dans les tests |
|---|---|
| Site de l'Ambassade | Simulé : liste des annonces en JSON, précédée des avertissements PHP du vrai site, et trois affiches de référence |
| API Telegram | Simulée : enregistre chaque appel et répond comme le vrai service, identifiant de fichier compris |
| Workers KV et D1 | Réels, en local, par `wrangler dev` |
| Tesseract | Réel |

Le Worker de test démarre avec un fichier d'environnement fictif, qui remplace `.dev.vars`. Aucun test ne touche le vrai Telegram ni le vrai site.

## Les règles appliquées

**Boîte noire au-dessus de l'unitaire.** Un scénario d'API envoie un message au webhook et observe ce que le faux Telegram reçoit. Il ne lit jamais la base. Pour vérifier qu'un numéro est suivi, il demande `/suivis`, comme le ferait l'utilisateur. Seuls les tests d'intégration du Worker interrogent D1, puisque leur question porte sur elle.

**Pas de données préchargées.** Chaque exécution part d'une base vide. Un scénario crée ce dont il a besoin par les chemins réels : la base de numéros par la route qu'emprunte le relevé, un abonné en lui faisant envoyer un message. Chaque scénario utilise sa propre conversation.

**Le même test, partout.** Les adresses du site, de Telegram et du Worker se règlent par variables d'environnement. Le code ne sait pas s'il tourne en test ou en production.

## Un scénario de bout en bout

```gherkin
# language: fr
Fonctionnalité: Être prévenu de la publication de son numéro

  Contexte:
    Étant donné que l'Ambassade a publié les listes "BEG 2025-016"
    Et que le relevé est passé

  Scénario: Mon numéro suivi paraît dans une nouvelle liste
    Étant donné que j'ai envoyé "2026-61191" au bot
    Quand l'Ambassade publie la liste "BEG 2026-066"
    Et que le relevé passe
    Alors je reçois l'annonce "Nouvelle liste publiée le 24/11/2026"
    Et l'annonce rappelle la publication précédente du "16/05/2025"
    Et je reçois l'alerte "2026-61191 est publié"
```

Derrière ces lignes : le vrai `check.py` interroge le site simulé, Tesseract lit la vraie affiche, le vrai Worker répond avec une vraie base, et le faux Telegram enregistre ce que l'utilisateur aurait reçu.

## Les affiches de référence

| Affiche | Difficulté |
|---|---|
| BEG 2025-016 | Capture basse résolution, cadre orange |
| BEG 2025-038 | Tableau à traits épais, deux années mêlées |
| BEG 2026-066 | Export net sur deux colonnes |

Leurs numéros ont été relevés à l'œil. Leur lecture complète doit les rendre exactement, ni plus ni moins.

## Lancer les tests

```
pip install -r requirements-dev.txt
python -m unittest discover -s tests/unitaires -t . -v
python -m unittest discover -s tests/integration -p "test_*_it.py" -t . -v
cd worker && npm ci && npm test
cd .. && PYTHONPATH=. python -m behave
```

L'intégration du relevé et le bout en bout exigent Tesseract. Le bout en bout démarre lui-même le Worker en local.

## La couverture

Elle s'affiche dans le résumé de chaque exécution de la CI, pour repérer les angles morts, sans seuil imposé. Les unitaires et l'intégration couvrent la moitié du relevé ; la diffusion et les alertes sont couvertes par le bout en bout.
