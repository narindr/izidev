> ⚠️ TEMPLATE — à remplir en **session de cadrage** (l'agent propose, {{PO}}
> arbitre ; chaque choix = `ADR-xxx` consignée dans
> [../DECISIONS.md](../DECISIONS.md)). **Toute affirmation sur un outil externe
> cite une source DATÉE** — règle de veille. Une fois complet : datez le gel,
> supprimez ce bandeau.

# 01 — Stack de {{PROJET}}

> **GELÉ le AAAA-MM-JJ** (ADR-xxx…) — challengeable au build avec
> re-consignation le jour même.

## §1 — Choix par brique (le POURQUOI compte autant que le choix)

{{STACK}}

| Brique | Choix | Pourquoi (le critère décisif) | Source datée |
|---|---|---|---|
| <front> | <…> | <…> | <URL, consultée le AAAA-MM-JJ> |
| <back / données> | <…> | <…> | <…> |
| <hébergement> | <…> | <…> | <…> |

**Versions = lockfile.** Jamais un numéro de version en dur dans un document —
le lockfile fait foi, les docs pointent dessus.

## §2 — Environnements

| Environnement | Rôle | Qui y accède | Interdits |
|---|---|---|---|
| {{ENV_DEV}} | dev commun — la répétition générale de tout | toutes les sessions | données réelles non déclarées ; écritures hors jeton (R-3) |
| <staging / validation> | <validation {{PO}}, recette> | <…> | <…> |
| production | utilisateurs réels | **GO humain explicite uniquement** | tout, hors runbook déroulé phase par phase sur GO |

Doctrine : **environnement jetable d'abord, preuve, puis prod sur GO.** Rien
n'arrive en production qui n'ait été exécuté et prouvé ailleurs.

## §3 — Ressources exclusives ({{RESSOURCES_EXCLUSIVES}})

Les ressources que deux sessions ne peuvent PAS utiliser en écriture en même
temps. Décidées ICI, matérialisées en **jetons** dans la table de
[../CHANTIERS.md](../CHANTIERS.md) §2 :

- <ex. la base de {{ENV_DEV}} (schéma + données) → jeton `DB`>
- <ex. la suite e2e qui écrit dans l'environnement commun → jeton `E2E`>
- <ex. le déploiement staging → jeton `DEPLOY`>

## §4 — Ce qu'on ne choisit PAS (et pourquoi)

Les options sérieusement considérées puis écartées, avec la raison — pour ne
pas re-débattre à chaque session ni re-payer l'étude :

- ❌ <option> — <raison décisive, date>
- ❌ <…>
