# La veille

> **Ce que ce document régit :** la discipline de fraîcheur — quand et comment
> vérifier avant d'affirmer, comment une veille devient un artefact et une
> décision, comment la fraîcheur des dépendances est gérée.
> **Ce qu'il ne régit pas :** l'état de l'art outillage lui-même (voir
> [08_MULTI_OUTILS_IA.md](08_MULTI_OUTILS_IA.md)), ni la structure de l'artefact
> de veille (voir [02_ARTEFACTS.md](02_ARTEFACTS.md)).

## 1. Le knowledge cutoff est une dette permanente

Tout modèle a une date de coupure de connaissances ; l'écosystème, lui, bouge
chaque semaine. Un agent qui répond de mémoire sur un outil externe répond
**du passé avec l'aplomb du présent** — c'est la forme la plus insidieuse du
piège « mentir sur la complétion » ([04_QUALITE.md](04_QUALITE.md)) : l'agent ne
ment pas, il est périmé, et rien dans son ton ne le signale.

Exemple grandeur nature : le 17 juin 2026, « Gemini CLI est gratuit » était un
fait exact ; le 18 juin 2026, Gemini CLI cessait de servir les tiers gratuit,
AI Pro et Ultra au profit d'Antigravity CLI
([08_MULTI_OUTILS_IA.md](08_MULTI_OUTILS_IA.md), §6). Toute méthode qui aurait
gravé ce fait sans date aurait menti dès le lendemain. **Un fait d'outillage
sans date n'est pas un fait — c'est un souvenir.**

## 2. La règle : vérifier avant d'affirmer

**Avant toute affirmation ou tout choix portant sur un outil, une API, une
bibliothèque ou un pattern externe : vérifier sur le web et citer une source
datée.** « Datée » signifie deux dates quand elles diffèrent : la date de
publication de la source et la date de consultation.

Vocabulaire **interdit sans source datée** :

- « il existe… » / « l'outil X permet… »
- « l'API expose… » / « depuis la version Y… »
- « c'est la best practice… » / « tout le monde fait… »

Ces tournures sont le symptôme exact d'une réponse de mémoire. La parade est la
même que pour la preuve d'exécution : la formulation honnête distingue **ce qui
est sourcé de ce qui ne l'est pas** (« le chemin de configuration est sourcé ;
le libellé exact du bouton ne l'est pas — à lire sur l'écran réel »).

La règle vaut dans les deux sens : elle interdit d'affirmer qu'une capacité
existe, mais aussi qu'elle **n'existe pas** — les outils gagnent des capacités
plus vite que les modèles ne l'apprennent.

## 3. La veille finit en artefact et en décision — sinon elle n'a pas eu lieu

Une vérification qui reste dans le chat meurt avec la session (principe 1 du
[manifeste](00_MANIFESTE.md)). Le circuit complet :

1. **Vérification ponctuelle** (un fait, un choix local) : la source datée est
   citée **là où le fait est utilisé** — section « Veille — sources datées »
   de la spec, ligne de décision, commentaire de PR.
2. **Sujet structurant** (choix de stack, changement d'outil, nouvelle API) :
   un artefact dédié `docs/VEILLE_<sujet>.md`
   ([02_ARTEFACTS.md](02_ARTEFACTS.md)) — sources datées → faits → **décisions
   repo** (ce qu'on change, ce qu'on ne change pas, pourquoi) → ce qui change
   pour les sessions.
3. **Toute conclusion actionnable devient une décision consignée** (`D-xxx` /
   `ADR-xxx`) le jour même. Une veille qui ne se termine ni en artefact ni en
   décision n'a pas eu lieu : la session suivante re-paiera la même recherche.

Les sources marquent honnêtement leur solidité : primaire (doc officielle,
annonce de l'éditeur) d'abord ; une source secondaire est signalée comme telle ;
ce qui n'a pas pu être vérifié est marqué **[non vérifié]** — jamais lissé en
certitude.

## 4. La fraîcheur des dépendances

1. **Le lockfile fait foi.** La version d'une dépendance se lit dans le
   lockfile du repo — jamais dans un document. **Aucune version n'est citée en
   dur dans les docs** : un doc qui dit « React 19 » est faux à la prochaine
   montée de version, et personne ne pensera à le corriger. On écrit
   « versions : voir lockfile ».
2. **Toute nouvelle dépendance passe par la veille** : état du projet
   (maintenance, dernière release datée), alternatives écartées et pourquoi —
   consigné dans la spec ou en décision. C'est la parade au piège nº 2 de
   l'exécutant IA (« choisir la mauvaise bibliothèque »,
   [04_QUALITE.md](04_QUALITE.md)).
3. **Les mises à jour sont un travail d'exploitation planifié**, pas un réflexe
   au fil de l'eau : fenêtres de mise à jour et veille sécurité des dépendances
   sont réglées dans [12_EXPLOITATION.md](12_EXPLOITATION.md).

## 5. La méthode s'applique la règle à elle-même

Ce repo contient des faits d'outillage datés — concentrés dans
[08_MULTI_OUTILS_IA.md](08_MULTI_OUTILS_IA.md) et les
[guides par outil](../guides/outils/autres-outils.md), tous relevés le
2026-07-05. Ils périment. Leur mise à jour suit ce document :
re-vérification sourcée, décision `M-xxx` consignée, PR
([AGENTS.md](../AGENTS.md) du repo). Si vous lisez un fait daté de plus de
quelques mois : méfiance par défaut, re-vérification avant usage.
