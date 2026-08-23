# Les rôles et la gouvernance

> **Ce que ce document régit :** qui décide quoi — les trois rôles fonctionnels,
> les GO humains explicites, la délégation de GO, la file `PENDING_PO`, la boucle
> de retours, les séances communes et la rétrospective de méthode.
> **Ce qu'il ne régit pas :** la coordination technique du travail parallèle
> (voir [06_PARALLELISME.md](06_PARALLELISME.md)) ni les rituels de session (voir
> [03_SESSIONS.md](03_SESSIONS.md)).

## 1. Trois rôles fonctionnels — pas de personas

IZIDEV définit ses rôles par **ce qu'ils décident et ce qu'ils prouvent**, pas
par des personnages ([00_MANIFESTE.md](00_MANIFESTE.md), origines). Un rôle est
une responsabilité, pas une personne : sur un petit projet, le même humain
cumule PO et collaborateur ; n'importe quel collaborateur peut tenir l'ORCH
(c'est un rôle du protocole chantiers, pas un quatrième rôle de gouvernance —
[06_PARALLELISME.md](06_PARALLELISME.md) §6).

### Le PO

- **Arbitre l'irréversible et le transverse** : les cinq classes de GO (§3), les
  décisions de périmètre et de conventions qui engagent plusieurs chantiers.
- **Fournit les entrées métier** — fichiers, comptes, contenus, contacts — et
  exécute les actions hors de portée des agents (consoles d'administration, DNS,
  paiements). Ces attentes vivent dans
  [PENDING_PO](../template/docs/PENDING_PO.md), jamais dans la tête de
  quelqu'un.
- **Donne des GO explicites et tracés** (§3). Sa maxime, héritée du projet
  pilote : **« plutôt répondre à dix questions que re-faire un module mal
  compris. »** Poser une question au PO n'est pas un aveu de faiblesse, c'est la
  méthode.
- **Ne code pas, ne merge pas, ne tient pas la comptabilité du projet** — la
  première est le travail des sessions, la deuxième celui de l'agent
  ([05_GIT_PR.md](05_GIT_PR.md)), la troisième celui de l'ORCH. Le PO relit où
  il veut (chat, écran partagé) ; **toute validation donnée hors du repo est
  re-consignée le jour même** ([03_SESSIONS.md](03_SESSIONS.md)).

### Le collaborateur

- **Pilote ses sessions** : lui et son agent forment une session au sens du
  protocole chantiers ([06_PARALLELISME.md](06_PARALLELISME.md) §7). Il choisit
  l'outil IA ; la méthode est la même
  ([08_MULTI_OUTILS_IA.md](08_MULTI_OUTILS_IA.md)).
- **Applique la méthode et en répond** : spec gelée avant code, preuves par
  exécution réelle, consignation le jour même — les règles de
  [04_QUALITE.md](04_QUALITE.md) engagent le collaborateur, pas seulement son
  agent.
- **Propose les arbitrages en questions groupées avec recommandation** — une
  question sans recommandation est une question à moitié posée
  ([02_ARTEFACTS.md](02_ARTEFACTS.md), `PENDING_PO`).
- **Relit les PR structurantes de ses pairs** (revue croisée, §2) et **peut
  recevoir des délégations de GO écrites** (§4).
- Son parcours d'entrée : [../guides/ONBOARDING.md](../guides/ONBOARDING.md).

### L'agent IA

- **Exécute dans son périmètre déclaré, prouve, consigne.** Autonome sur le
  réversible : dans le périmètre demandé, il ne re-demande pas la permission à
  chaque geste.
- **Merge lui-même** quand la PR est verte et relue — ne pas attendre pour rien
  ([05_GIT_PR.md](05_GIT_PR.md)).
- **Ne tranche jamais l'irréversible ni le flou** : décision manquante =
  question **avant** le code, groupée si non bloquante — jamais un choix
  silencieux. Les huit pièges de l'exécutant IA et leurs parades :
  [04_QUALITE.md](04_QUALITE.md).

