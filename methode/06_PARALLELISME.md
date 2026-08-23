# Le parallélisme par chantiers

> **Ce que ce document régit :** le protocole de travail parallèle — chantiers,
> board, jetons, vagues, orchestrateur — et son extension à plusieurs humains.
> **Ce qu'il ne régit pas :** la conduite d'une session individuelle (voir
> [03_SESSIONS.md](03_SESSIONS.md)), le détail du workflow git et des merges (voir
> [05_GIT_PR.md](05_GIT_PR.md)), ni la répartition des décisions entre humains
> (voir [07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md)).

Vocabulaire. Un **chantier** (`C-XX`) est une unité de travail parallélisable à
périmètre exclusif. Le **board**
([docs/CHANTIERS.md](../template/docs/CHANTIERS.md)) coordonne. Un **jeton**
matérialise l'exclusivité d'une ressource partagée. Une **vague** est un lot de
chantiers lancés ensemble. L'**ORCH** (orchestrateur) est le rôle qui prépare et
consolide les vagues. Le **claim** est l'acte par lequel une session prend un
chantier à son compte.

## 1. Quand paralléliser — et quand s'abstenir

1. **Séquentiel d'abord.** Le socle se construit une tranche à la fois
   ([01_CYCLE_DE_VIE.md](01_CYCLE_DE_VIE.md)). On ne parallélise que sur un socle
   stable : conventions posées, CI verte, périmètres découpables sans se toucher.
2. **Ne pas sur-découper.** Une session sait déjà paralléliser **en interne** :
   les quatre grands outils (Claude Code, Codex, Gemini CLI, Cursor) offrent des
   sous-agents à contexte isolé, définis par des fichiers versionnés dans le repo
   (docs officielles consultées le 2026-07-05 — état détaillé dans
   [08_MULTI_OUTILS_IA.md](08_MULTI_OUTILS_IA.md)). Une session séparée ne se
   justifie que pour un **vrai** parallélisme de périmètres disjoints — jamais
   pour découper une tâche qu'une seule session mènerait mieux.
3. **Plafond : 2 à 3 chantiers en parallèle.** Au-delà, le coût de coordination
   et de rebase mange le gain — constat du projet pilote, qui a tenu ce plafond
   sur une quinzaine de vagues en quatre jours, jusqu'à quatre chantiers mergés
   le même jour sans collision de code.

## 2. Pourquoi ce n'est pas automatique

Deux sessions compétentes et de bonne foi peuvent se détruire mutuellement, parce
que trois choses restent **partagées** quel que soit le découpage :

1. **L'environnement de développement commun** — une base de données, un backend
   de dev, un déploiement de staging : deux sessions qui y écrivent en même temps
   produisent un état que ni l'une ni l'autre ne comprend.
2. **Les fichiers chauds du repo** — état courant, board, journal, fichiers de
   config transverses : deux écritures concurrentes = conflits et écrasements.
3. **Les suites de tests qui écrivent** — une suite e2e qui crée des données dans
   l'environnement commun invalide les vérifications de l'autre session.

Le protocole ne rend pas ces ressources parallélisables : il rend leur usage
**exclusif, déclaré et séquencé**. Les ressources exclusives de chaque projet
sont identifiées **au cadrage**
([docs/cadrage/01_STACK.md](../template/docs/cadrage/01_STACK.md)) et listées
dans la table des jetons du board.

## 3. Les six règles (non négociables)

- **R-1 — Un chantier = une session = une branche = un périmètre de fichiers
  EXCLUSIF, déclaré avant le code.** Le périmètre est écrit sur le board et dans
  le `C-XX.md` au claim ; tout fichier hors périmètre est interdit d'écriture.
  Deux chantiers dont les périmètres se recouvrent ne partent pas dans la même
  vague — l'ORCH les séquence.
- **R-2 — Un jeton d'exclusivité par ressource partagée.** Chaque ressource
  exclusive (base de données en écriture, suite e2e, déploiement…) a son jeton
  dans la table du board. **Au plus un chantier porteur d'un jeton donné par
  vague.** Les jetons sont attribués par l'ORCH à la préparation de vague —
  **jamais auto-attribués** par une session en cours de route.
