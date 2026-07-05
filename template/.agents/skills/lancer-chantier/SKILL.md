---
name: lancer-chantier
description: À invoquer quand une session prend en charge un chantier C-XX préparé au board (prompt de chantier reçu, ou ligne PRÊT à claimer) — claim anti-doublon, exécution contre la checklist gelée avec les garde-fous anti-pièges, preuves, PR et merge.
---

# Lancer un chantier

Un chantier (`C-XX`) est une unité de travail à **périmètre de fichiers
exclusif**, coordonnée par le board `docs/CHANTIERS.md`. Cette session en est
la main : elle construit, prouve, merge — et n'écrit **jamais** hors de son
périmètre ni dans les fichiers d'état globaux.

## 1. Claim

1. Rituel de démarrage **complet** (skill `demarrer-session`), dont le
   **claim anti-doublon** : si la ligne du board est déjà `EN COURS` avec une
   PR draft ouverte par quelqu'un d'autre → **s'arrêter et le signaler**.
2. Board : passer SA ligne en `EN COURS` (porteur, session `C-XX.n`, jetons
   attribués par l'ORCH — **jamais auto-attribués**).
3. Créer `docs/chantiers/C-XX.md` depuis `docs/chantiers/TEMPLATE_CHANTIER.md` :
   identité, périmètre exclusif, jetons, arbitrages `D-xxx` reçus.
4. Créer la branche et **ouvrir la PR draft tôt** (dès le premier commit) —
   elle rend le chantier visible et claim-proof.

## 2. Exécuter — contre la checklist, dans le périmètre

- La spec est **gelée avant le code**. Si elle ne l'est pas : skill
  `rediger-spec` d'abord — pas d'exception.
- Chaque tâche sert un item de la checklist ; ce qui ne sert aucun item est
  hors périmètre → **signaler, ne pas faire**.
- Garde-fous contre les huit pièges de l'exécutant IA :

| Piège | Parade |
|---|---|
| réinventer la roue | chercher l'existant d'abord ; réutiliser ce que cite la spec |
| mauvaise bibliothèque | libs imposées par la spec ; versions = lockfile ; nouveauté = veille datée |
| mauvais emplacement | respecter le périmètre §4 ; lire la structure avant de créer |
| casser une régression | **relire ENTIÈREMENT tout fichier avant de le modifier** ; relancer la suite complète |
| ignorer l'UX | concevoir chaque état atteignable ; jamais conclure sur le visuel depuis le code |
| implémenter dans le flou | ambiguïté = question groupée au PO AVANT, jamais de supposition |
| mentir sur la complétion | **jamais cocher une case sans preuve d'exécution collée** |
| ne pas apprendre du passé | décisions, leçons et `C-XX.md` précédent lus au démarrage |

- **Commit + push ≤ 30 minutes** quand du code change (assurance anti-perte).
- **`C-XX.md` à jour à CHAQUE push** : état, preuves, arbitrages reçus, et le
  **prompt de reprise `C-XX.(n+1)` à jour** — l'assurance-vie du chantier.
- Écriture exceptionnelle dans une ressource dont on n'a pas le jeton :
  **déclarée** dans `C-XX.md` (quoi, où, comment annuler), **idempotente**,
  **hors de la fenêtre** d'activité du porteur du jeton.
- **Interdit d'écrire** dans `SESSION_STATE.md`, `JOURNAL.md`, `GO_LIVE.md` :
  domaine exclusif de l'ORCH (règle R-4).

## 3. Prouver

- **Exécution réelle** case par case : tests exécutés, parcours cliqués,
  données réelles ou représentatives. Preuves collées dans le record
  d'exécution de la spec (§7) et dans `C-XX.md`.
- Chantier non trivial (nouvelle surface, écriture de données, sécurité,
  migration) : **revue adversariale** avant merge (skill `revue-adversariale`).

## 4. Merger

1. La PR cite la checklist (`§X.Y → ✅`) avec ses preuves — c'est un dossier
   de preuve, pas une formalité.
2. Rebase sur `main`, gates re-verts, **puis** merge. Deux PR prêtes en même
   temps : l'ordre du board fait foi (la plus ancienne d'abord).
3. **L'agent merge lui-même** quand la PR est verte et relue et que rien
   d'irréversible n'est en jeu (les cinq classes de GO — prod, dépense,
   message externe, suppression de données, changement de périmètre — =
   GO humain explicite).
4. Board : ligne → `MERGÉ` (**jamais de retour arrière de statut**) ; bilan
   final + preuves dans `C-XX.md`.

## 5. Saturation ou interruption

Clore proprement (skill `clore-session`) : `C-XX.md` à jour, PR draft
ouverte, prompt de reprise `C-XX.(n+1)` collé dans le chat. La session
suivante reprend sans archéologie.

Référence normative : `methode/06_PARALLELISME.md` et `methode/04_QUALITE.md`
du repo izidev.

## Dégradation gracieuse

Sans accès aux outils (pas de git, pas d'écriture de fichiers), produire les
documents à copier-coller : le contenu de `C-XX.md`, la mise à jour de la
ligne du board, et les diffs ou fichiers complets à appliquer, chacun précédé
de son chemin — un humain les committe et ouvre la PR.
