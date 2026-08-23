> ⚠️ TEMPLATE — à remplir en **phase de découpage**, une fois `00→04` gelés —
> en fin de session de cadrage (skill `cadrer-projet`) ou en session dédiée
> (l'agent propose l'ordre, {{PO}} valide périmètres et priorités). Une fois
> complet : datez le gel, supprimez ce bandeau.

# 05 — Découpage en tranches de {{PROJET}}

> **GELÉ le AAAA-MM-JJ** (D-xxx…) — ré-arbitrable par vague, avec
> re-consignation. **Une tranche = un lot cohérent, livrable, vérifiable par
> exécution réelle.** Chaque tranche reçoit sa spec gelée
> ([modèle](../specs/TEMPLATE_SPEC.md)) AVANT tout code.

## §1 — Règles d'ordre

1. **Producteur avant consommateur** : la tranche qui produit une donnée
   précède celles qui la consomment.
2. **Le plus risqué en dernier de vague** : dans un lot lancé ensemble, la
   tranche la plus incertaine part en dernier — elle profite d'un socle
   stabilisé et ne bloque pas les autres.
3. **Le socle d'abord (S00)** : les préoccupations transverses — auth, logs,
   garde-fous CI — se règlent UNE fois, tôt, dans le socle ; une tranche ne
   re-résout jamais un problème transverse dans son coin, elle le signale.

## §2 — Les tranches

La « preuve de fini » est un fait observable — elle deviendra la colonne
vertébrale de la checklist d'acceptation de la spec.

| Slice | Objectif (1 ligne) | Dépend de | Preuve de fini | Spec |
|---|---|---|---|---|
| S00 *(exemple)* | Socle : projet initialisé, auth, CI complète | — | gates verts + parcours de connexion réel prouvé | `docs/specs/S00_socle.md` |
| S01 | <…> | S00 | <fait observable + preuve attendue> | |
| S02 | <…> | <…> | <…> | |

## §3 — Vagues de construction (indicatif — ré-arbitré par l'ORCH à chaque vague)

Le mode séquentiel construit S00→Sn une par une ; le mode parallèle groupe des
tranches à périmètres disjoints ([../CHANTIERS.md](../CHANTIERS.md)).

| Vague | Tranches | Condition d'entrée |
|---|---|---|
| A | S00 | cadrage gelé |
| B | S01, S02 | S00 mergée + gates verts |
