# Onboarding — rejoindre un projet IZIDEV

> Pour le collaborateur qui arrive **jour 1** sur un projet conduit avec
> IZIDEV, sans rien connaître de la méthode. Objectif de la semaine 1 : un
> premier chantier mergé, dans les règles. Si vous cherchez à **créer** un
> projet, ce n'est pas ici : voir [DEMARRER_UN_PROJET.md](DEMARRER_UN_PROJET.md).

## Le renversement à comprendre d'abord (10 minutes)

Sur un projet classique, la mémoire du projet est dans la tête des gens. Ici :
**le repo est le cerveau, les sessions sont des mains.** Toute décision, tout
état, toute preuve vit dans des fichiers versionnés ; une session de travail —
la vôtre avec votre agent IA comprise — est **jetable et remplaçable**. Deux
conséquences pratiques pour vous :

1. **On ne vous demandera jamais de vous souvenir de quoi que ce soit.** Tout
   ce que vous devez savoir est écrit ; tout ce que vous apprenez doit être
   écrit. Une décision prise à l'oral ou dans un chat et non consignée le jour
   même **n'existe pas**.
2. **La consignation n'est pas de la paperasse, c'est le travail.** Une tâche
   dont l'état n'est pas dans le repo n'est pas finie — même si le code est
   mergé.

Le pourquoi complet, avec les incidents réels qui ont forgé ces règles, est
dans le [manifeste](../methode/00_MANIFESTE.md).

## Jour 1, matin — lire (2 heures, pas plus)

Dans cet ordre :

1. [methode/00_MANIFESTE.md](../methode/00_MANIFESTE.md) — les six principes
   et d'où ils viennent.
2. [methode/01_CYCLE_DE_VIE.md](../methode/01_CYCLE_DE_VIE.md) — les phases
   d'un projet et les **deux routes** (voie complète / voie rapide).
3. **L'`AGENTS.md` de VOTRE projet** (à la racine du repo du projet, pas
   d'izidev) — la constitution locale : stack, conventions, interdits, qui est
   le PO. C'est le document qui vous engage.
