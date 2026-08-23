# JOURNAL — chronologie du repo izidev

> **Append-only.** Événements **passés**, 1-3 lignes chacun, en ordre
> chronologique (on ajoute en fin de fichier). `[méta]` pour les incidents de
> process ou d'outillage.

## 2026-07-05 — **Création du framework v1** (session de conception, PR d'ouverture)

- Recherches sourcées : méthode du projet pilote (extraction exhaustive), BMAD
  v6.10.0 (installation locale), standards multi-outils IA 2026 (AGENTS.md/AAIF,
  Agent Skills, MCP), retour d'expérience d'un ingénieur plateforme Atlassian,
  capacités 2026 des 4 outils, alternatives spec-driven (Spec Kit, OpenSpec, Kiro).
- Rédaction intégrale : `methode/` (13 docs), `template/` (kit + 8 skills
  portables), `guides/` (6 docs), racine + CI liens. Décisions **M-001 → M-007**
  consignées ([DECISIONS.md](DECISIONS.md)) ; revue de cohérence avant PR.

## 2026-08-23 — **Consolidation et mise en ordre** (session d'audit, PR de consolidation)

- Constat : premier passage **vert** de la CI `links` sur la PR d'ouverture
  (le 2026-07-05, jamais consigné). Audit multi-angles (CI, skills, template,
  cohérence transverse) : **9 findings confirmés, 0 réfuté**, tous corrigés.
- Corrections : `--hidden` sur la CI liens (les 8 SKILL.md de `.agents/`
  échappaient au glob — vérifié par exécution de lychee v0.24.2) ; portée réelle
  du scan gitleaks documentée + `workflow_dispatch` pour l'historique complet +
  annotations de PR désactivées (moindre privilège) ; paliers GO_LIVE réordonnés
  (durcissement AVANT ouverture) ; recette exigée avant chaque bascule ;
  Étape 0 étendue aux écritures R-3 (3 fichiers du kit) ; interdit linguistique
  du AGENTS.md racine aligné sur M-001 ; crédits BMAD réconciliés (**M-008**) ;
  fait de licence gitleaks re-vérifié et daté (2026-08-23).
- [méta] La branche de la PR d'ouverture est contenue telle quelle dans la PR de
  consolidation ; le remote ne gardera que `main` + branches à PR ouverte après
  merge (§8.6).
- **Mise en service** (même jour) : PR de consolidation mergée sur GO du PO
  (draft → ready → merge par l'agent, §8.4) ; la PR d'ouverture marquée mergée
  automatiquement ; CI `links` verte sur `main`. **Licence MIT et copyright
  « narindr » confirmés par le PO** — décision **M-009**, réserve de M-005
  levée. Le framework v1 est opérationnel.
- [méta] Suppression des branches mergées impossible depuis la session (droits
  de push limités à sa branche) — reportée en action manuelle
  ([SESSION_STATE.md](../SESSION_STATE.md)) ; faite par le PO dans la foulée.
- **Vérification finale** : une seule branche (`main`), zéro PR ouverte, CI
  verte. Quickstart testé par exécution : `npx degit` (3.8.0) réécrit les
  symlinks de `.claude/skills/` en chemins absolus vers son cache supprimé →
  liens morts ; `cp -r` depuis un clone les préserve. README et guide
  corrigés : clone + `cp -r` en première option, degit renvoyé à la
  réparation du §3 du guide (fait daté du 2026-08-23).
- **Évolution (M-010)** : sur demande du PO (souplesse pour l'IA sans
  affaiblir les garde-fous), l'exploration (spike) devient un espace officiel
  hors routes de livraison — déclarée en une ligne (objectif + limite de
  temps), code jetable jamais mergé tel quel, apprentissage consigné (3-5
  lignes), interdits absolus inchangés ; disponible à toute phase, y compris
  avant le cadrage (stade « idée »). Répercutée dans methode/01 et 04,
  template/AGENTS.md §5 et le guide de démarrage — même PR (§3.3).
