# Les artefacts canoniques

> **Ce que ce document régit :** l'inventaire des artefacts de la méthode — rôle,
> structure, qui écrit, quand, règle d'or — et la hiérarchie des sources de vérité.
> **Ce qu'il ne régit pas :** l'enchaînement des phases qui les produisent (voir
> [01_CYCLE_DE_VIE.md](01_CYCLE_DE_VIE.md)) ni les rituels de session (voir
> [03_SESSIONS.md](03_SESSIONS.md)). Chaque artefact décrit ici existe en version
> prête à l'emploi dans `template/` — le lien est donné à chaque section.

## Les trois règles transverses

1. **Chaque information a UN document canonique.** Les autres documents la LIENT,
   ne la recopient pas. La redondance crée la dérive — sur le projet pilote, chaque
   orchestrateur commençait par réconcilier des documents qui s'étaient contredits.
2. **Un doc subordonné qui contredit sa source canonique est en faute** : on suit
   la source, on corrige le subordonné. Cas inverse (la source amont est périmée) :
   bandeau « supersédé » daté sur la source + décision consignée — jamais de
   réécriture silencieuse.
3. **La réalité fait foi.** L'état réel (PR, `main`, environnement d'exécution)
   corrige les documents qui ont dérivé — jamais l'inverse.

## Hiérarchie des sources de vérité

| Sujet | Qui fait foi |
|---|---|
| Règles du projet | `AGENTS.md` |
| État courant, prochaines actions | `SESSION_STATE.md` |
| Décisions (produit et technique) | `docs/DECISIONS.md` |
| Périmètre, paliers, non-objectifs | `docs/cadrage/00_PERIMETRE.md` |
| Stack et ses raisons | `docs/cadrage/01_STACK.md` |
| Modèle de données | `docs/cadrage/02_DONNEES.md` — le schéma réel de la base prime sur les docs |
| Contrat d'une tranche | sa spec `docs/specs/S<nn>_<slug>.md` |
| Attribution des chantiers et des jetons | `docs/CHANTIERS.md` (le board) |
| État d'un chantier | `docs/chantiers/C-XX.md` |
| Distance au fonctionnel | `docs/GO_LIVE.md` |
| Versions des dépendances | le lockfile — jamais un numéro de version en dur dans un doc |
| Chronologie | `docs/JOURNAL.md` |
| Comportement du produit | le code mergé sur `main` et son exécution réelle — priment sur tout document |

## Inventaire

### `AGENTS.md` — la constitution ([template](../template/AGENTS.md))

- **Rôle** : source unique des règles pour tout agent — IA ou humain — quel que
  soit l'outil. Les wrappers d'outil (`CLAUDE.md`…) ne font que pointer dessus,
  zéro duplication ([08_MULTI_OUTILS_IA.md](08_MULTI_OUTILS_IA.md)).
- **Structure** : principes → identité du projet → stack → rituel de démarrage →
  sources de vérité → règle dure → conventions → git & PR → sécurité → interdits →
  « en cas de doute ». **≤ 200 lignes**, Markdown pur.
- **Qui / quand** : adapté du template à l'amorçage ; modifié rarement, sur
  décision consignée — chaque règle ajoutée porte sa date et son origine.
- **Règle d'or** : **une règle absente d'`AGENTS.md` (ou d'un doc qu'il désigne)
  n'engage personne.**

### `SESSION_STATE.md` — l'état courant ([template](../template/SESSION_STATE.md))

- **Rôle** : LE fichier lu en premier à chaque session : direction, état des
  travaux, « à lancer », actions en attente côté PO.
- **Structure** : blocs datés, le plus récent en tête. **Borné : bloc courant +
  les 5 précédents** ; le reste part chaque mois dans
  [`docs/archive/`](../template/docs/archive/README.md).
- **Qui / quand** : mis à jour en clôture de session ; en mode parallèle, domaine
  exclusif de l'ORCH — une session de chantier écrit dans SON `C-XX.md`
  ([06_PARALLELISME.md](06_PARALLELISME.md)).
- **Règle d'or** : **le présent et le futur vivent ici ; le passé va au JOURNAL.**
  Sur le projet pilote, ce fichier a dépassé 2 000 lignes faute de règle de
  rotation : le document « lu en premier » était devenu le plus coûteux à lire.
  La borne corrige exactement cela.

### `docs/DECISIONS.md` — le registre des décisions ([template](../template/docs/DECISIONS.md))

- **Rôle** : toute décision arbitrée, en **1 ligne + pointeur** vers le détail.
- **Structure** : séries transverses `D-xxx` (produit) et `ADR-xxx` (technique),
  numéros attribués par l'ORCH ou la session unique active ; décisions locales
  `D-Sxx-n` numérotées dans leur spec, consolidées par l'ORCH. Chaque ligne dit :
  quoi, qui a décidé, quand, ce qu'elle révise.
