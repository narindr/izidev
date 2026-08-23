# DECISIONS — registre des décisions de conception de la méthode

> Série unique **`M-xxx`** (M = méthode) : les décisions qui façonnent izidev
> lui-même. **1 ligne + pointeur. Numéros uniques. Décision prise = consignée le
> jour même.** Révision = nouvelle décision qui cite celle qu'elle supersède —
> jamais de réécriture silencieuse. Les projets construits AVEC izidev tiennent
> leur propre registre (voir [methode/02_ARTEFACTS.md](../methode/02_ARTEFACTS.md)).

| # | Décision | Détail |
|---|---|---|
| **M-001** | **Français, langue de la méthode** — `methode/`, `template/` et `guides/` intégralement en français (public cible francophone) ; anglicismes tolérés pour les seuls termes d'outillage ; le README porte une courte section « About » en anglais pour le public GitHub. PO, 2026-07-05. | [README.md](../README.md) |
| **M-002** | **AGENTS.md = source unique + shim CLAUDE.md** — `AGENTS.md` (standard AAIF/Linux Foundation) est lu nativement par Codex, Gemini CLI, Cursor, Copilot, VS Code, Windsurf… ; Claude Code ne le lit pas nativement (doc Anthropic, consultée 2026-07-05) → wrapper `CLAUDE.md` contenant `@AGENTS.md`, méthode recommandée par Anthropic. Recherche 2026-07-05 (agents.md + docs Anthropic). | [methode/08_MULTI_OUTILS_IA.md](../methode/08_MULTI_OUTILS_IA.md) · [CLAUDE.md](../CLAUDE.md) |
| **M-003** | **Skills portables dans `.agents/skills/` + symlinks `.claude/skills/`** — format ouvert agentskills.io (frontmatter `name` + `description` seulement, aucune extension propriétaire) ; `.agents/skills/` est lu nativement par Codex et en alias prioritaire par Gemini CLI ; Claude Code lit `.claude/skills/` et suit les symlinks ; alternative Windows : copie synchronisée. Recherche 2026-07-05. | [methode/08_MULTI_OUTILS_IA.md](../methode/08_MULTI_OUTILS_IA.md) · `template/.agents/skills/` |
| **M-004** | **Emprunts BMAD ciblés, sans le framework** — pris : story-file/chantier autosuffisant, gate de readiness PASS/CONCERNS/FAIL, deux routes (voie complète / voie rapide), triage de revue adversariale sans minimum de findings. Rejetés : personas nommées, cérémonie systématique, dépendance à un runtime tiers. Source : BMAD v6.10.0, vérifiée par installation locale le 2026-07-05, créditée dans le manifeste. | [methode/00_MANIFESTE.md](../methode/00_MANIFESTE.md) · [methode/04_QUALITE.md](../methode/04_QUALITE.md) |
| **M-005** | **Licence MIT** — repo public destiné à être copié ; défaut raisonnable, **à confirmer par le PO** (signalé dans la PR d'ouverture). 2026-07-05. | [LICENSE](../LICENSE) |
| **M-006** | **Numérotation des décisions projet** — décisions transverses = série centrale attribuée par l'ORCH ou par la session unique active ; décisions locales à une spec = préfixées par la spec (ex. `D-S07-2`), consolidées par l'ORCH — correction des collisions de numéros constatées sur le projet pilote (sessions parallèles). 2026-07-05. | [methode/02_ARTEFACTS.md](../methode/02_ARTEFACTS.md) |
| **M-007** | **SESSION_STATE borné avec archivage** — bloc courant + 5 derniers blocs au maximum ; au-delà, archivage mensuel vers `docs/archive/SESSION_STATE_AAAA-MM.md` — correction de la dérive du projet pilote (2 000+ lignes dans le fichier lu en premier à chaque session). 2026-07-05. | [methode/02_ARTEFACTS.md](../methode/02_ARTEFACTS.md) · [SESSION_STATE.md](../SESSION_STATE.md) |
| **M-008** | **Crédits BMAD complétés** — précise M-004 : outre les quatre patterns structurants, IZIDEV adapte de BMAD la liste des huit pièges, la structure en trois chasseurs, le menu d'élicitation (qualité) et la dégradation gracieuse des skills (multi-outils) ; le manifeste liste désormais les deux niveaux d'emprunt — correction d'un décompte fermé (« quatre patterns ») contredit par les crédits des documents 04 et 08. 2026-08-23. | [methode/00_MANIFESTE.md](../methode/00_MANIFESTE.md) · [methode/04_QUALITE.md](../methode/04_QUALITE.md) |
| **M-009** | **Licence MIT confirmée** — le PO lève la réserve de M-005 : licence MIT et copyright « narindr » confirmés tels quels. PO, 2026-08-23. | [LICENSE](../LICENSE) |
| **M-010** | **L'exploration (spike), hors routes** — espace assumé du code jetable pour apprendre avant de décider, disponible à toute phase y compris avant le cadrage (stade « idée ») : déclaré en une ligne (objectif + limite de temps), jamais mergé tel quel sur `main` (ce qu'on garde repasse par une des deux routes), livrable = apprentissage consigné (3-5 lignes), interdits absolus inchangés. Demandé par le PO (souplesse pour l'IA sans affaiblir les garde-fous). PO, 2026-08-23. | [methode/01_CYCLE_DE_VIE.md](../methode/01_CYCLE_DE_VIE.md) |

## Leçons (pièges à ne pas re-payer)

- Une décision non consignée le jour même finit re-débattue : le registre est
  moins cher que la ré-explication.
