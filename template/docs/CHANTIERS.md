> ⚠️ TEMPLATE — remplissez la table des jetons (§2) en session de cadrage,
> remplacez les `{{…}}`, supprimez les lignes *(exemple)* puis ce bandeau.

# CHANTIERS — protocole et board de {{PROJET}}

> **LE tableau de coordination du travail parallèle.** Chaque session le lit au
> démarrage, met à jour SA ligne dans SA PR ; l'ORCH tient tout le reste.
> Protocole complet et pourquoi de chaque règle : méthode IZIDEV,
> `methode/06_PARALLELISME.md` du repo izidev.

## §1 — Les six règles (non négociables — résumé)

- **R-1** Un chantier = une session = une branche = un **périmètre de fichiers
  EXCLUSIF**, déclaré AVANT le code (sur le board + dans `C-XX.md`). Deux
  périmètres qui se recouvrent ne partent pas dans la même vague.
- **R-2** Un **jeton** par ressource partagée (table §2). Au plus **un porteur
  par jeton et par vague** ; attribués par l'ORCH à la préparation de vague —
  jamais auto-attribués en cours de route.
- **R-3** Écriture partagée hors jeton (exceptionnelle) : **déclarée** dans
  `C-XX.md` (quoi, où, comment annuler), **idempotente**, **hors fenêtre** du
  porteur du jeton.
- **R-4** `SESSION_STATE.md`, `JOURNAL.md`, `GO_LIVE.md` = **domaine exclusif
  de l'ORCH**. Une session de chantier écrit dans SON `C-XX.md` + SA ligne du
  board — rien d'autre.
- **R-5** Merges **séquencés** : rebase sur `main` → gates re-verts → merge par
  l'agent. Deux PR prêtes en même temps → **l'ordre du board fait foi** (la
  plus ancienne d'abord).
- **R-6** Les garde-fous d'[AGENTS.md](../AGENTS.md) s'appliquent à **chaque**
  session, comme si elle était seule — le parallélisme n'allège rien.

**Plafond : 2-3 chantiers en parallèle.** Honnêteté sur le risque : les
collisions de code, écritures concurrentes et écrasements d'état sont
**éliminés par construction** (R-1/R-2/R-4/R-5) ; les conflits de rebase
triviaux sont un **résiduel assumé** — le coût normal du parallélisme, pas un
incident.

## §2 — Table des jetons (ressources exclusives, définies au cadrage)

Source : [cadrage/01_STACK.md](cadrage/01_STACK.md) §3
({{RESSOURCES_EXCLUSIVES}}).

| Jeton | Ressource protégée | Ce que couvre l'exclusivité | Porteur actuel |
|---|---|---|---|
| DB *(exemple)* | base de données de {{ENV_DEV}} | migrations + écritures de données hors périmètre déclaré | — |
| E2E *(exemple)* | suite e2e qui écrit dans {{ENV_DEV}} | exécution de la suite complète | — |

## §3 — Board

**Statuts** : `PRÊT` (préparé par l'ORCH, personne dessus) → `EN COURS`
(claimé : `C-XX.md` créé, PR draft ouverte) → `MERGÉ` (PR mergée, bilan écrit)
→ `ARCHIVÉ` (consolidé par l'ORCH). `GELÉ` = suspendu sur décision (motif en
note). **Jamais de retour arrière de statut** — un chantier qui rouvre est un
NOUVEAU chantier.

| ID | Chantier | Périmètre EXCLUSIF (R-1) | Jetons | Porteur (humain ou session IA) | Statut | Branche / PR | Notes |
|---|---|---|---|---|---|---|---|
| C-01 *(exemple)* | Import des clients | `src/import/**` · `docs/specs/S02_import.md` · `docs/chantiers/C-01.md` | DB | <collaborateur + outil, ou « session lancée par {{PO}} »> | PRÊT | — | vague 1 · spec S02 gelée |

**Anti-doublon (au claim)** : un prompt de chantier = UNE seule session vivante
à la fois. Ligne déjà `EN COURS` avec une PR draft d'un autre porteur → la
session **s'arrête et le signale**. Vaut pour les humains comme pour les agents.

## §4 — Nommage (portable à tout projet et tout outil)

| Objet | Format | Exemple |
|---|---|---|
| Session de chantier | `{{TRIGRAMME}} · C-XX.n · <libellé>` | `{{TRIGRAMME}} · C-02.1 · import clients` |
| Session ORCH | `{{TRIGRAMME}} · ORCH-n · <libellé>` | `{{TRIGRAMME}} · ORCH-3 · vague 4` |
| Branche | convention du projet, **ID inclus** (certains outils imposent leur propre préfixe de branche — l'ID reste obligatoire) | `feat/c-02-import-clients` |
| PR | `[C-XX] <titre>` — `[ORCH]` pour les PR de consolidation docs | `[C-02] Import des clients` |
| État du chantier | `docs/chantiers/C-XX.md` ([modèle](chantiers/TEMPLATE_CHANTIER.md)) | `docs/chantiers/C-02.md` |
| Prompt du chantier | `docs/chantiers/prompts/C-XX.md` ([modèle](chantiers/prompts/TEMPLATE_PROMPT_CHANTIER.md)) | `docs/chantiers/prompts/C-02.md` |

Chaque prompt commence par l'ID du chantier : même si la session est mal
nommée, elle se sait `C-XX`.

## §5 — Historique des vagues (append-only, tenu par l'ORCH)

| Vague | Chantiers | Lancée le | Consolidée le | Notes (collisions, leçons) |
|---|---|---|---|---|
| | | | | |