- **R-3 — Écritures partagées : déclarées, idempotentes, hors fenêtre.** Une
  session qui doit exceptionnellement écrire dans une ressource dont elle n'a
  pas le jeton le fait : (a) en le **déclarant** dans son `C-XX.md` (quoi, où,
  comment annuler), (b) de façon **idempotente** (rejouable sans dégât), (c)
  **hors de la fenêtre d'activité** du porteur du jeton.
- **R-4 — Les fichiers d'état globaux sont le domaine exclusif de l'ORCH.**
  `SESSION_STATE.md`, `JOURNAL.md`, `GO_LIVE.md` : seul l'ORCH y écrit en mode
  parallèle. Une session de chantier écrit dans **son** `C-XX.md` et met à jour
  **sa** ligne du board — rien d'autre. C'est ce qui rend les états consolidables
  au lieu de conflictuels.
- **R-5 — Merges séquencés.** Avant de passer une PR en ready : rebase sur
  `main`, gates re-verts, **puis** merge par l'agent
  ([05_GIT_PR.md](05_GIT_PR.md)). Deux PR prêtes en même temps : **l'ordre du
  board fait foi** (la plus ancienne d'abord).
- **R-6 — Les garde-fous s'appliquent à chaque session.** Le parallélisme
  n'allège rien : spec gelée, preuves par exécution réelle, revue adversariale
  sur le non-trivial ([04_QUALITE.md](04_QUALITE.md)), interdits d'`AGENTS.md` —
  chaque session de chantier y est tenue comme si elle était seule.

## 4. Honnêteté sur le risque : éliminé vs assumé

Le protocole distingue explicitement — et l'écrit dans le board — ce qui est :

- **Éliminé par construction** : collisions de code (périmètres exclusifs),
  écritures concurrentes sur l'environnement (jetons), écrasement des états
  (R-4), merges croisés (R-5).
- **Résiduel assumé (bénin)** : conflits de rebase triviaux sur les fichiers de
  frontière, re-passage des gates après rebase, coordination humaine des vagues.
  **C'est le coût normal du parallélisme — pas un incident.** On ne consigne pas
  un `[méta]` pour un conflit de rebase résolu en deux minutes.

Cette distinction évite deux dérives symétriques : dramatiser le bénin (et
étouffer le parallélisme sous la procédure) ou banaliser le grave (et rejouer
les collisions que les règles éliminent).

## 5. Le cycle de vie d'un chantier

1. **Préparation** (ORCH) : périmètre exclusif, jetons, prompt de chantier
   ([modèle](../template/docs/chantiers/prompts/TEMPLATE_PROMPT_CHANTIER.md)) ;
   ligne au board en `PRÊT`.
2. **Claim** (session, skill
   [`lancer-chantier`](../template/.agents/skills/lancer-chantier/SKILL.md)) :
   la session vérifie d'abord **l'anti-doublon** — si sa ligne du board est déjà
   `EN COURS` avec une PR draft ouverte par quelqu'un d'autre, elle **s'arrête
   et le signale**. Sinon : ligne → `EN COURS`, création de
   [`C-XX.md`](../template/docs/chantiers/TEMPLATE_CHANTIER.md), branche, PR
   draft tôt.
3. **Build** : contre la checklist de la spec, dans le périmètre déclaré ;
   `C-XX.md` mis à jour **à chaque push** avec le prompt de reprise à jour.
4. **Saturation** (le cas échéant) : dernier commit = `C-XX.md` à jour + prompt
   de reprise `C-XX.(n+1)` ; la PR draft reste ouverte ; une session neuve
   reprend ([03_SESSIONS.md](03_SESSIONS.md)).
5. **Merge** : R-5, puis ligne du board → `MERGÉ` et bilan dans `C-XX.md`.
   **Jamais de retour arrière de statut** — un chantier qui rouvre est un
   nouveau chantier.

## 6. L'ORCHESTRATEUR

**Un rôle re-créable, pas une session immortelle.** Son prompt
([ORCHESTRATEUR.md](../template/docs/chantiers/prompts/ORCHESTRATEUR.md), skill
[`orchestrer`](../template/.agents/skills/orchestrer/SKILL.md)) est
**permanent** : tout l'état étant dans le repo, le même prompt re-crée le rôle
indéfiniment, dans n'importe quel outil, porté par n'importe qui.

**Une seule ORCH active à la fois.** L'incident fondateur : sur le projet
pilote, deux orchestrateurs ont été ouverts en parallèle ; leurs consolidations
se sont dupliquées et contredites, et le travail de l'un a dû être jeté. La
parade est une règle, pas un verrou : avant d'ouvrir une ORCH, vérifier qu'il
n'y a pas de PR `[ORCH]` ouverte ni d'ORCH signalée active dans
`SESSION_STATE.md`.

**L'ORCH ne code pas.** Ses PR ne touchent que les documents. Si un correctif de
code est nécessaire, elle en fait un chantier.

Sa mission, en six temps :

1. **Constater** l'état réel : PR ouvertes et mergées, `main`, environnement.
   **La réalité fait foi et corrige le board** — jamais l'inverse.
2. **Rendre compte** — en commençant **toujours** par les trois données de
   [GO_LIVE.md](../template/docs/GO_LIVE.md) : « palier courant · bloqueur n°1 ·
   prochaine bascule. »
3. **Arbitrer en groupé** : rassembler toutes les questions en attente, les
   poser en une fois avec recommandations, consigner chaque réponse en `D-xxx`
   le jour même ([07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md)).
4. **Préparer la vague** : 2-3 chantiers à périmètres **disjoints**, jetons
   attribués (au plus un porteur par jeton), prompts rédigés, consigne de
   lancement explicite (« ouvrir une session nommée X, coller le prompt Y »).
5. **Consolider** : `SESSION_STATE.md`, `JOURNAL.md`, `GO_LIVE.md`, décisions
   locales promues, ménage des branches.
6. **Se clore proprement** : PR docs `[ORCH]` mergée + point d'état final dans
   le chat. Le prompt permanent reste tel quel pour l'ORCH suivante.

**Quand ouvrir une ORCH** : en début de « journée projet » ; quand une vague se
termine ; quand un arbitrage bloque plusieurs chantiers ; quand le PO veut un
point d'état. Entre deux ORCH, personne ne tient la comptabilité du projet — et
c'est voulu : elle est dans le repo.

## 7. Plusieurs humains sur le même board

Le protocole a été éprouvé avec un seul humain pilotant des sessions IA ; il
s'étend à une équipe par une équivalence simple :

**Un collaborateur humain et son agent forment UNE session au sens de ce
protocole.** Elle claim un chantier, déclare son périmètre exclusif, porte (ou
non) des jetons, écrit dans son `C-XX.md`, séquence son merge — **R-1 à R-6
s'appliquent à l'identique, que la main soit humaine ou IA.**

1. **Le board dit qui — humain ou IA — porte quoi.** Chaque ligne `EN COURS`
   nomme son porteur (collaborateur + outil, ou session agent lancée par le PO).
   On ne « sait » pas oralement qui fait quoi : on le lit.
2. **Le claim anti-doublon vaut pour les humains.** Un collaborateur ne commence
   pas un chantier déjà `EN COURS` — même s'il pense aller plus vite.
3. **La saturation humaine existe aussi** : fin de journée, congé, départ. Même
   parade que la saturation de contexte : `C-XX.md` à jour + prompt de reprise —
   n'importe qui, humain ou agent, reprend en `C-XX.(n+1)`. C'est le même
   mécanisme qui rend les sessions jetables et les collaborateurs remplaçables
   sans perte.
4. **Revue croisée humaine sur les chantiers structurants** : un autre
   collaborateur que le porteur relit la PR avant le merge — l'agent merge
   ensuite lui-même, comme toujours. Qui est requis pour quoi :
   [07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md).
5. **Une seule ORCH, même à plusieurs humains.** Le rôle peut passer d'un
   collaborateur à l'autre (le prompt est permanent), mais jamais deux ORCH en
   parallèle — la règle du §6 ne connaît pas d'exception d'équipe.
6. **La communication passe par le repo.** Ce que deux humains se disent en
   couloir, en visio ou en messagerie privée n'existe pas tant que ce n'est pas
   consigné ([03_SESSIONS.md](03_SESSIONS.md)) — le principe 1 du
   [manifeste](00_MANIFESTE.md) s'applique aux humains comme aux agents.
