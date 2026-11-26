# 03. Lire les affiches

## Pourquoi c'est difficile

Les affiches publiées depuis novembre 2024 n'ont rien d'homogène :

- des exports nets en 1654 × 2339 pixels, et des captures d'écran de 670 pixels de large ;
- un cadre orange sur certaines, un drapeau en en-tête sur toutes ;
- des tableaux à traits fins ou épais, sur une ou deux colonnes ;
- des tirets simples, longs ou absents entre l'année et le numéro.

Appliqué tel quel, Tesseract ratait des listes entières et produisait des années impossibles : `2005-51700` au lieu de `2025-51700`, `2025-5052` au lieu de `2025-50520`.

## La chaîne de lecture

1. **Trois tailles.** L'image est mise à l'échelle à 1 800, 2 400 et 3 200 pixels de large. Une petite capture agrandie se lit mieux, et chaque taille commet des erreurs différentes.
2. **Binarisation sur le canal le plus clair.** Chaque pixel prend la valeur de son canal le plus fort, puis un seuil à 160 sépare le noir du reste. Le texte noir reste noir ; l'orange du cadre et les couleurs du drapeau deviennent blancs.
3. **Suppression des traits du tableau.** Un pixel sombre qui appartient à une suite horizontale ou verticale plus longue qu'un trentième de la largeur est un trait, pas une lettre : il est effacé. Le calcul repose sur des sommes cumulées NumPy, en temps linéaire, sans boucle Python.
4. **Deux modes de mise en page.** Chaque image préparée est lue par Tesseract en mode « bloc de texte » (`--psm 6`) et en mode « texte épars » (`--psm 11`).
5. **Vote.** Les six lectures sont comparées. Un numéro n'est retenu que si deux lectures au moins le donnent.

Le motif reconnu est une année de quatre chiffres, un séparateur facultatif, puis quatre à six chiffres. Le numéro d'affiche, `BEG 2026-066`, n'a que trois chiffres et n'est donc jamais confondu avec une quittance. Les numéros de téléphone ne correspondent pas au motif.

## Comment le réglage a été choisi

Sur mesures, pas à l'intuition. Une vingtaine de variantes (tailles, seuils, modes, prétraitements) ont été comparées sur les 136 affiches. Faute de vérité terrain pour toutes, l'indicateur retenu est le nombre de numéros aberrants, c'est-à-dire d'une année hors 2023 à 2026 ou d'une longueur anormale :

| Variante | Numéros aberrants |
|---|---|
| Tesseract seul, image d'origine | 232 |
| Agrandissement seul | 8 à 28 selon la taille |
| Chaîne complète et vote | 1 |

Trois affiches représentatives ont été lues à l'œil et servent d'étalon dans les [tests d'intégration](06-Tester).

## Les garde-fous

- **Alerte de lecture.** Si une nouvelle affiche donne zéro numéro, moins de 10 ou plus de 30, l'administrateur reçoit un message pour vérifier à la main. Les affiches comptent habituellement entre 10 et 25 numéros.
- **Nouvel essai.** Une affiche dont la lecture a échoué est relue au relevé suivant.
- **Prudence affichée.** Chaque réponse du bot qui montre une affiche rappelle de vérifier le numéro sur l'image.

## Limites connues

- Une affiche très floue ou photographiée de biais peut perdre des numéros.
- Un numéro ne peut pas être « deviné » : s'il n'est lu que par une seule des six lectures, il est écarté. Le service préfère manquer un numéro qu'en inventer un.
