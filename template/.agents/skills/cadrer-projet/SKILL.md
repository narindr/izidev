---
name: cadrer-projet
description: À invoquer une seule fois au démarrage d'un projet neuf (template IZIDEV copié, placeholders remplis), ou pour re-cadrer un palier majeur — conduit avec le PO, document par document, le cadrage (00→04, gelé) puis le découpage en tranches (05_SLICES) dans la foulée, et consigne chaque décision.
---

# Cadrer un projet

Le cadrage transforme un brief oral en documents **gelés** qui serviront de
contexte à toutes les sessions suivantes. **Zéro code pendant le cadrage** :
la sortie est exclusivement documentaire. Les décisions gelées restent
challengeables au build — à condition de re-consigner le jour même.

## 0. Préconditions

- Le template est en place (`AGENTS.md`, `docs/cadrage/`, `docs/DECISIONS.md`…)
  et les placeholders de base sont remplis.
- Le PO ({{PO}}) est disponible : le cadrage est un dialogue, pas un monologue.
  Il préfère répondre à dix questions que re-faire un module mal compris.

## 1. Conduite générale — document par document

La session couvre deux phases du cycle de vie : le **cadrage** (`00→04`,
gelés en fin de passe), puis — dans la foulée si {{PO}} est disponible,
en session dédiée sinon — le **découpage** (`05_SLICES`). Pour CHAQUE
document de `docs/cadrage/` :

1. Proposer un **squelette pré-rempli** à partir du brief et des échanges déjà
   eus — jamais une page blanche à remplir par le PO.
2. Poser les questions restantes **par lots groupés, chacune avec une
   recommandation argumentée** (outil de question structurée si l'agent en
   dispose, sinon liste numérotée dans le chat).
3. Consigner CHAQUE arbitrage en décision `D-xxx` (produit / métier) ou
   `ADR-xxx` (technique — `01_STACK` notamment), 1 ligne + pointeur, dans
   `docs/DECISIONS.md`, **le jour même**.
4. Geler le document : bandeau daté « Gelé le AAAA-MM-JJ (D-xxx, D-yyy…) ».

## 2. Les six documents et leurs questions clés

- **`00_PERIMETRE.md`** — la vision en 3 phrases ; le **signal de succès** :
  « dans 12 mois, qu'est-ce qui devra être vrai pour dire que c'était une
  bonne décision ? » ; les paliers **V1.0 (noyau) / V1.1 (confort) / V1.2
  (différenciateur)** ; les non-objectifs explicites ; les invariants produit
  non négociables.
- **`01_STACK.md`** — chaque choix avec son POURQUOI et une **source datée**
  (vérifier la fraîcheur sur le web avant d'affirmer quoi que ce soit sur un
  outil externe ; versions = lockfile, jamais en dur dans les docs) ; les
  **ressources exclusives** (base partagée, suite e2e qui écrit,
  déploiement…) — elles deviendront les jetons du board `docs/CHANTIERS.md` ;
  les environnements (dev / staging / prod) ; ce qu'on ne choisit PAS et
  pourquoi.
- **`02_DONNEES.md`** — entités du domaine, invariants (« qui fait foi » pour
  chaque donnée), cycle de vie des objets métier, règles de référence et de
  suppression.
- **`03_SURFACES_UX.md`** — surfaces × rôles utilisateurs, parcours
  principaux, états à concevoir (chargement, vide, erreur, permission…),
  invariants de design à geler pour le projet.
- **`04_SECURITE_ACCES.md`** — qui voit / écrit quoi ; gestion des secrets
  (`.env` gitignoré, jamais de secret dans le chat) ; surfaces publiques ;
  politique de comptes de test (mots de passe de fixtures ≠ secrets réels).
- **`05_SLICES.md`** *(découpage — s'engage une fois `00→04` gelés)* —
  découpage en tranches ordonnées par dépendance :
  **producteur de données avant consommateur, le plus risqué en dernier de
  vague** ; par slice : objectif, dépend de, preuve de fini.

## 3. Élicitation optionnelle (menu)

Sur la dernière section produite, proposer au PO 2 ou 3 techniques parmi :
pre-mortem (« le projet a échoué dans six mois : pourquoi ? »), red team,
inversion, questionnement socratique, 5 pourquoi, personas extrêmes,
contraintes inversées, six chapeaux. **S'arrêter dès qu'une passe ne produit
plus de décision nouvelle.**

## 4. Adapter l'AGENTS.md du projet

Reporter dans `AGENTS.md` (source unique lue par tous les agents) : identité
du projet, stack et conventions d'environnement, ressources exclusives et
jetons, GO humains éventuellement délégués. Renseigner la table des jetons de
`docs/CHANTIERS.md`. Supprimer les bandeaux `⚠️ TEMPLATE` devenus sans objet.

## 5. Sortie et clôture

- `docs/cadrage/00→04` **gelés** (cadrage), puis `05_SLICES` rempli et
  **gelé** (découpage — enchaîné dans la même session, ou en session dédiée
  si {{PO}} doit y revenir) ; décisions initiales dans `docs/DECISIONS.md` ;
  `AGENTS.md` adapté ; questions restées ouvertes dans `docs/PENDING_PO.md`.
- PR (draft → ready → merge) ; puis clore la session (skill `clore-session`)
  avec un prompt de reprise pointant la **première spec** à rédiger
  (skill `rediger-spec`, première slice de `05_SLICES.md`).

Référence normative : `methode/01_CYCLE_DE_VIE.md` et `methode/04_QUALITE.md`
(élicitation) du repo izidev.

## Dégradation gracieuse

Sans accès aux outils (pas d'écriture de fichiers), produire les documents à
copier-coller : chaque doc de cadrage complet dans un bloc de code, précédé de
son chemin de destination, plus le lot de questions au PO — un humain colle
et committe.