- **Qui / quand** : la session qui obtient l'arbitrage, **le jour même**.
- **Règle d'or** : **supersession explicite** — une décision se révise par une
  nouvelle décision qui cite l'ancienne, jamais par réécriture. Et **une
  validation donnée dans le chat n'existe que re-consignée ici le jour même**.
  (L'attribution centralisée des numéros corrige un défaut du pilote : attribués à
  la main par des sessions parallèles, ils devenaient non monotones.)

### `docs/JOURNAL.md` — la chronologie ([template](../template/docs/JOURNAL.md))

- **Rôle** : ce qui s'est passé, dans l'ordre — l'audit et la mémoire longue.
- **Structure** : **append-only** ; 1 à 3 lignes par entrée datée, avec preuves
  (n° de PR) ; tag `[méta]` pour les incidents de process ou d'outillage.
- **Qui / quand** : clôture de session (mode séquentiel) ; consolidation ORCH
  (mode parallèle).
- **Règle d'or** : **on n'édite jamais une entrée passée.**

### `docs/cadrage/` — le cadrage gelé ([template](../template/docs/cadrage/00_PERIMETRE.md))

- **Rôle** : les décisions structurantes, une par document : `00_PERIMETRE`,
  `01_STACK`, `02_DONNEES`, `03_SURFACES_UX`, `04_SECURITE_ACCES`, `05_SLICES`.
  Chaque fichier est la source canonique de son sujet.
- **Structure** : bandeau de gel daté citant les décisions qui le fondent, puis le
  contenu par paliers/invariants/non-objectifs selon le document.
- **Qui / quand** : rédigé en session de cadrage (`00→04`, puis `05_SLICES` en
  phase de découpage, dans la foulée — [01_CYCLE_DE_VIE.md](01_CYCLE_DE_VIE.md),
  phase 3) — l'agent propose, le PO arbitre — puis gelé ; amendements datés
  inline ensuite.
- **Règle d'or** : **gelé mais challengeable avec re-consignation** — le build
  peut faire réviser une décision de cadrage, à condition de la consigner le jour
  même.

### `docs/specs/` — les specs de tranche ([template](../template/docs/specs/TEMPLATE_SPEC.md))

- **Rôle** : le contrat auto-suffisant d'une tranche : tout ce qu'une session doit
  savoir pour construire sans rien inventer.
- **Structure** (`S<nn>_<slug>.md`) : méta → objectif et invariants → conception
  (`D-Sxx-n`) → **checklist d'acceptation vérifiable par exécution** → périmètre
  de fichiers → plan de tâches mappées à la checklist → gate PASS/CONCERNS/FAIL →
  record d'exécution (outil/modèle, écarts, fichiers touchés, preuves).
- **Qui / quand** : rédigée avant le chantier, **gelée avant le code** ; le record
  d'exécution se remplit au build.
- **Règle d'or** : **pas de code tant que la checklist n'est pas gelée**
  ([04_QUALITE.md](04_QUALITE.md)).

### `docs/CHANTIERS.md` — le board ([template](../template/docs/CHANTIERS.md))

- **Rôle** : LE tableau de coordination du travail parallèle : qui — humain ou
  IA — porte quoi, avec quel périmètre et quels jetons.
- **Structure** : rappel du protocole ([06_PARALLELISME.md](06_PARALLELISME.md)) +
  table des jetons de ressources exclusives + board (ID, intitulé, périmètre
  exclusif, jetons, statut, branche/PR, notes). Statuts :
  `PRÊT → EN COURS → MERGÉ → ARCHIVÉ` (+ `GELÉ`), **jamais de retour arrière**.
- **Qui / quand** : chaque session met à jour SA ligne au claim et au merge ;
  l'ORCH tient tout le reste.
- **Règle d'or** : **le board dit qui porte quoi ; la réalité (PR, `main`) le
  corrige — jamais l'inverse.**

### `docs/chantiers/C-XX.md` — l'état d'un chantier ([template](../template/docs/chantiers/TEMPLATE_CHANTIER.md))

- **Rôle** : l'assurance-vie du chantier : état exact, preuves, prompt de reprise.
- **Structure** : identité et périmètre exclusif → jetons → arbitrages reçus →
  travail réalisé avec preuves → résiduels consignés → **prompt de reprise à
  jour** → bilan final.
- **Qui / quand** : créé **au claim**, mis à jour **à chaque push**, clos par le
  bilan.
- **Règle d'or** : une session de chantier n'écrit son état QUE là ; si elle
  sature, la session suivante (`C-XX.(n+1)`) repart de ce fichier
  ([03_SESSIONS.md](03_SESSIONS.md)).

### `docs/chantiers/prompts/` — les prompts ([ORCHESTRATEUR](../template/docs/chantiers/prompts/ORCHESTRATEUR.md), [chantier](../template/docs/chantiers/prompts/TEMPLATE_PROMPT_CHANTIER.md))

