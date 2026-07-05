> ⚠️ TEMPLATE — à remplir en **session de cadrage** si le produit a une
> interface (l'agent propose, {{PO}} arbitre ; décisions `D-xxx` consignées).
> Une fois complet : datez le gel, supprimez ce bandeau.

# 03 — Surfaces & UX de {{PROJET}}

> **GELÉ le AAAA-MM-JJ** (D-xxx…). La méthode design complète — 10 principes,
> processus en 7 étapes, grille de sévérité P0→P3 — est dans la méthode IZIDEV,
> `methode/11_DESIGN_PRODUIT.md` du repo izidev. Ce document gèle ce qui est
> PROPRE au projet : surfaces, parcours, états, invariants.

## §1 — Surfaces × rôles

**Un point d'entrée par tâche.** Les surfaces sont énumérées EXHAUSTIVEMENT —
et, dès qu'il existe, depuis le routeur réel : c'est cette liste que la recette
balaie, aucune surface omise.

| Surface | Rôle(s) | Tâche accomplie | Point d'entrée |
|---|---|---|---|
| <ex. Catalogue> | <client> | trouver et commander | `/catalogue` |
| <…> | | | |

## §2 — Parcours principaux (bout en bout)

Chaque parcours sera re-prouvé en recette, du premier écran au résultat métier :

- <ex. « le client passe commande » : connexion → catalogue → panier →
  validation interne → confirmation>
- <…>

## §3 — Les états de chaque surface

Chaque surface conçoit **TOUS ses états atteignables** — pas seulement le cas
nominal : **chargement · vide · clairsemé · peuplé · erreur · permission
refusée · données périmées · action destructive** — sur chaque viewport retenu.
Un état non conçu est un état cassé qu'on découvrira en production.

- **Viewports retenus** : <ex. 320 / 768 / 1280 px> (D-xxx)
- **Langues** (si i18n) : <…> (D-xxx)

## §4 — Invariants design gelés (le design ne les casse JAMAIS)

Les vérités d'interface propres au projet, chacune adossée à sa décision —
elles priment sur tout choix esthétique ultérieur :

- <ex. plancher de taille de texte, cibles tactiles minimales, zone d'affichage
  garantie par le serveur, aucun libellé en dur si i18n> (D-xxx)
- <…>
