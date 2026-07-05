# SESSION_STATE — izidev (état courant unique)

> Blocs datés, le plus récent en tête. Règle de rotation (M-007) : bloc courant
> + 5 derniers au maximum ; au-delà, archivage mensuel vers
> `docs/archive/SESSION_STATE_AAAA-MM.md` (dossier créé au premier archivage).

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