## 2. Qui tranche quoi

| Nature de la décision | Qui tranche | Trace |
|---|---|---|
| **Irréversible** (les 5 classes du §3) | le PO — ou son délégataire écrit (§4) | GO explicite + `D-xxx` le jour même |
| **Transverse** : périmètre, conventions, ce qui engage plusieurs chantiers | le PO, sur proposition groupée avec recommandation | `D-xxx` / `ADR-xxx` |
| **Locale et réversible**, dans le périmètre d'un chantier | la session qui le porte (collaborateur ou agent) | `D-Sxx-n` dans la spec |
| **Conflit de coordination** entre chantiers ou porteurs | l'ORCH propose et séquence ; le PO tranche si le désaccord persiste | board + `D-xxx` |

**Revue croisée humaine** : sur les chantiers structurants (voie complète avec
critère d'irréversibilité ou de surface — [01_CYCLE_DE_VIE.md](01_CYCLE_DE_VIE.md),
les deux routes), un collaborateur **autre que le porteur** relit la PR avant le
merge. La revue adversariale par agent ([04_QUALITE.md](04_QUALITE.md)) ne la
remplace pas : elle cherche des défauts, la revue croisée humaine transmet la
connaissance — c'est elle qui évite qu'un module ne soit compris que par la
personne (ou la session) qui l'a écrit.

## 3. Les cinq classes de GO humain explicite

Aucune session — et aucun collaborateur agissant seul — n'exécute sans GO :

1. **Prod** : tout ce qui touche l'environnement de production.
2. **Dépense** : activer un service payant, engager un coût récurrent.
3. **Message externe** : e-mail réel, notification à de vraies personnes,
   publication.
4. **Suppression de données** : tout DELETE irréversible — le GO porte sur une
   **liste chiffrée** relue avant exécution.
5. **Changement de périmètre** : ajouter, retirer ou déplacer un objectif gelé
   au cadrage.

Les règles du GO :

- **Explicite** : le mot « GO » (ou équivalent sans ambiguïté) sur une action
  nommée. **Le silence ne vaut jamais GO** ; une absence d'objection non plus.
- **Spécifique** : un GO par action irréversible — pas de « GO global » sur un
  lot hétérogène. Pour les actions de masse : la séance commune (§6).
- **Tracé** : donné par écrit, ou re-consigné le jour même (`D-xxx`, historique
  de [GO_LIVE](../template/docs/GO_LIVE.md)). Un GO introuvable dans le repo
  n'a pas été donné.
- **Préparé** : sur l'irréversible lourd, le GO se donne sur un runbook écrit à
  froid, déroulé étape par étape ([02_ARTEFACTS.md](02_ARTEFACTS.md), runbooks).

## 4. La délégation de GO

Le projet pilote avait un bus factor de 1 : tout GO passait par un seul humain,
et des travaux sont restés bloqués des jours dans sa file d'attente. La
correction est la **délégation écrite** :

1. **Le PO peut déléguer des classes de GO** (du §3) à un collaborateur senior.
2. **Par écrit, dans l'`AGENTS.md` du projet** ([template](../template/AGENTS.md),
   section « en cas de doute ») : classe de GO, délégataire, limites (plafond de
   dépense, environnements couverts…), date — et la décision `D-xxx` qui la
   fonde. **Une délégation orale n'existe pas.**
3. **Par défaut, rien n'est délégué.** Tout GO non couvert par une ligne écrite
   remonte au PO. Le délégataire ne sous-délègue pas.
4. **Le délégataire trace ses GO exactement comme le PO** (§3) — la délégation
   déplace la signature, pas les règles.
5. **Révocable à tout moment** : mise à jour de l'`AGENTS.md` + décision
   consignée, comme toute supersession.

## 5. La file `PENDING_PO`

Le temps d'arbitrage humain est le goulot d'étranglement d'un projet exécuté par
agents ([00_MANIFESTE.md](00_MANIFESTE.md), principe 4). La file
[PENDING_PO](../template/docs/PENDING_PO.md) le protège :

