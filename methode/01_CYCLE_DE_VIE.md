# Le cycle de vie d'un projet

> **Ce que ce document régit :** la vue d'ensemble du cycle — les phases, le
> pipeline d'artefacts, le choix entre voie complète et voie rapide, et
> l'espace d'exploration (spike).
> **Ce qu'il ne régit pas :** le détail de chaque phase — chaque section renvoie au
> document qui fait foi ([02_ARTEFACTS.md](02_ARTEFACTS.md) pour les artefacts,
> [04_QUALITE.md](04_QUALITE.md) pour la règle dure, [06_PARALLELISME.md](06_PARALLELISME.md)
> pour les chantiers).

## Le principe : un pipeline d'artefacts

Chaque phase produit des documents versionnés qui deviennent **le contexte de la
phase suivante**. Un agent ne charge jamais « tout le projet » : il charge
l'artefact de sa phase — qui doit donc être **auto-suffisant**. C'est ce qui permet
des sessions jetables ([03_SESSIONS.md](03_SESSIONS.md)) et des outils IA
interchangeables ([08_MULTI_OUTILS_IA.md](08_MULTI_OUTILS_IA.md)).

```
AMORÇAGE       template/ copié → placeholders remplis → CI active
    │
    ▼
CADRAGE        session de cadrage → docs/cadrage/00→04 GELÉS + AGENTS.md adapté
    │          + décisions initiales (D-xxx) + signal de succès + paliers V1.0/V1.1/…
    ▼
DÉCOUPAGE      docs/cadrage/05_SLICES.md : tranches ordonnées par dépendances
    │
    ▼
CONSTRUCTION   pour chaque tranche :
    │          spec GELÉE → gate PASS/CONCERNS/FAIL → build → preuves → PR → merge
    │          (séquentiel d'abord ; parallèle par chantiers C-XX sur socle stable)
    ▼
RECETTE        docs/RECETTE_<date>.md : grille surfaces × rôles × viewports,
    │          exécution réelle, restes consignés et routés
    ▼
LIVRAISON      docs/GO_LIVE.md : bascules de palier sur GO humain, runbooks à froid
    │
    ▼
EXPLOITATION   incidents, veille, retours d'usage → nouveaux chantiers
               (la boucle recommence : retour → décision → chantier → preuve)
```

## Phase 1 — Amorçage

Copier `template/` dans un repo neuf, remplir les placeholders (`{{PROJET}}`,
`{{PO}}`, `{{STACK}}`…), vérifier les skills, activer la CI. Pas-à-pas complet :
[../guides/DEMARRER_UN_PROJET.md](../guides/DEMARRER_UN_PROJET.md). Sortie : un
repo prêt pour la session de cadrage. Tant que le cadrage n'est pas gelé, le README
du projet affiche **« Statut : cadrage — pas encore de code applicatif »**.

## Phase 2 — Cadrage

Une session de cadrage (skill
[`cadrer-projet`](../template/.agents/skills/cadrer-projet/SKILL.md)) remplit
[docs/cadrage/](../template/docs/cadrage/00_PERIMETRE.md) `00→04` : périmètre,
stack, données, surfaces UX, sécurité et accès. Deux questions structurantes :

1. **Le signal de succès** : « dans 12 mois, qu'est-ce qui devra être vrai pour
   dire que c'était une bonne décision ? »
2. **Les paliers** : V1.0 (noyau) / V1.1 (confort) / V1.2 (différenciateur) — et
   les non-objectifs, aussi importants que les objectifs.

L'agent rédige et propose ; le PO arbitre chaque décision, consignée le jour même
(`D-xxx`). En fin de cadrage, les documents sont **gelés** (bandeau daté) —
challengeables au build avec re-consignation. Règle absolue de la phase :
**zéro code applicatif pendant le cadrage.** L'élicitation (pre-mortem, red team,
inversion…) est optionnelle mais rentable sur les sujets risqués
([04_QUALITE.md](04_QUALITE.md)).

## Phase 3 — Découpage

