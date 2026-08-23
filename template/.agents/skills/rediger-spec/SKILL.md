---
name: rediger-spec
description: À invoquer pour transformer une slice du cadrage (ou tout chantier non trivial) en spec gelée, AVANT tout code — produit la conception, la checklist d'acceptation vérifiable par exécution, les questions groupées au PO et le gate de readiness PASS/CONCERNS/FAIL.
---

# Rédiger une spec

La spec est le contrat auto-suffisant d'une tranche : une session qui ne sait
rien d'autre doit pouvoir la construire. **Pas de code tant que la checklist
n'est pas gelée** — c'est la règle la plus rentable de la méthode.

## 0. Entrées (à lire avant d'écrire)

1. La slice dans `docs/cadrage/05_SLICES.md` (objectif, dépendances, preuve
   de fini) et les documents de cadrage du sujet.
2. `docs/DECISIONS.md` — les décisions qui bornent la conception.
3. Les specs voisines déjà livrées (`docs/specs/`) — apprendre du passé :
   conventions, pièges notés, composants réutilisables.
4. Le code existant que la tranche touchera — lire les fichiers réels, pas
   les supposer.

## 1. Rédiger — structure imposée (modèle : `docs/specs/TEMPLATE_SPEC.md`)

- **§0 Méta** : slice d'origine, décisions liées, statut (`BROUILLON`, puis
  `GELÉE le AAAA-MM-JJ`).
- **§1 Objectif & invariants** : ce que la tranche rend vrai ; les invariants
  non négociables ; les **interdits explicites** (ce que la tranche ne fait
  PAS, ce qu'elle ne touche PAS).
- **§2 Conception** : les mécanismes tranchés. Chaque micro-décision
  d'implémentation est numérotée `D-Sxx-n` avec sa justification — elles
  seront consolidées dans `docs/DECISIONS.md` par l'ORCH.
- **§3 CHECKLIST D'ACCEPTATION — vérifiable par EXÉCUTION.** Chaque case :
  un **fait observable** + la **preuve attendue** (commande et sa sortie,
  parcours cliqué et sa capture, mesure chiffrée). Jamais « le code est
  propre » ni « X est implémenté ». Test d'écriture : si on ne sait pas dire
  quelle exécution prouvera la case, la case est mal écrite. « Le build
  passe » ≠ « la feature marche ».
- **§4 Périmètre de fichiers** : liste des fichiers/dossiers touchés
  (périmètre EXCLUSIF si le travail partira en chantier parallèle) + liste
  « NE PAS toucher ».
- **§5 Plan de tâches** : chaque tâche mappée à un item de la checklist
  (`(AC : §3.n)`) ; une tâche qui ne sert aucun item est hors périmètre.
- **§6 Gate de readiness** (voir §3 ci-dessous).
- **§7 Record d'exécution** : vide au gel — rempli au build (outil/modèle
  utilisé, écarts à la spec, liste des fichiers modifiés, preuves).

## 2. Questions au PO — AVANT le gel

**Toute décision manquante est une question à {{PO}} AVANT le code — jamais
une supposition silencieuse.** Les grouper en un seul lot, chacune avec une
recommandation argumentée. Consigner chaque réponse en `D-xxx` dans
`docs/DECISIONS.md` le jour même. Tant qu'une question bloquante est ouverte,
la spec reste `BROUILLON`.

## 3. Gate de readiness — verdict écrit dans la spec (§6)

Auto-évaluation honnête avant de geler :

- toutes les décisions nécessaires sont-elles arbitrées et citées ?
- chaque case de §3 est-elle exécutable telle quelle (environnement, données,
  comptes disponibles) ?
- le périmètre §4 est-il réaliste, ses dépendances sont-elles mergées ?

Verdict :
- **PASS** — geler et dater ; le code peut commencer.
- **CONCERNS** — réserves nommées, non bloquantes : les LISTER dans la spec
  et geler en connaissance de cause.
- **FAIL** — une ambiguïté rend la checklist invérifiable : retour aux §1-§2
  (et au PO si besoin). **Pas de gel, pas de code.**

## 4. Le gel

Bandeau en tête : « Spec **GELÉE** le AAAA-MM-JJ — checklist d'acceptation
figée AVANT tout code. » Après le gel, toute modification passe par une
nouvelle décision consignée qui cite ce qu'elle révise — jamais de réécriture
silencieuse. Committer, pousser, PR.

Référence normative : `methode/04_QUALITE.md` du repo izidev.

## Dégradation gracieuse

Sans accès aux outils (pas de lecture du repo, pas d'écriture), produire les
documents à copier-coller : la spec complète en bloc de code avec son chemin
de destination (`docs/specs/…`), précédée du lot de questions au PO — en
signalant explicitement que les entrées §0 n'ont pas pu être lues et doivent
être vérifiées avant le gel.
