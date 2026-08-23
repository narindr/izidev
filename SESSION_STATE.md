# SESSION_STATE — izidev (état courant unique)

> Blocs datés, le plus récent en tête. Règle de rotation (M-007) : bloc courant
> + 5 derniers au maximum ; au-delà, archivage mensuel vers
> `docs/archive/SESSION_STATE_AAAA-MM.md` (dossier créé au premier archivage).

---

> **SESSION 2026-08-23 (évolution) — EXPLORATION (SPIKE) OFFICIALISÉE (M-010) : code jetable autorisé à toute phase, y compris au stade « idée » — PROCHAINE ÉTAPE : premier projet avec le kit**

**Livré (cette session, suite)** :

- Décision **M-010**, demandée par le PO (garder de la souplesse pour l'IA
  sans affaiblir les garde-fous) : l'exploration (spike) devient un espace
  officiel hors routes de livraison — déclarée en une ligne, code jetable
  jamais mergé tel quel, livrable = apprentissage consigné, interdits absolus
  inchangés. Répercutée dans la même PR (règle de cohérence §3.3) :
  [methode/01_CYCLE_DE_VIE.md](methode/01_CYCLE_DE_VIE.md) (section dédiée),
  [methode/04_QUALITE.md](methode/04_QUALITE.md) (périmètre de la règle dure),
  [template/AGENTS.md](template/AGENTS.md) §5, guide de démarrage (encadré
  « partir d'une simple idée »).

**Prochaines étapes** : inchangées — premier usage réel du kit ; traduction
anglaise éventuelle.

---

> **SESSION 2026-08-23 (mise en service) — FRAMEWORK v1 SUR `main` : PR de consolidation mergée (la PR d'ouverture marquée mergée avec elle) · CI verte sur `main` · licence MIT confirmée (M-009) — PROCHAINE ÉTAPE : premier projet avec le kit**

**Livré (cette session, suite)** :

- **Merge** de la PR de consolidation sur GO du PO ; GitHub a marqué la PR
  d'ouverture mergée automatiquement (ses commits sont dans `main`). CI `links`
  verte sur `main` (run n°3).
- **Licence MIT et copyright « narindr » confirmés par le PO** dans le chat,
  re-consignés le jour même : décision **M-009** (lève la réserve de M-005).
- **Vérification finale** (après suppression des branches mergées par le PO) :
  une seule branche (`main`), zéro PR ouverte, CI verte. Quickstart testé par
  exécution : `degit` 3.8.0 **casse les symlinks** de `.claude/skills/`
  (réécrits en absolu vers son cache supprimé) ; `cp -r` depuis un clone les
  préserve → README et guide corrigés (clone d'abord, degit renvoyé à la
  réparation du §3 du guide).

**Prochaines étapes** :

1. Premier usage réel : copier le kit (clone + `cp -r izidev/template/.`,
   voir [guides/DEMARRER_UN_PROJET.md](guides/DEMARRER_UN_PROJET.md)) et
   dérouler la session de cadrage.
2. Traduction anglaise éventuelle (non décidée — le README porte déjà une
   section « About » en anglais).

---

> **SESSION 2026-08-23 (consolidation) — REPO MIS EN ORDRE : CI `links` verte constatée sur la PR d'ouverture · audit exhaustif (9 findings corrigés) · M-008 consignée — PROCHAINE ÉTAPE : GO de merge du PO (+ confirmation licence MIT, M-005)**

**Livré (cette session)** :

- Constat : la CI `links` de la PR d'ouverture est passée au **vert** dès le
  2026-07-05 — l'étape 2 du bloc précédent était faite, jamais consignée.
- Audit multi-angles du framework (CI, skills, template, cohérence transverse) :
  9 findings confirmés, 0 réfuté, **tous corrigés** — dont : couverture réelle
  de la CI liens (`--hidden`, sans quoi les 8 SKILL.md de `.agents/` échappaient
  au contrôle), portée réelle du scan gitleaks documentée + `workflow_dispatch`
  pour l'historique complet, ordre durcissement → ouverture des paliers
  ([template/docs/GO_LIVE.md](template/docs/GO_LIVE.md)), recette avant chaque
  bascule, périmètre de l'Étape 0 (écritures R-3), interdit linguistique aligné
  sur M-001, crédits BMAD réconciliés (**M-008**), source gitleaks datée.
- Détail des corrections : [docs/JOURNAL.md](docs/JOURNAL.md), entrée du jour.

**Prochaines étapes** :

1. **GO du PO** : merger la PR de consolidation (framework v1 + correctifs),
   fermer la PR d'ouverture qu'elle contient et remplace, supprimer la branche
   `claude/dev-methodology-framework-tfaqdk` (ménage, §8.6 du kit).
2. **Confirmation de la licence MIT** (M-005) — toujours en attente.
3. Traduction anglaise éventuelle (non décidée — le README porte déjà une
   section « About » en anglais).

---

> **SESSION 2026-07-05 (conception) — FRAMEWORK v1 RÉDIGÉ : `methode/` 13 docs · `template/` complet (constitution, docs, 8 skills portables, CI) · `guides/` 6 docs · dogfooding racine + CI liens — PROCHAINE ÉTAPE : retours de Ravel (PO)**

**Livré (cette session)** :

- Recherches sourcées du jour : méthode du projet pilote (extraction exhaustive),
  BMAD v6.10.0 (installation locale), standards multi-outils IA 2026
  (AGENTS.md/AAIF, Agent Skills, MCP), retour d'expérience plateforme Atlassian,
  capacités 2026 des 4 outils, alternatives spec-driven (Spec Kit, OpenSpec, Kiro).
- Décisions de conception **M-001 → M-007** consignées dans
  [docs/DECISIONS.md](docs/DECISIONS.md).
- Rédaction intégrale de l'arborescence v1 ; CI `links` posée
  ([.github/workflows/ci.yml](.github/workflows/ci.yml) — lychee `--offline`,
  liens relatifs des `.md`).

**Prochaines étapes** :

1. Relecture et retours de Ravel (PO) sur la v1 — dont **confirmation de la
   licence MIT** (M-005, signalée dans la PR d'ouverture).
2. Premier passage **vert** de la CI `links` à constater sur la PR d'ouverture.
3. Traduction anglaise éventuelle (non décidée — le README porte déjà une
   section « About » en anglais).
