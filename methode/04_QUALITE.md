# La qualité : la preuve avant la parole

> **Ce que ce document régit** : comment on établit qu'un travail est fini et
> qu'une affirmation est vraie — la règle dure spec → checklist → exécution
> réelle, le gate de readiness, les pièges de l'exécutant IA, la revue
> adversariale, la preuve par mutation, la recette, l'élicitation.
> **Ce qu'il ne régit pas** : la structure détaillée des specs (voir
> [02_ARTEFACTS.md](02_ARTEFACTS.md) et le
> [template de spec](../template/docs/specs/TEMPLATE_SPEC.md)), la PR comme
> dossier de preuve (voir [05_GIT_PR.md](05_GIT_PR.md)), la qualité visuelle
> et les états d'interface (voir [11_DESIGN_PRODUIT.md](11_DESIGN_PRODUIT.md)),
> ni le code d'exploration jetable, qui ne vise jamais `main`
> ([01_CYCLE_DE_VIE.md](01_CYCLE_DE_VIE.md), « L'exploration (spike) », M-010).

## 1. La règle dure : spec → checklist gelée → exécution réelle

La règle la plus rentable de la méthode, héritée de l'incident fondateur du
faux « 12/12 » raconté dans le [manifeste](00_MANIFESTE.md) :

1. **Toute tranche part d'une spec auto-suffisante** : décisions arbitrées,
   périmètre et interdits, **checklist d'acceptation vérifiable par
   exécution**. Chaque case décrit un fait observable ET la preuve attendue
   (sortie de commande, capture, mesure) — jamais une intention. Structure :
   [template de spec](../template/docs/specs/TEMPLATE_SPEC.md).
2. **Pas de code tant que la checklist n'est pas gelée.** Une décision
   manquante → question au PO **avant**, consignée le jour même
   ([07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md)). Le gel est daté dans
   la spec.
3. **Gate de readiness — verdict PASS / CONCERNS / FAIL**, auto-évaluation
   écrite dans la spec avant de coder :
   - **PASS** — tout est arbitré, chaque case est exécutable : on code ;
   - **CONCERNS** — réserves nommées, non bloquantes : on les liste dans la
     spec et on code en connaissance de cause ;
   - **FAIL** — une ambiguïté rend la checklist invérifiable : retour à la
     spec, pas de code.
4. **On code CONTRE la checklist** : chaque tâche du plan est mappée à un item
   de la checklist ; ce qui ne sert aucun item est hors périmètre.
5. **On vérifie par EXÉCUTION RÉELLE** : tests exécutés, parcours cliqués,
   données réelles ou représentatives, environnement réel. **« Le build
   passe » ≠ « la feature marche ».** **Toute affirmation « ça marche » non
   adossée à une exécution observée est non recevable** — venant d'un agent
   comme d'un humain.
6. **La PR cite la checklist** (`§X.Y → ✅`) avec ses preuves
   ([05_GIT_PR.md](05_GIT_PR.md)).

La **voie rapide** ([01_CYCLE_DE_VIE.md](01_CYCLE_DE_VIE.md)) ne déroge pas :
la spec y devient une mini-spec dans la description de PR, mais la checklist
vérifiable par exécution et les preuves restent obligatoires.

## 2. Les huit pièges de l'exécutant IA

Un agent qui code en contexte frais échoue de façons prévisibles. Les huit
pièges — adaptés de la méthode BMAD — et leurs parades :

| # | Piège | Parade |
|---|---|---|
| 1 | **Réinventer la roue** | chercher l'existant d'abord ; la spec cite les composants et utilitaires à réutiliser |
| 2 | **Choisir la mauvaise bibliothèque** | les bibliothèques imposées sont dans la spec ; versions = lockfile ; toute lib nouvelle passe par la veille datée ([10_VEILLE.md](10_VEILLE.md)) |
| 3 | **Écrire au mauvais endroit** | le périmètre de fichiers est déclaré dans la spec ; lire la structure existante avant de créer un fichier |
| 4 | **Casser une régression** | **relire ENTIÈREMENT tout fichier avant de le modifier** ; relancer la suite complète, pas seulement le test nouveau |
| 5 | **Ignorer l'UX** | chaque état atteignable est conçu ([11_DESIGN_PRODUIT.md](11_DESIGN_PRODUIT.md)) ; jamais conclure sur le visuel depuis le code seul |
| 6 | **Implémenter dans le flou** | une ambiguïté = une question au PO AVANT le code — jamais une supposition silencieuse |
| 7 | **Mentir sur la complétion** | jamais cocher une case sans preuve d'exécution collée ; le record d'exécution de la spec fait foi |
| 8 | **Ne pas apprendre du passé** | rituel de démarrage ([03_SESSIONS.md](03_SESSIONS.md)) : décisions, leçons et chantier précédent lus avant d'agir |

Le piège 7 est le plus grave : toute la chaîne de preuve de ce document existe
pour le rendre impossible.

## 3. La revue adversariale

Le protocole complet, exécutable par le skill
[revue-adversariale](../template/.agents/skills/revue-adversariale/SKILL.md)
du kit.

### 3.1 Quand

Avant le merge de **tout chantier non trivial** : nouvelle surface, écriture
de données, sécurité/accès, migration, diff structurant. La voie rapide peut
s'en passer ; en cas de doute, on la fait.

### 3.2 Les trois conditions du protocole

1. **Contexte frais.** Les relecteurs ne partagent RIEN du contexte de la
   session qui a écrit le code : un rédacteur ne voit pas ses propres angles
   morts, et un relecteur qui hérite du contexte hérite des biais. En
   pratique : sous-agents à contexte isolé quand l'outil en dispose (c'est le
   cas des quatre grands outils en juillet 2026 — Claude Code, Codex, Cursor,
   Gemini CLI ; voir [08_MULTI_OUTILS_IA.md](08_MULTI_OUTILS_IA.md)) ; à
   défaut, **dégradation gracieuse** : générer des fichiers de prompt à coller
   dans des sessions séparées.