- **Rôle** : le texte exact à coller dans une session neuve. `ORCHESTRATEUR.md`
  est **permanent** : tout l'état étant dans le repo, le même prompt re-crée le
  rôle indéfiniment.
- **Structure** : titre de session en tête, lectures obligatoires, contexte,
  mission, périmètre exclusif, définition de fini, interdits, consigne de reprise.
- **Qui / quand** : préparés par l'ORCH à chaque vague.
- **Règle d'or** : le prompt commence par l'identité du chantier — même mal
  nommée, la session se sait `C-XX`.

### `docs/PENDING_PO.md` — la file d'attente humaine ([template](../template/docs/PENDING_PO.md))

- **Rôle** : tout ce qui est bloqué côté PO : questions, entrées à fournir, GO en
  attente.
- **Structure** : tableau — posé le, question, contexte/lien, **recommandation**,
  urgence, répondu le → décision `D-xxx`.
- **Qui / quand** : toute session qui bute sur un arbitrage non urgent ; le PO
  dépile, chaque réponse devient une décision consignée
  ([07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md)).
- **Règle d'or** : **une question sans recommandation est une question à moitié
  posée.**

### `docs/GO_LIVE.md` — la distance au fonctionnel ([template](../template/docs/GO_LIVE.md))

- **Rôle** : répondre en 30 secondes à « où en est-on ? ».
- **Structure** : tableau des paliers → **palier courant, bloqueur n°1, prochaine
  bascule** → historique daté des bascules.
- **Qui / quand** : mis à jour par chaque ORCH ; les bascules de palier sont des
  GO du PO.
- **Règle d'or** : tout compte-rendu d'orchestrateur **commence** par ces trois
  données ([06_PARALLELISME.md](06_PARALLELISME.md)).

### `docs/RETOURS_PO_<date>.md` — les retours humains

- **Rôle** : geler et instruire les retours d'usage du PO — et, en exploitation,
  ceux des utilisateurs ([12_EXPLOITATION.md](12_EXPLOITATION.md)).
- **Structure** : verbatim gelé → constat code-grounded (`fichier:ligne`) →
  cause → chantier proposé (taille S/M/L) → questions groupées avec
  recommandation, à trancher **avant** le code.
- **Qui / quand** : la session qui reçoit les retours les cartographie le jour
  même ; boucle complète dans [07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md).
- **Règle d'or** : le constat peut dépasser le retour — **on instruit la réalité
  du code, pas seulement la plainte.**

### `docs/RECETTE_<date>.md` — la recette

- **Rôle** : la passe exhaustive de vérification par exécution réelle avant une
  bascule de palier.
- **Structure** : grille surfaces × rôles × viewports (× langues si i18n) avec
  verdicts → correctifs triviaux appliqués inline et listés → **restes consignés**
  (sévérité P0→P3 + `fichier:ligne`, sans code) → synthèse pour la décision du PO.
- **Qui / quand** : une session dédiée, avant chaque palier
  ([04_QUALITE.md](04_QUALITE.md)).
- **Règle d'or** : **la recette constate et consigne ; elle ne corrige que le
  trivial** — le reste devient des chantiers.

### `docs/runbooks/` — les runbooks ([template](../template/docs/runbooks/TEMPLATE_RUNBOOK.md))

- **Rôle** : permettre à quelqu'un qui n'a pas construit le composant de le
  diagnostiquer et d'agir — dès le premier jour d'astreinte.
- **Structure** : composant → symptômes → diagnostic (logs, métriques et leur
  signification) → gestes typés (acteur, GO requis ?, réversible ?, vérification)
  → dépendances et pannes amont → contacts.
- **Qui / quand** : écrit **à froid**, avant le premier déploiement ou incident.
  Les runbooks d'irréversible sont des documents de compréhension à zéro
  exécution, déroulés étape par étape sur GO humain.
- **Règle d'or** : **un composant en production sans runbook n'est pas fini**
  ([12_EXPLOITATION.md](12_EXPLOITATION.md)).

### `docs/VEILLE_<sujet>.md` — la veille

- **Rôle** : matérialiser une vérification de fraîcheur sur un sujet externe
  (outil, API, pattern).
- **Structure** : sources datées → faits → décisions repo → ce qui change pour
  les sessions.
- **Qui / quand** : toute session, avant d'affirmer ou de choisir sur de
  l'externe ([10_VEILLE.md](10_VEILLE.md)).
- **Règle d'or** : **une veille qui ne finit pas en artefact et en décision
  consignée n'a pas eu lieu.**

### `docs/archive/` — l'archive ([template](../template/docs/archive/README.md))

- **Rôle** : recevoir la rotation mensuelle de `SESSION_STATE.md` et les documents
  supersédés qu'on garde lisibles, hors du chemin des sessions.
- **Règle d'or** : **on archive, on ne supprime pas** — l'histoire reste
  consultable sans coûter du contexte à chaque démarrage.
