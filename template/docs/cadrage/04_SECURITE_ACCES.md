> ⚠️ TEMPLATE — à remplir en **session de cadrage** (l'agent propose, {{PO}}
> arbitre ; décisions `D-xxx` / `ADR-xxx` consignées). Une fois complet :
> datez le gel, supprimez ce bandeau. Les règles transverses — jamais
> adaptables — sont dans [../../AGENTS.md](../../AGENTS.md) §9-§10 ; ce
> document gèle le modèle PROPRE au projet.

# 04 — Sécurité & accès de {{PROJET}}

> **GELÉ le AAAA-MM-JJ** (D-xxx / ADR-xxx…).

## §1 — Modèle d'autorisation (qui voit quoi, qui écrit quoi)

**Où l'autorisation fait autorité** : <la couche serveur qui décide — règles de
la base, middleware, policies — jamais le front : le front route et affiche,
il n'autorise rien> (ADR-xxx).

| Ressource | <rôle 1> | <rôle 2> | <rôle 3> |
|---|---|---|---|
| <ex. commandes> | lecture : les siennes · écriture : oui | lecture : tout · écriture : oui | aucune |
| <…> | | | |

## §2 — Secrets (inventaire — JAMAIS les valeurs)

| Secret | Où il vit | Qui y accède |
|---|---|---|
| <ex. clé API du service d'e-mail> | <coffre de secrets côté serveur> | <fonctions serveur dédiées uniquement> |

Rappels non négociables ([../../AGENTS.md](../../AGENTS.md) §9) : `.env`
gitignoré, `.env.example` seul committé ; scan de secrets en CI dès le jour 1 ;
une clé collée en clair — chat compris — est compromise : révoquer + recréer.

## §3 — Surfaces publiques

Ce qui est accessible SANS authentification — liste **exhaustive et voulue** ;
tout le reste exige une session :

- <ex. page de connexion, page publique X>
- **Self-service involontaire à exclure** : <ex. inscription ouverte alors que
  le produit est sur invitation (D-xxx) ; reset de mot de passe énumérable ;
  upload anonyme>

## §4 — Politique de comptes de test

1. Comptes de fixtures **marqués** : <préfixe / domaine dédié, ex. `test+…@`>.
2. **Mots de passe de fixtures ≠ secrets réels** ; générés, pas réutilisés ;
   **jamais de défaut silencieux vers un mot de passe committé** — un script
   qui ne trouve pas son secret s'arrête, il n'improvise pas.
3. Jamais de compte de test sur des données réelles sans déclaration (R-3) ;
   **nettoyage prouvé** (liste chiffrée avant/après).

## §5 — Revue de durcissement AVANT toute ouverture à de vrais utilisateurs

À dérouler et prouver avant la bascule d'ouverture
([../GO_LIVE.md](../GO_LIVE.md)) :

- [ ] Surfaces publiques re-vérifiées (§3 exhaustif — rien d'exposé par accident)
- [ ] Self-service involontaire fermé (inscriptions, resets, uploads, API)
- [ ] Défauts de configuration passés en revue (CORS, en-têtes, quotas, modes debug)
- [ ] Scan de secrets vert sur l'historique complet (CI `secrets` lancée en
      workflow_dispatch) ; clés tournées si doute
- [ ] Comptes et données de test purgés ou neutralisés (preuve chiffrée)
- [ ] Moindre privilège re-vérifié (aucun credential admin côté client)
