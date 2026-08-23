> ⚠️ MODÈLE — copiez ce fichier en `docs/specs/S<nn>_<slug>.md` pour chaque
> tranche ; ne remplissez jamais ce fichier-ci. La spec est le **contrat
> auto-suffisant** de la tranche : une session neuve doit pouvoir construire
> sans rien inventer. **Pas de code tant que le §3 n'est pas gelé** (règle
> dure, [../../AGENTS.md](../../AGENTS.md) §5). La voie rapide (bugfix, petite
> feature) remplace ce fichier par une mini-spec dans la description de PR —
> mêmes exigences, format réduit.

# S<nn> — <titre de la tranche>

## §0 — Méta

- **Slice** : <ligne de [`05_SLICES.md`](../cadrage/05_SLICES.md)> · **Chantier** : C-XX
- **Dépend de** : <S<mm>, mergée le …> / rien
- **Décisions transverses qui bornent cette spec** : D-xxx, ADR-xxx <résumé 1 ligne chacune>
- **Statut** : BROUILLON → **GELÉE le AAAA-MM-JJ** → LIVRÉE le AAAA-MM-JJ (bilan au §7)

## §1 — Objectif & invariants

- **Objectif** (2-4 lignes) : le résultat pour l'utilisateur ou le système —
  pas la liste des fichiers à écrire.
- **Invariants** (non négociables, hérités du cadrage ou propres à la tranche) : <…>
- **Interdits / hors périmètre** : ❌ <explicites — ce que la tranche ne fait
  PAS, les zones qu'elle ne touche pas>

## §2 — Conception (décisions locales `D-Sxx-n`)

Les mécanismes tranchés, numérotés — consolidés dans
[../DECISIONS.md](../DECISIONS.md) par l'ORCH au merge :

- **D-Sxx-1** : <mécanisme choisi + pourquoi en une ligne>
- **D-Sxx-2** : <…>

**Questions posées à {{PO}} AVANT le gel** : <réponses → D-xxx ; en attente →
[../PENDING_PO.md](../PENDING_PO.md)>. Une question ouverte qui conditionne un
item du §3 interdit le gel.

**Veille** (si dépendance ou API externe) : <source + date de consultation —
jamais « l'API permet » sans source datée>.

## §3 — CHECKLIST D'ACCEPTATION (vérifiable par EXÉCUTION RÉELLE — gelée avant code)

Chaque case = **un fait observable + sa preuve attendue** (sortie de commande,
capture, mesure) — jamais une intention. Cocher sans preuve est un interdit
absolu.

- [ ] §3.1 <comportement nominal> — *preuve : <…>*
- [ ] §3.2 <cas limite ou refus (permission, entrée invalide)> — *preuve : <…>*
- [ ] §3.3 <non-régression> — *preuve : suite complète verte + <…>*

## §4 — Périmètre de fichiers (R-1)

- **Écrit dans** : <`src/…`>, `docs/specs/S<nn>_<slug>.md`, `docs/chantiers/C-XX.md`
- **NE TOUCHE PAS** : <fichiers chauds, zones des autres chantiers,
  `SESSION_STATE.md` / `JOURNAL.md` / `GO_LIVE.md` (R-4)>

## §5 — Plan de tâches (mappées à la checklist)

Une tâche qui ne sert aucun item du §3 est hors périmètre.

- [ ] T1 — <…> *(→ §3.1)*
- [ ] T2 — <…> *(→ §3.2, §3.3)*

## §6 — Gate de readiness (auto-évaluation AVANT la première ligne de code)

**Verdict : PASS / CONCERNS / FAIL** — daté, argumenté en 2-3 lignes.

- **PASS** — tout est arbitré, chaque case du §3 est exécutable : on code.
- **CONCERNS** — réserves nommées, non bloquantes : <les lister ici> ; on code
  en connaissance de cause.
- **FAIL** — une ambiguïté rend le §3 invérifiable : retour à la spec, pas de code.

## §7 — Record d'exécution (rempli au build — fait foi)

- **Outil / modèle** : <ex. Claude Code / <modèle>, Codex / <modèle>> ·
  **Sessions** : C-XX.1, C-XX.2…
- **Checklist prouvée** : §3.1 → ✅ *<preuve collée ou liée>* · §3.2 → ✅ *<…>* —
  chaque ✅ porte sa preuve, reprise dans la PR (`§X.Y → ✅`).
- **Écarts vs spec** : <déclarés, avec la `D-Sxx-n` de révision — jamais
  silencieux>
- **Fichiers touchés** : <liste complète — elle doit tenir dans le §4>
- **Mutations jouées** (tests d'invariants critiques) : <défaut introduit →
  test rouge constaté → code restauré>
- **Résiduels assumés (consignés)** : <bloquants vs non bloquants — routés vers
  quel chantier / [../PENDING_PO.md](../PENDING_PO.md)>