Une fois `00→04` gelés, le découpage s'enchaîne **dans la foulée du cadrage** —
même session et même skill `cadrer-projet` quand le PO est disponible, session
dédiée sinon. [docs/cadrage/05_SLICES.md](../template/docs/cadrage/05_SLICES.md)
découpe le périmètre en **tranches** : une tranche = un lot cohérent, livrable, **vérifiable
par exécution réelle**, avec sa preuve de fini. Règles d'ordre :

1. **Producteur avant consommateur** : une tranche qui produit des données précède
   celles qui les consomment ;
2. **Le plus risqué en dernier de vague** : dans un groupe de tranches lancées
   ensemble, la plus incertaine part en dernier — elle bénéficie d'un socle
   stabilisé et ne bloque pas les autres.

## Phase 4 — Construction

Pour chaque tranche, la boucle est invariante :

1. **Spec gelée** ([template](../template/docs/specs/TEMPLATE_SPEC.md), skill
   [`rediger-spec`](../template/.agents/skills/rediger-spec/SKILL.md)) : objectif,
   invariants, conception, **checklist d'acceptation vérifiable par exécution**,
   périmètre de fichiers, plan de tâches. Les questions au PO se posent **avant**
   le gel, pas pendant le build.
2. **Gate de readiness** PASS / CONCERNS / FAIL — auto-évaluation avant la première
   ligne de code ([04_QUALITE.md](04_QUALITE.md)).
3. **Build contre la checklist**, dans une session au périmètre déclaré
   ([03_SESSIONS.md](03_SESSIONS.md), skill
   [`lancer-chantier`](../template/.agents/skills/lancer-chantier/SKILL.md)).
4. **Preuves** par exécution réelle — tests réels, parcours réels, données réelles.
5. **PR** draft d'abord, citant la checklist (`§X.Y → ✅`) avec preuves ; revue
   adversariale sur les sujets non triviaux ; merge par l'agent quand la PR est
   verte et relue ([05_GIT_PR.md](05_GIT_PR.md)).

**Séquentiel d'abord, parallèle ensuite.** Les premières tranches — le socle — se
construisent une par une. Quand le socle est stable, on passe au travail parallèle
par chantiers : board, périmètres exclusifs, jetons, orchestrateur
([06_PARALLELISME.md](06_PARALLELISME.md)). Si le produit a une interface, la
méthode design s'applique dès cette phase ([11_DESIGN_PRODUIT.md](11_DESIGN_PRODUIT.md)).

## Phase 5 — Recette

Avant chaque bascule de palier : passe exhaustive **par exécution réelle** sur la
grille surfaces × rôles × viewports (× langues si i18n), conduite par une session
dédiée (skill [`recette`](../template/.agents/skills/recette/SKILL.md)). Les
corrections triviales sont appliquées inline et listées ; tout le reste est
**consigné** (sévérité + `fichier:ligne`) et routé en chantiers. Le verdict
appartient au PO, sur la base du rapport ([04_QUALITE.md](04_QUALITE.md)).

## Phase 6 — Livraison

L'ouverture se fait **par paliers**, pilotés dans
[docs/GO_LIVE.md](../template/docs/GO_LIVE.md) : palier courant, bloqueur n°1,
prochaine bascule. Tout geste irréversible (prod, données réelles, messages
externes, dépenses) passe par un **runbook écrit à froid** — document de
compréhension, zéro exécution — puis un **GO humain explicite**, phase par phase
([07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md)). La définition de fini d'un
composant en production inclut son runbook ([12_EXPLOITATION.md](12_EXPLOITATION.md)).

## Phase 7 — Exploitation

La méthode ne s'arrête pas au déploiement : observabilité minimale dès la V1,
gestion d'incident, maintenance des dépendances, churn surveillé comme signal
([12_EXPLOITATION.md](12_EXPLOITATION.md)). Les retours d'usage — SAV compris —
alimentent les `RETOURS_PO` et relancent la boucle : retour gelé → cartographie →
décision → chantier → correction prouvée.

---

## Les deux routes

Tout ne mérite pas le cycle complet. IZIDEV définit deux routes — et le critère de
choix est explicite, pas laissé au ressenti.

**La voie complète** — spec gelée dans `docs/specs/` → gate → chantier → revue →
recette. Pour tout ce qui est structurant.

