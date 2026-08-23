> ⚠️ TEMPLATE — remplacez les `{{…}}`, supprimez les lignes *(exemple)* puis ce
> bandeau.

# DECISIONS — registre des décisions de {{PROJET}}

> **Règles du registre :**
> 1. **Deux séries transverses** : `D-xxx` (produit / métier) et `ADR-xxx`
>    (technique). **1 ligne + pointeur** vers le détail. Numéros uniques,
>    attribués par l'ORCH ou par la session unique active — jamais par deux
>    sessions en parallèle (anti-collision).
> 2. **Décisions locales à une spec** : `D-Sxx-n`, numérotées DANS la spec
>    ([modèle](specs/TEMPLATE_SPEC.md) §2), consolidées ici par l'ORCH.
> 3. **Consignée LE JOUR MÊME.** Une validation donnée dans le chat n'existe
>    que re-consignée ici le jour même.
> 4. **Supersession explicite** : on révise par une NOUVELLE décision qui cite
>    l'ancienne (« RÉVISE D-014 ») — jamais de réécriture silencieuse.
> 5. Chaque ligne dit : **quoi, qui a décidé, comment, quand**, ce qu'elle
>    révise — et pointe vers le document qui porte le détail.

## Décisions produit / métier (`D-xxx`)

| # | Décision | Détail |
|---|---|---|
| D-001 | *(exemple — à remplacer)* **Comptes créés par invitation uniquement** (jamais de self-service) — invariant produit. {{PO}}, session de cadrage, AAAA-MM-JJ. | `docs/cadrage/04_SECURITE_ACCES.md` |

## Décisions techniques (`ADR-xxx`)

| # | Décision | Détail |
|---|---|---|
| ADR-001 | *(exemple — à remplacer)* **Migrations idempotentes, roll-forward uniquement** — jamais de « down », jamais éditer une migration appliquée. Session de cadrage, AAAA-MM-JJ. | `docs/cadrage/01_STACK.md` |

## Leçons (pièges à ne pas re-payer)

- *(vide à l'amorçage — s'alimente aux rétrospectives et aux incidents `[méta]`
  du [JOURNAL](JOURNAL.md) : une leçon non consignée sera re-payée.)*
