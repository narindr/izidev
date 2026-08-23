> ⚠️ MODÈLE — l'ORCH copie ce fichier en `docs/chantiers/prompts/C-XX.md` à la
> préparation de chaque vague et remplit les `<…>` (arbitrages inclus : la
> session ne doit RIEN avoir à re-demander) ; ne remplissez jamais ce
> fichier-ci. **Le titre de session est en tête et le prompt commence par
> l'ID** : même mal nommée, la session se sait `C-XX`.

# Prompt de chantier C-XX — <intitulé>

**Titre de session à coller** : `{{TRIGRAMME}} · C-XX.1 · <libellé>`
**Vague** : <n> · **Urgence** : <…> · **Jetons (R-2)** : <`DB` / `E2E` / aucun>
**Modèle conseillé** : <rapide — chantier cadré / le plus capable — exploration>

Le prompt à coller :

```
Tu es la session de chantier C-XX de {{PROJET}}.

LIRE D'ABORD : AGENTS.md (en entier) ; docs/specs/S<nn>_<slug>.md (ta spec,
GELÉE — surtout §3 checklist et §4 périmètre) ; docs/CHANTIERS.md §1 (R-1→R-6)
+ ta ligne du board ; docs/chantiers/README.md.

CONTEXTE : <factuel, minimal, sourcé — 5 lignes max ; pas d'historique inutile,
le repo porte le reste>

MISSION (D-xxx) : <numérotée, avec le POURQUOI en une ligne>
1. <…>
2. <…>

ARBITRAGES DÉJÀ REÇUS (ne pas re-demander) :
- D-xxx : <résumé 1 ligne> · D-Sxx-n : <…>

PÉRIMÈTRE EXCLUSIF (R-1) : <les fichiers/dossiers où tu écris — dont
docs/chantiers/C-XX.md et ta ligne du board>
NE PAS TOUCHER : <fichiers chauds, zones des autres chantiers> ;
SESSION_STATE.md / JOURNAL.md / GO_LIVE.md (R-4 : domaine de l'ORCH).

AU DÉMARRAGE : claim anti-doublon (ta ligne du board pas déjà EN COURS chez un
autre porteur — sinon STOP et signale-le) → ligne à EN COURS → créer
docs/chantiers/C-XX.md depuis docs/chantiers/TEMPLATE_CHANTIER.md → branche →
PR draft TÔT. Étape 0 si ressource exclusive touchée (jeton porté ou écriture
R-3) : vérifier l'état RÉEL de la ressource par l'outillage ; outillage
indisponible → s'arrêter et le dire.

FINI = TOUT ceci, prouvé :
- checklist de la spec §3 : chaque case ✅ par EXÉCUTION RÉELLE, preuve collée
  (dans C-XX.md et citée dans la PR : §X.Y → ✅) ;
- gates verts (lint / typecheck / tests / build — AGENTS.md §7) ;
- revue adversariale si non trivial (contexte frais, rapport dans la PR) ;
- PR draft → rebase main → gates re-verts → ready → MERGE PAR TOI (R-5, l'ordre
  du board fait foi) ;
- ligne du board → MERGÉ ; bilan final dans C-XX.md.

GARDE-FOUS : commit+push ≤ 30 min quand du code change ; C-XX.md mis à jour à
CHAQUE push ; une ambiguïté = question à {{PO}} AVANT le code (groupée, avec
recommandation) — jamais une supposition silencieuse ; aucun ✅ sans preuve ;
relire ENTIÈREMENT tout fichier avant de le modifier ; interdits AGENTS.md §10.

À LA SATURATION (ou en fin de session, même sur blocage) : mettre à jour
docs/chantiers/C-XX.md (état exact + prompt de reprise C-XX.(n+1)) ;
commit+push ; COLLER le prompt de reprise dans le chat — livrable obligatoire.
```
