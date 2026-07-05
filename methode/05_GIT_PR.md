# Git, PR et garde-fous CI

> **Ce que ce document régit** : le flux git — branches, commits, PR, merge,
> ménage — et le rôle de la CI comme garde-fou exécutable.
> **Ce qu'il ne régit pas** : les preuves dont la PR est le dossier (voir
> [04_QUALITE.md](04_QUALITE.md)), le séquencement des merges entre chantiers
> parallèles (voir [06_PARALLELISME.md](06_PARALLELISME.md), règle R-5), la
> protection des secrets et le scan en CI (voir [09_SECURITE.md](09_SECURITE.md)).

## 1. Les règles de flux

1. **Jamais de push direct sur `main`. PR systématique, draft d'abord.**
   `main` est la source propre unique d'où repart toute session suivante :
   elle ne reçoit que des PR vertes, relues, prouvées.
2. **Ouvrir la PR draft TÔT** — dès le premier commit : la CI tourne, le
   travail est visible, et en mode chantier le claim est matérialisé
   ([06_PARALLELISME.md](06_PARALLELISME.md)).
3. **Commit + push ≤ 30 minutes quand du code change.** Une session peut
   mourir à tout instant ([03_SESSIONS.md](03_SESSIONS.md)) : le travail non
   poussé n'existe pas. Ce rythme est l'assurance-vie de la session, pas une
   coquetterie de style.
4. **Rebase sur `main` avant de passer la PR en ready**, gates re-verts après
   rebase, PUIS merge. Deux PR prêtes en même temps → l'ordre du board fait
   foi ([06_PARALLELISME.md](06_PARALLELISME.md), R-5).
5. **L'agent merge LUI-MÊME.** Une fois la PR verte, relue et ses preuves
   citées, l'agent exécute draft → ready → merge. **Ne pas attendre pour
   rien** : si aucune vérification objective ne manque, on merge. Le GO
   humain est réservé à l'**irréversible** — les cinq classes de GO
   ([07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md) §3).
6. **Merger avant de clore.** On ne lance pas la session suivante en laissant
   derrière soi une PR prête non mergée. Seule exception : la saturation de
   contexte, où la PR draft reste ouverte avec le prompt de reprise
   ([03_SESSIONS.md](03_SESSIONS.md)).
7. **Ménage des branches** : ne garder sur le remote que `main` et les
   branches à PR ouverte. Le ménage se fait au fil de l'eau, pas en fin de
   projet — le projet pilote a accumulé une soixantaine de branches mortes
   avant de poser cette règle.

## 2. Commits

1. **Message à l'impératif**, préfixé de l'ID de chantier le cas échéant :
   `[C-02] Ajoute l'import des clients (spec S02 §3.2)`.
2. **Un commit = une intention.** Le POURQUOI en corps de message quand il
   n'est pas évident ; la décision (`D-xxx`) citée quand le commit l'applique.
3. **Jamais de force-push sur une branche partagée** ; jamais réécrire un
   historique déjà poussé et relu.
4. Le nommage des branches suit la convention du projet — certains outils
   imposent leur propre préfixe de branche ; la convention et l'ID de chantier
   restent obligatoires ([template/docs/CHANTIERS.md](../template/docs/CHANTIERS.md)).

## 3. La PR comme dossier de preuve

La PR n'est pas une formalité : c'est **le dossier qui rend le merge
défendable** — et le seul endroit où un relecteur futur (humain ou IA)
retrouvera pourquoi ce code est entré dans `main`.

1. La description cite l'objectif, le lien vers la spec, et **la checklist
   d'acceptation item par item** : `§X.Y → ✅` + la preuve (sortie de
   commande, capture, mesure avant/après) — la règle dure de
   [04_QUALITE.md](04_QUALITE.md).
2. Les **écarts** par rapport à la spec et les **résiduels assumés** (connus,
   non corrigés) sont déclarés dans la PR — jamais découverts après merge.
3. Le **rapport de revue adversariale** (findings par panier, rejets motivés)
   est dans la PR ou lié depuis elle ([04_QUALITE.md](04_QUALITE.md) §3.6).
4. **Une PR sans preuves n'est pas prête, même verte.** La relecture se fait
   souvent dans le chat — le PO relit dans le chat, pas dans le repo : toute
   validation ainsi donnée est re-consignée le jour même
   ([03_SESSIONS.md](03_SESSIONS.md)).

## 4. CI : les garde-fous exécutables de la constitution

La CI est la partie de l'`AGENTS.md` du projet qui s'exécute toute seule.

1. **Tout invariant vérifiable statiquement devient un check CI** : lint,
   typecheck, tests, build, conventions de nommage, scan de secrets
   ([09_SECURITE.md](09_SECURITE.md)). Le kit part avec une base à étendre :
   [template/.github/workflows/ci.yml](../template/.github/workflows/ci.yml).
2. **On n'affaiblit JAMAIS un garde-fou CI « pour aller plus vite ».** On en
   ajoute, on n'en retire pas. Retirer ou contourner un check est une
   décision consignée + un GO humain — jamais un geste de session.
3. **Merger une PR rouge est un interdit absolu.** Un check instable se
   répare ou se remplace ; il ne se rétrograde pas en avertissement.
4. **Honnêteté sur la couverture** : ce que la CI ne vérifie PAS est
   documenté comme manquant, en commentaire d'en-tête du workflow. Une PR
   verte ne prouve que ce que la CI vérifie — au projet pilote, les gates les
   plus critiques (preuves côté backend) tournaient hors CI : une PR pouvait
   être verte sans aucune preuve réelle. Documenter le manque évite de
   confondre « CI verte » et « prouvé ».

## 5. Résumé opérationnel

```
branche → PR draft tôt → commits ≤ 30 min → checklist prouvée dans la PR
→ revue adversariale si non trivial → rebase main → gates re-verts
→ ready → merge PAR L'AGENT → ménage de la branche
```

Le GO humain n'apparaît dans cette chaîne que lorsqu'elle touche
l'irréversible.