4. En survol : [methode/03_SESSIONS.md](../methode/03_SESSIONS.md) (les
   rituels de session — vous les pratiquerez l'après-midi), puis le
   `SESSION_STATE.md` du projet et la spec active, pour savoir où en est le
   produit.

**Ne lisez pas tout `methode/` le premier jour.** Les autres documents
(qualité, git, parallélisme, sécurité…) se lisent quand le travail les
convoque — chaque document dit ce qu'il régit et renvoie aux autres.

## Jour 1, après-midi — outiller et pratiquer

1. **Installez et configurez votre outil IA.** N'importe lequel : la méthode
   est écrite pour être lue par tous les agents. Guide par outil :
   [Claude Code](outils/claude-code.md) · [Codex](outils/codex.md) ·
   [Gemini CLI](outils/gemini-cli.md) ·
   [Cursor, Copilot et les autres](outils/autres-outils.md).
2. **Clonez le repo du projet** et vérifiez que votre outil lit la
   constitution : demandez-lui « quel est le rituel de démarrage de ce
   projet ? » — la bonne réponse commence par `SESSION_STATE.md`.
3. **Première session, en rôle étude (lecture seule).** Lancez le skill
   [`demarrer-session`](../template/.agents/skills/demarrer-session/SKILL.md)
   (ou collez son contenu comme prompt) et déroulez le rituel jusqu'à sa
   sortie obligatoire : un **résumé d'état** + un **plan de session**. Faites
   relire ce résumé à un collaborateur en place ou au PO : c'est le test que
   vous avez compris où en est le projet.
4. **Clôturez proprement, même cette session-là** : skill
   [`clore-session`](../template/.agents/skills/clore-session/SKILL.md),
   **prompt de reprise collé dans le chat**. Le rituel de clôture s'apprend le
   jour 1, sur une session sans enjeu — pas le jour où votre session de
   chantier sature à 19 h.

## Semaine 1 — le premier chantier : cadré et PETIT

On apprend la méthode en la pratiquant, pas en la relisant. Votre premier
chantier est choisi **avec** un collaborateur en place ou le PO, selon trois
critères :

1. **Petit** : un bugfix ou une petite feature — souvent la
   [voie rapide](../methode/01_CYCLE_DE_VIE.md) (mini-spec dans la PR)
   suffit ; sinon une spec courte.
2. **Réversible et à périmètre étroit** : pas de migration destructive, pas de
   fichier chaud, pas de jeton de ressource exclusive.
3. **Sous revue croisée** : un collaborateur en place relit votre PR avant le
   merge ([07_ROLES_GOUVERNANCE.md](../methode/07_ROLES_GOUVERNANCE.md)) —
   c'est le canal de transmission de la méthode, pas une défiance.

Et vous déroulez **toutes** les étapes, sans en sauter : claim sur le board →
`C-XX.md` créé → branche + PR draft tôt → checklist gelée AVANT le code →
build contre la checklist → **preuves par exécution réelle** → PR qui cite la
checklist (`§X.Y → ✅`) → revue → merge → bilan. L'objectif de la semaine
n'est pas le volume : c'est d'avoir **vécu la boucle complète une fois**.

## Ce qu'on attend de vous

1. **Des preuves, pas des affirmations.** « Le build passe » ≠ « la feature
   marche ». Toute case cochée porte sa preuve d'exécution réelle — c'est LA
   règle dure ([04_QUALITE.md](../methode/04_QUALITE.md)), née d'un faux
   « 12/12 » sur le projet pilote.
2. **La consignation le jour même** : décisions, validations reçues dans le
   chat, écarts constatés. Le repo d'abord, la mémoire jamais.
3. **Des questions groupées, avec recommandation.** Le PO « préfère répondre
   à dix questions que re-faire un module mal compris » — mais en un lot, pas
   en gouttes, et chaque question arrive avec votre proposition argumentée.
   Non bloquant → `docs/PENDING_PO.md`.
4. **Le prompt de reprise à chaque clôture**, collé dans le chat, même sur un
   blocage. C'est lui qui rend votre session remplaçable.
5. **Rester dans le périmètre déclaré.** Hors périmètre : on signale, on ne
   fait pas.

## Ce que vous ne faites JAMAIS sans GO explicite du PO

Les cinq classes ([07_ROLES_GOUVERNANCE.md](../methode/07_ROLES_GOUVERNANCE.md)) :
**production · dépense · message externe (vraies personnes) · suppression de
données · changement de périmètre.** Le silence ne vaut jamais GO ; un GO
est tracé (décision datée). S'y ajoutent les interdits absolus de l'`AGENTS.md`
du projet — notamment : jamais de push direct sur `main`, jamais désactiver ou
affaiblir un garde-fou CI, jamais un secret dans un commit, un log ou un chat.

## FAQ du nouvel arrivant

**« Mon outil IA n'est pas Claude Code, je peux quand même ? »**
Oui. Les artefacts sont du Markdown standard, lus nativement par Codex, Gemini
CLI, Cursor, Copilot… (voir [guides/outils](outils/autres-outils.md)). Au pire,
le contenu d'un skill se colle comme prompt dans n'importe quel chat.

**« Ma session sature (l'agent oublie le début, relit en boucle). »**
C'est le fonctionnement **nominal**, pas un échec
([03_SESSIONS.md](../methode/03_SESSIONS.md)) : clôture propre, prompt de
reprise `C-XX.(n+1)`, session neuve qui colle le prompt et repart.

**« Le PO m'a validé un truc à l'oral / dans le chat. »**
Re-consignez-le dans le repo **le jour même** (décision datée). Sinon cette
validation meurt avec la conversation — le projet pilote en a perdu ainsi.

**« Je pense qu'une décision gelée est mauvaise. »**
Les décisions gelées sont **challengeables** : proposez, faites arbitrer,
re-consignez (la nouvelle décision cite celle qu'elle remplace). Ce qui est
interdit, c'est de contourner en silence.

**« La ligne du board de mon chantier est déjà EN COURS avec une PR d'un
autre. »**
Claim anti-doublon : **arrêtez-vous et signalez-le** — un chantier = une seule
session vivante à la fois ([06_PARALLELISME.md](../methode/06_PARALLELISME.md)).

**« Qui merge ma PR ? »**
L'agent lui-même, quand elle est verte, relue et que les preuves sont citées —
on n'attend pas pour rien. Le GO humain est réservé à l'irréversible
([05_GIT_PR.md](../methode/05_GIT_PR.md)).

**« Par quoi je commence chaque session ? »**
Le rituel court : `SESSION_STATE.md` puis la spec ou le chantier actif. Le
rituel complet (décisions, cadrage, journal) seulement en début de chantier ou
après une longue absence ([03_SESSIONS.md](../methode/03_SESSIONS.md)).

**« J'ai collé une clé API dans le chat / trouvé un secret dans le code. »**
La clé est **compromise** : révoquer + recréer immédiatement, puis le signaler
et le consigner (`[méta]` au journal). Pas de honte à avoir — l'incident est
arrivé au projet pilote, la règle vient de là
([09_SECURITE.md](../methode/09_SECURITE.md)).

**« Qu'est-ce qu'un ORCH, un jeton, une vague ? »**
Le vocabulaire du travail parallèle — vous n'en aurez pas besoin la première
semaine. Le jour où on vous confie un chantier dans une vague :
[06_PARALLELISME.md](../methode/06_PARALLELISME.md).