**La voie rapide** — pour le bugfix et la petite feature : la spec est une
**mini-spec dans la description de la PR** — objectif (2-3 lignes), comportement
actuel vs attendu s'il s'agit d'un bug, checklist d'acceptation courte mais
**vérifiable par exécution**, périmètre de fichiers. Les garde-fous ne sautent
pas : la mini-checklist est écrite **avant** le code, la PR reste draft d'abord,
l'exécution réelle reste exigée.

| Critère | Voie rapide autorisée si… | Voie complète dès que… |
|---|---|---|
| **Irréversibilité** | tout est annulable par revert | migration destructive, données réelles, prod, dépense, message externe |
| **Surface** | un module, peu de fichiers, hors fichiers chauds | transverse, plusieurs modules, fichiers partagés |
| **Nouveauté** | pattern déjà établi dans le repo | nouveau pattern, nouvelle dépendance, nouveau service externe |
| **Risque** | un échec serait immédiatement visible et réparable | un échec pourrait être silencieux (sécurité, données, argent) |

**Un seul critère dans la colonne de droite impose la voie complète. En cas de
doute : voie complète.** Leçon de l'écosystème 2026 (relevée le 2026-07-05) : BMAD
n'a introduit sa voie rapide qu'en v6, après les critiques sur sa lourdeur ; Kiro
propose un « Quick Plan » **sans gate**, que la méthode rejette — la voie rapide
d'IZIDEV réduit la cérémonie, jamais le gel de la checklist.

## L'exploration (spike) — hors routes

Les deux routes régissent le code **destiné à `main`**. L'exploration — le
« spike » — est l'espace assumé du code qui n'y est PAS destiné : apprendre
avant de décider — tester une approche, une API, la faisabilité d'une idée.
Elle est disponible **à toute phase, y compris avant le cadrage** : au stade
« idée », un spike sert précisément à vérifier qu'une intuition tient avant de
lui payer une session de cadrage (M-010).

Quatre règles, aucune cérémonie :

1. **Déclarée en une ligne avant de commencer** — objectif + limite de temps
   (dans le chat ; dans le journal si le repo existe déjà).
2. **Code jetable, clairement séparé** : branche `spike/<sujet>`, répertoire
   hors repo ou bac à sable — **jamais mergé tel quel sur `main`**. Ce qui
   mérite d'être gardé est re-fait par une des deux routes ; le spike sert
   alors de brouillon, pas de livraison.
3. **Le livrable est l'apprentissage, pas le code** : 3 à 5 lignes consignées
   (journal, ou directement la spec qui en découle) — ce qui marche, ce qui ne
   marche pas, la décision que ça éclaire. Un spike non consigné n'a pas existé.
4. **Les interdits absolus s'appliquent inchangés** : secrets, production,
   dépense, données réelles, message externe. La liberté porte sur la forme du
   travail, jamais sur l'irréversible.

## Tableau récapitulatif : phase × artefacts × qui

| Phase | Artefacts produits | Qui écrit | Qui décide |
|---|---|---|---|
| Amorçage | repo + `template/` rempli, CI active | le collaborateur et son agent | — |
| Cadrage | `docs/cadrage/00→04` gelés, `AGENTS.md`, décisions initiales | l'agent rédige | le PO arbitre et gèle |
| Découpage | `docs/cadrage/05_SLICES.md` | l'agent propose | le PO valide ordre et périmètres |
| Construction | specs, `C-XX.md`, board, code + tests, PR | sessions de chantier ; ORCH coordonne | gate de readiness ; l'agent merge le réversible |
| Recette | `docs/RECETTE_<date>.md` | session de recette | le PO (verdict de palier) |
| Livraison | `docs/GO_LIVE.md`, runbooks | l'agent rédige, l'ORCH consolide | GO humain sur chaque irréversible |
| Exploitation | runbooks, `JOURNAL` `[méta]`, `RETOURS_PO`, veille | toutes les sessions | le PO arbitre les priorités |

Chaque artefact de ce tableau est décrit — rôle, structure, règle d'or — dans
[02_ARTEFACTS.md](02_ARTEFACTS.md).