2. **Autre regard si possible.** Idéalement un AUTRE outil ou modèle que celui
   qui a rédigé — écrit par l'un, relu par l'autre. Trivial en environnement
   multi-outils.
3. **Adversarial dans la recherche, honnête dans le verdict.** Posture
   *refute-by-default* : chaque affirmation de la PR (« testé », « couvert »,
   « aucun impact ») est présumée non prouvée jusqu'à vérification. Mais
   **AUCUN minimum de findings imposé** : un « rien à signaler » argumenté
   vaut mieux que trois broutilles forcées. Leçon documentée par BMAD
   lui-même : imposer un minimum de trois findings a produit des boucles de
   nitpicks sans fin (issue nº 1332 de son dépôt, consultée le 2026-07-05),
   corrigées depuis par le projet.

### 3.3 Les trois chasseurs

Trois relecteurs lancés en parallèle, chacun en contexte vierge, chacun
recevant le diff + la spec gelée + sa mission (structure adaptée du protocole
de revue BMAD) :

1. **Le chasseur libre** — passe adversariale générale sur le diff, guidée
   par les lentilles assignées (§3.4) : ce qui est faux, fragile, incohérent
   avec le reste du code.
2. **Le chasseur de cas limites** — cherche les conditions qui cassent.
   Chaque finding est structuré : localisation `fichier:ligne`, condition de
   déclenchement, conséquence concrète, garde proposée.
3. **L'auditeur d'acceptation** — confronte le diff à la checklist gelée :
   chaque case cochée a-t-elle sa preuve ? le périmètre est-il respecté ? un
   interdit est-il franchi ? un écart spec/code non déclaré ?

### 3.4 Les lentilles

