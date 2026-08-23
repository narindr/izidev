---
name: recette
description: À invoquer avant toute ouverture à de vrais utilisateurs ou bascule de palier — passe exhaustive surfaces × rôles × viewports (× langues) par exécution réelle, corrections triviales seulement, restes consignés et rapport avec verdict préparé pour le PO.
---

# Recette

La recette est une session dédiée, en **lecture + corrections triviales
seulement**. Elle établit par exécution réelle l'état exact du produit — elle
ne le répare pas. Aucune donnée réelle n'est modifiée ; toute écriture de test
est déclarée et nettoyée, **nettoyage prouvé**.

## 1. Construire la grille — exhaustive, pas d'échantillon

1. **Surfaces** : énumérées depuis les points d'entrée RÉELS (le routeur, la
   navigation — pas la doc). Aucune surface omise ; la grille liste sa source
   d'énumération.
2. **Rôles** : un compte réel par rôle utilisateur (politique de comptes de
   test du cadrage, `docs/cadrage/04_SECURITE_ACCES.md`).
3. **Viewports** : ceux du projet (a minima mobile / desktop).
4. **Langues** : toutes, si le produit est multilingue.

La grille est un tableau surface × rôle × viewport (× langue), chaque cellule
recevant un verdict : ✅ / ✅ᶜ (corrigé trivialement) / ⚠️ (reste consigné).

## 2. Exécuter réellement

- Environnement cible (staging ou équivalent), parcours **cliqués**, captures
  nommées à l'appui.
- Mesures automatiques quand l'outillage le permet : débordements de layout,
  erreurs console, images cassées, clés de traduction brutes à l'écran.
- **Jamais conclure sur le visuel depuis le code seul** : ce qui n'a pas été
  affiché n'a pas été recetté.
- Re-prouver les **parcours métier de bout en bout** (le chemin critique du
  produit), pas seulement les écrans un à un.

## 3. Corriger le trivial, consigner tout le reste

1. **Corrections triviales seulement** en session de recette : coquille,
   libellé, style local. Chacune listée ligne à ligne dans le rapport
   (fichier, avant/après).
2. **Tout le reste = restes consignés, SANS code** : constat `fichier:ligne`,
   conséquence utilisateur concrète, sévérité :
   - **P0** — bloquant : casse un parcours ou expose une donnée ;
   - **P1** — majeur : dégrade sérieusement un parcours principal ;
   - **P2** — mineur : gêne réelle mais contournable ;
   - **P3** — cosmétique.
   L'ORCH en fera des chantiers à périmètres disjoints — pas cette session.

## 4. Rapport et verdict

Structure du rapport (`docs/RECETTE_<date>.md`) :

1. **Méthode** : date, environnement, comptes utilisés, outillage de mesure,
   écritures de test déclarées et preuve de leur nettoyage.
2. **La grille remplie** (verdict par cellule).
3. **Correctifs triviaux appliqués** (ligne à ligne).
4. **Restes consignés** par sévérité P0 → P3.
5. **Parcours métier bout-en-bout** re-prouvés.
6. **Synthèse pour {{PO}}** : « prêt / pas prêt » argumenté — bloqueurs
   restants, risques assumés, recommandation.

**Le verdict de bascule appartient au PO** : le rapport le prépare, il ne le
prend pas. Clore ensuite la session (skill `clore-session`) ; les restes
consignés partent au triage de l'ORCH.

Référence normative : `methode/04_QUALITE.md` §5 et
`methode/11_DESIGN_PRODUIT.md` (grille P0→P3) du repo izidev.

## Dégradation gracieuse

Sans accès aux outils (pas de navigateur pilotable, pas de captures) :
produire le document à copier-coller — la grille vide construite depuis les
points d'entrée réels + le mode opératoire cellule par cellule (quoi cliquer,
quoi observer, quelle preuve prendre), pour qu'un humain exécute la passe et
rapporte les verdicts.