1. **Tout ce qui attend le PO sans bloquer la session s'y range** — la session
   continue sur autre chose au lieu d'attendre.
2. **Une question = contexte + recommandation + urgence.** Le PO doit pouvoir
   trancher en lisant la ligne, pas en re-faisant l'enquête.
3. **Les questions se posent groupées** — en séance, ou via les questions
   structurées de l'outil quand il en a en mode normal (au 2026-07-05 : Claude
   Code et Gemini CLI en disposent ; Codex et Cursor les réservent à leur mode
   plan — voir [08_MULTI_OUTILS_IA.md](08_MULTI_OUTILS_IA.md)) — jamais
   dispersées au fil de l'eau.
4. **Chaque réponse devient une décision consignée le jour même** — la ligne de
   la file pointe vers sa `D-xxx`.

## 6. La boucle de retours

Les retours du PO — et, en exploitation, ceux des utilisateurs
([12_EXPLOITATION.md](12_EXPLOITATION.md)) — suivent une boucle invariante,
outillée par `docs/RETOURS_PO_<date>.md` ([02_ARTEFACTS.md](02_ARTEFACTS.md)) :

1. **Verbatim gelé** : le retour est cité tel quel, daté — pas paraphrasé.
2. **Cartographie code-grounded, le jour même** : pour chaque retour, ce que le
   code fait réellement, vérifié `fichier:ligne`. Le constat peut dépasser le
   retour — on instruit la réalité du code, pas seulement la plainte.
3. **Questions groupées AVANT le code**, chacune avec recommandation.
4. **Décisions consignées** (`D-xxx`), qui citent ce qu'elles révisent.
5. **Chantiers dimensionnés** (S/M/L) au board, périmètres exclusifs.
6. **Correction re-prouvée et retour annoté** : le retour d'origine reçoit la
   mention « traité (C-XX, PR #n) » — la boucle est fermée quand le PO peut le
   constater, pas quand l'agent le déclare.

## 7. Les séances communes (actions de masse)

Une action de masse — provisioning de comptes réels, purge de données, mailing —
ne passe ni par un GO au fil du chat ni par la file : elle se fait **en séance**,
PO (ou délégataire) et session ensemble :

1. **Dry-run chiffré** préparé à l'avance : ce qui sera créé/modifié/supprimé,
   en nombres exacts et en listes consultables.
2. **Relecture en séance** : le PO lit les chiffres, pose ses questions, tranche
   les cas limites.
3. **GO explicite en séance**, puis **apply immédiat** par la session, sous les
   yeux du PO.
4. **Bilan consigné** le jour même : chiffres constatés vs annoncés, écarts,
   décision(s) `D-xxx`.

Sur le projet pilote, le provisioning de masse de plusieurs centaines de
comptes utilisateurs réels a suivi exactement ce déroulé — et la décision qui
l'impose a été consignée le jour même.

## 8. La rétrospective de méthode

En fin de phase ou de palier, l'équipe (PO + collaborateurs, avec l'aide d'une
session) tient une rétrospective **de la méthode elle-même** :

1. **Constater ce qui a coûté** : rework, incidents `[méta]` du journal, rituels
   systématiquement esquivés, zones de churn — les faits, pas les impressions.
2. **En tirer des leçons consignées** : section « Leçons » de
   `docs/DECISIONS.md` ([template](../template/docs/DECISIONS.md)).
3. **Les transformer en changements de règles** : PR sur l'`AGENTS.md` du projet
   pour le local ; PR sur ce repo (izidev) pour ce qui vaut pour tous les
   projets — la méthode évolue comme un projet IZIDEV
   ([00_MANIFESTE.md](00_MANIFESTE.md), principe 6).
4. **Tracer** : entrée `[méta]` dans le JOURNAL du projet, datée, avec le
   pointeur vers la PR.

Un rituel esquivé par toutes les sessions n'est pas une faute des sessions :
c'est un signal sur le rituel. La rétrospective est l'endroit où ce signal
devient une décision — au lieu d'un contournement silencieux.
