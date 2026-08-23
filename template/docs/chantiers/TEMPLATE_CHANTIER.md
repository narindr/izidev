> ⚠️ MODÈLE — copiez ce fichier en `docs/chantiers/C-XX.md` **au claim** du
> chantier ; ne remplissez jamais ce fichier-ci. Mis à jour **À CHAQUE PUSH** ;
> le prompt de reprise (§7) est TOUJOURS à jour — c'est l'assurance-vie du
> chantier, pour un porteur humain comme pour un agent.

# C-XX — <intitulé>

## §1 — Identité

- **Session courante** : `{{TRIGRAMME}} · C-XX.n · <libellé>` ·
  **Porteur / outil / modèle** : <…>
- **Branche** : `<…>` · **PR** : #<…> (draft ouverte tôt)
- **Spec** : `docs/specs/S<nn>_<slug>.md` (GELÉE le <…>) · **Vague** : <…>
- **Périmètre EXCLUSIF (R-1)** : <repris du board — fichiers / dossiers, dont
  ce fichier>
- **Jetons portés (R-2)** : <`DB` / `E2E` / … / aucun>

## §2 — Rituel de démarrage (fait — cases cochées par la session)

- [ ] `SESSION_STATE.md` lu · [ ] spec lue en entier · [ ] board + R-1→R-6 lus
- [ ] **Claim anti-doublon** : ma ligne du board n'était pas déjà `EN COURS`
      chez un autre porteur → passée à `EN COURS`
- [ ] Étape 0 (si ressource exclusive touchée — jeton porté ou écriture R-3) :
      état RÉEL de la ressource vérifié par l'outillage

## §3 — Arbitrages reçus (ne pas re-demander)

- D-xxx : <résumé 1 ligne> (qui, quand)
- D-Sxx-n : <…>

## §4 — État à chaque push (le journal de bord du chantier)

| Push (date, sha court) | Fait (avec preuve) | Checklist spec | Reste |
|---|---|---|---|
| | | §3.x → ✅ *<preuve>* | |

**Écritures partagées hors jeton (R-3)**, le cas échéant — déclarées AVANT
d'écrire : <quoi, où, comment annuler ; idempotence ; fenêtre>.

## §5 — Résiduels consignés

- **Bloquants** (empêchent le FINI) : <…>
- **Hors périmètre** (réels mais pas à ce chantier) : <`fichier:ligne` → routé
  vers futur chantier / [../PENDING_PO.md](../PENDING_PO.md)>

## §6 — Bilan final (au merge)

- Checklist §3 de la spec : **n/n ✅ par exécution réelle** (record : spec §7).
- Revue adversariale (si non triviale) : <findings par panier, rejets motivés —
  rapport dans la PR>.
- PR #<…> mergée le <…> · ligne du board → `MERGÉ`.
- Leçons éventuelles → [../DECISIONS.md](../DECISIONS.md) (« Leçons »).

## §7 — PROMPT DE REPRISE (`C-XX.(n+1)`) — toujours à jour

À coller tel quel dans une session neuve. Il vit ICI **et** est collé dans le
chat à chaque clôture — livrable obligatoire, même sur blocage.

```
# {{TRIGRAMME}} · C-XX.(n+1) · <libellé>
LIRE D'ABORD : docs/chantiers/C-XX.md (ce fichier, en entier) ;
  docs/specs/S<nn>_<slug>.md §3-§4 ; docs/CHANTIERS.md §1 + ma ligne du board.
CONTEXTE : <projet, chantier, où on en est — 3 lignes max>
ÉTAT EXACT : branche <…>, PR #<…> (draft), dernier commit <sha court> ;
  checklist : §3.1 ✅, §3.2 ✅, §3.3 RESTANT.
PROCHAINE ACTION : <la première tâche concrète, vérifiable>
GARDE-FOUS : périmètre EXCLUSIF <…> ; jetons <…> ; interdits de la spec §1 ;
  R-4 : je n'écris que dans C-XX.md + ma ligne du board ;
  commit+push ≤ 30 min ; aucun ✅ sans preuve d'exécution réelle.
À LA FIN : mettre à jour C-XX.md + recoller ce prompt (mis à jour) dans le chat.
```