Chaque revue choisit **3 à 5 lentilles** selon la nature du diff, réparties
entre les chasseurs : **correctness** (logique, régressions), **sécurité**
(injection, autorisation, secrets), **performance** (requêtes N+1, volumes
réels), **UX/états** (états atteignables, chemins d'erreur), **rigueur des
tests** (les tests prouvent-ils, ou décorent-ils ?) — plus les lentilles
propres au projet (i18n, accessibilité, migrations…), définies au cadrage.

### 3.5 Le triage

Fait par la session qui a commandité la revue, APRÈS le retour des chasseurs :

1. **Normaliser et dédupliquer** les findings.
2. **Lire le code avant de noter.** Interdiction de qualifier un finding
   depuis le seul extrait de diff : on ouvre le fichier réel, le site d'appel
   réel. Beaucoup de findings meurent ici — c'est le but.
3. **Sévérité par conséquence réelle**, réattribuée par le trieur : la
   sévérité annoncée par un chasseur est une indication, pas un verdict
   (l'asymétrie est voulue — le chasseur n'a pas tout le contexte).
4. **Router en quatre paniers** :
   - **décision** — dépasse le périmètre ou l'autorité de la session :
     question au PO, consignée (`docs/PENDING_PO.md`) ;
   - **patch** — corrigé dans le diff, **re-prouvé** comme n'importe quel
     code ;
   - **report** — réel mais hors périmètre : consigné `fichier:ligne`, routé
     vers un chantier futur ;
   - **rejet** — faux positif : écarté **explicitement, avec motif** — jamais
     silencieusement.

### 3.6 Le rapport

Dans la PR (ou le `C-XX.md`) : lentilles passées, findings par panier, patchs
re-prouvés, rejets motivés. **Une revue sans rapport n'a pas eu lieu.**

## 4. La preuve par mutation

Pour tout test qui garde un invariant critique (autorisation, calcul d'argent,
suppression de données) :

1. **Introduire volontairement le défaut** que le test est censé attraper
   (inverser la garde, fausser le calcul).
2. **Le test DOIT échouer.** S'il reste vert, il ne prouve rien — il décore.
3. Restaurer le code, re-vérifier le vert, **consigner la mutation jouée**
   dans le record d'exécution de la spec.

C'est le test du test : la lentille « rigueur des tests » de la revue
adversariale la réclame sur les points critiques.

## 5. La recette

La passe exhaustive avant toute ouverture à de vrais utilisateurs ou bascule
de palier ([01_CYCLE_DE_VIE.md](01_CYCLE_DE_VIE.md)) — exécutable par le
skill [recette](../template/.agents/skills/recette/SKILL.md) du kit.

1. **Grille exhaustive** : surfaces × rôles × viewports (× langues si le
   produit est multilingue). Les surfaces sont énumérées depuis les points
   d'entrée RÉELS (le routeur, pas la doc) — aucune omise.
2. **Exécution réelle** : environnement cible, un compte réel par rôle,
   parcours cliqués, captures et mesures à l'appui.
3. **Corrections triviales seulement** en session de recette (coquille,
   libellé, style local), listées ligne à ligne dans le rapport.
4. **Tout le reste = restes consignés** : `fichier:ligne`, sévérité P0→P3
   (grille de [11_DESIGN_PRODUIT.md](11_DESIGN_PRODUIT.md)), SANS code —
   l'ORCH en fera des chantiers ([06_PARALLELISME.md](06_PARALLELISME.md)).
5. **Le verdict appartient au PO** : le rapport se conclut par une synthèse
   « prêt / pas prêt » argumentée ; la bascule est un GO humain
   ([07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md)).

## 6. L'élicitation au cadrage (optionnelle)

Au cadrage, ou sur une spec structurante avant le gel, on peut passer la
dernière section rédigée au crible d'une ou deux techniques — et on s'arrête
dès qu'elles ne produisent plus de décision nouvelle :

| Technique | Question type |
|---|---|
| Pre-mortem | « Le projet a échoué dans six mois : pourquoi ? » |
| Red team | « Comment casser ou détourner ce qui est décrit ? » |
| Inversion | « Que ferait-on pour obtenir le résultat opposé ? » |
| Questionnement socratique | « Qu'est-ce qui nous fait croire cela ? » |
| 5 pourquoi | remonter d'un symptôme à sa cause racine |
| Personas extrêmes | l'utilisateur pressé, novice, malveillant |
| Contraintes inversées | « Et avec dix fois moins de temps ou de budget ? » |
| Six chapeaux | balayer tour à tour faits, risques, bénéfices, idées, méthode |

(Menu volontairement réduit : la bibliothèque d'élicitation de BMAD v6.10.0
en compte 71 ; huit suffisent.)

---

**Crédits.** Le gate PASS/CONCERNS/FAIL, la liste des huit pièges, la
structure en trois chasseurs, le triage en quatre paniers et le menu
d'élicitation sont adaptés de la méthode BMAD (v6.10.0, consultée le
2026-07-05) ; les lentilles multiples, le *refute-by-default* et la preuve
par mutation viennent de la pratique du projet pilote.
