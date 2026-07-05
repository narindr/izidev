> ⚠️ TEMPLATE — à remplir en **session de cadrage** (l'agent propose, {{PO}}
> arbitre les règles métier ; chaque règle = `D-xxx` ou `ADR-xxx` consignée dans
> [../DECISIONS.md](../DECISIONS.md)). Une fois complet : datez le gel,
> supprimez ce bandeau.

# 02 — Données & domaine de {{PROJET}}

> **GELÉ le AAAA-MM-JJ** (D-xxx / ADR-xxx…). **Le schéma réel de la base prime
> sur ce document** : s'ils divergent, on corrige le document — et on consigne.

## §1 — Entités

Pour chaque entité : son rôle métier et **qui fait foi** sur sa donnée (une
donnée = une source canonique ; tout le reste est un flux ou une copie).

| Entité | Rôle métier | Qui fait foi |
|---|---|---|
| <ex. Client> | <à qui on vend> | <la table `clients` ; l'import depuis <outil tiers> n'est qu'un flux entrant> |
| <…> | | |

## §2 — Invariants de données (jamais violés)

- <ex. « un montant ne se recalcule jamais côté client — le serveur fait foi » (ADR-xxx)>
- <ex. « toute ligne transactionnelle porte son rattachement (société / tenant) » (ADR-xxx)>
- <…>

## §3 — Cycle de vie des objets métier

Pour chaque objet à états : les états, les transitions autorisées, qui les
déclenche — et les transitions **interdites** (elles valent invariant).

| Objet | États (dans l'ordre) | Transitions interdites | Qui déclenche |
|---|---|---|---|
| <ex. Commande> | brouillon → validée → expédiée → clôturée | tout retour arrière après validation | <rôle> |

## §4 — Suppression & intégrité référentielle

1. **Règles par relation** : <restrict / cascade / soft-delete> — et pourquoi,
   relation par relation. Le défaut sain : `restrict` (on ne perd rien par
   accident).
2. **Toute suppression irréversible de données réelles = GO humain sur liste
   chiffrée relue** ([../../AGENTS.md](../../AGENTS.md) §11). Préférer
   l'archivage / soft-delete quand le métier le permet.
3. **Données réelles vs fixtures de test** : marqueur déclaré, nettoyage
   prouvé — politique dans [04_SECURITE_ACCES.md](04_SECURITE_ACCES.md) §4.
