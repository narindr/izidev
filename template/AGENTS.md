> ⚠️ TEMPLATE — remplacez les `{{…}}` puis supprimez ce bandeau.
> Comment adapter : remplissez §1 à l'amorçage ; complétez §2, §6 et §7 en
> session de cadrage (ils sont marqués « à adapter ») ; le reste est la méthode
> et ne se modifie que sur décision consignée. Les liens `../methode/…`
> pointent vers le repo izidev : une fois le kit copié dans votre projet,
> gardez-les comme références bibliographiques (méthode IZIDEV) ou remplacez-les
> par l'URL du repo izidev.

# AGENTS.md — {{PROJET}}

> **Source unique pour tout agent (IA ou humain) sur ce repo.** Les wrappers
> d'outil ([CLAUDE.md](CLAUDE.md)) ne font que pointer ici — zéro duplication.
> **Une règle absente de ce fichier (ou d'un document qu'il désigne) n'engage
> personne.**

## §0 — Principes (avant d'agir)

1. **Le repo est le cerveau, les sessions sont des mains.** Si ce n'est pas
   dans le repo, ça n'existe pas ; toute session est jetable et remplaçable.
2. **Réflexion d'abord, action ensuite.** Pas de code sur une décision non gelée.
3. **La preuve avant la parole.** « Le build passe » ≠ « la feature marche ».
4. **Le temps humain est rare, le temps machine ne l'est pas.** L'humain
   arbitre, la machine exécute et prouve.
5. **Retirer la complexité.** Le plus petit changement cohérent.
6. **La méthode s'applique à elle-même.** Elle évolue par PR et décision
   consignée — jamais par contournement silencieux.

Le pourquoi de chaque principe : [méthode IZIDEV, manifeste](../methode/00_MANIFESTE.md).

## §1 — Identité du projet (à remplir à l'amorçage)

- **Produit** : {{PROJET}} — <ce que fait le produit, en 2 lignes : pour qui,
  quel travail il accomplit>.
- **Utilisateurs / rôles** : <les rôles réels — ex. interne, agent, client>.
- **PO** : {{PO}} — arbitre l'irréversible et le transverse (§11).
- **Statut** : cadrage — pas encore de code applicatif. <À tenir à jour ;
  distance au fonctionnel : [docs/GO_LIVE.md](docs/GO_LIVE.md).>

## §2 — Stack (résumé — à adapter au cadrage)

- {{STACK}} — <une ligne par grande brique : front, back, données, hébergement>.
- **Versions = lockfile.** Jamais un numéro de version en dur dans un document.
- Les choix, leurs raisons et les environnements :
  [docs/cadrage/01_STACK.md](docs/cadrage/01_STACK.md).

## §3 — Rituel de démarrage

**Court (toute session)** :
1. [SESSION_STATE.md](SESSION_STATE.md) — état courant unique.
2. La spec ou le chantier actif (`docs/specs/`, `docs/chantiers/C-XX.md`).

**Complet (début de chantier, session ORCH, reprise après interruption)** —
s'ajoutent :
3. [docs/DECISIONS.md](docs/DECISIONS.md) — les décisions qui bornent le travail.
4. `docs/cadrage/` — au minimum les documents du sujet traité.
5. `tail -50 docs/JOURNAL.md` + `git log --oneline -10` + `git status`.

**Mode chantier** — s'ajoutent : [docs/CHANTIERS.md](docs/CHANTIERS.md)
(règles R-1 → R-6), SA ligne du board, et le **claim anti-doublon** : chantier
déjà `EN COURS` porté par un autre → s'arrêter et le signaler.

**Étape 0 (session touchant une ressource exclusive, session ORCH)** :
re-vérifier l'état RÉEL de la ressource par l'outillage avant tout travail.
**Outillage indisponible → s'arrêter et le dire** — on ne travaille jamais à
l'aveugle sur une ressource partagée.

**Rituel de clôture (toute session)** : MAJ des artefacts du rôle + commit/push
+ **prompt de reprise collé dans le chat** — livrable obligatoire, même sur
blocage. Les procédures exécutables (démarrer/clore, cadrer, spec, chantier,
revue, recette, ORCH) : les **8 skills** de `.agents/skills/` — lisibles et
collables comme prompts si l'outil ne les charge pas.

## §4 — Hiérarchie des sources de vérité

| Sujet | Qui fait foi |
|---|---|
| Règles du projet | ce fichier |
| État courant, prochaines actions | [SESSION_STATE.md](SESSION_STATE.md) |
| Décisions (produit et technique) | [docs/DECISIONS.md](docs/DECISIONS.md) |
| Périmètre, paliers, non-objectifs | [docs/cadrage/00_PERIMETRE.md](docs/cadrage/00_PERIMETRE.md) |
| Stack, environnements, ressources exclusives | [docs/cadrage/01_STACK.md](docs/cadrage/01_STACK.md) |
| Modèle de données | [docs/cadrage/02_DONNEES.md](docs/cadrage/02_DONNEES.md) — le schéma réel prime |
| Contrat d'une tranche | sa spec `docs/specs/S<nn>_<slug>.md` |
| Attribution des chantiers et des jetons | [docs/CHANTIERS.md](docs/CHANTIERS.md) (le board) |
| Distance au fonctionnel | [docs/GO_LIVE.md](docs/GO_LIVE.md) |
| Versions des dépendances | le lockfile |
| Chronologie | [docs/JOURNAL.md](docs/JOURNAL.md) (append-only) |
| Comportement du produit | le code mergé sur `main` et son exécution réelle |

**Un document subordonné qui contredit sa source canonique est en faute** : on
suit la source, on corrige le subordonné. Source amont périmée → bandeau
« supersédé » daté + décision consignée — jamais de réécriture silencieuse.

## §5 — La règle dure : spec → checklist → exécution réelle

1. Toute tranche part d'une **spec auto-suffisante**
   ([modèle](docs/specs/TEMPLATE_SPEC.md)) : décisions arbitrées, périmètre et
   interdits, **checklist d'acceptation vérifiable par exécution**. **Pas de
   code tant que la checklist n'est pas gelée** ; décision manquante →
   question à {{PO}} **avant**, consignée le jour même.
2. Gate de readiness **PASS / CONCERNS / FAIL** écrit dans la spec avant la
   première ligne de code.
3. On code **contre** la checklist ; ce qui ne sert aucun item est hors périmètre.
4. On vérifie par **EXÉCUTION RÉELLE** — tests exécutés, parcours cliqués,
   données réelles ou représentatives. **Toute affirmation « ça marche » non
   adossée à une exécution observée est non recevable.**
5. La PR **cite la checklist** (`§X.Y → ✅`) avec ses preuves.

**Voie rapide** (bugfix, petite feature — critères :
[méthode IZIDEV, cycle de vie](../methode/01_CYCLE_DE_VIE.md)) : la spec
devient une mini-spec dans la description de PR ; la checklist gelée AVANT le
code et l'exécution réelle restent obligatoires. En cas de doute : voie complète.

**Exploration (spike)** — pour apprendre avant de décider (tester une approche,
une API, la faisabilité d'une idée) : déclarée en une ligne (objectif + limite
de temps), code jetable sur branche `spike/<sujet>` ou hors repo — **jamais
mergé tel quel** : ce qu'on garde repasse par une des deux voies ci-dessus.
Livrable : 3-5 lignes d'apprentissage consignées ([docs/JOURNAL.md](docs/JOURNAL.md)
ou la spec qui en découle). Les interdits (§10) s'appliquent inchangés.

## §6 — Environnement & données (à adapter au cadrage)

1. **Environnement de dev commun** : {{ENV_DEV}} — ressource partagée entre
   sessions ; toute écriture qui sort de son chantier est **déclarée,
   idempotente, hors fenêtre** du porteur de jeton (règle R-3 du board).
2. **Ressources exclusives (jetons)** : {{RESSOURCES_EXCLUSIVES}} — définies au
   cadrage, table dans [docs/CHANTIERS.md](docs/CHANTIERS.md) ; au plus un
   porteur par jeton et par vague ; attribués par l'ORCH, jamais auto-attribués.
3. **Migrations / changements de schéma** (si applicable) : idempotentes ;
   nouveau fichier horodaté — jamais éditer une migration appliquée ;
   roll-forward (pas de « down ») ; cycle : dry-run → apply sur {{ENV_DEV}} →
   gates verts → merge. **Rien en production hors `main`, sur GO humain.**
4. **Données réelles protégées des fixtures de test** : marqueur déclaré,
   nettoyage prouvé ([docs/cadrage/04_SECURITE_ACCES.md](docs/cadrage/04_SECURITE_ACCES.md)).

## §7 — Conventions de code (à adapter au cadrage)

1. **Gates locaux à chaque incrément** : <lint> · <typecheck> · <tests> ·
   <build> — commandes exactes à compléter ici, et câblées en CI
   ([.github/workflows/ci.yml](.github/workflows/ci.yml)).
2. Structure des dossiers, style, conventions du projet : <à compléter>.
3. **Relire ENTIÈREMENT tout fichier avant de le modifier.**
4. **Aucun chiffre placeholder** dans le produit (réel ou « — ») : un état
   vide honnête plutôt qu'un faux zéro.

## §8 — Git & PR

1. **Jamais de push direct sur `main`. PR systématique, draft d'abord**,
   ouverte tôt (elle matérialise le claim en mode chantier).
2. **Commit + push ≤ 30 minutes quand du code change** — l'assurance-vie de la
   session.
3. **Rebase sur `main` avant ready**, gates re-verts, PUIS merge. Deux PR
   prêtes en même temps → l'ordre du board fait foi.
4. **C'est l'AGENT qui merge** : PR verte + relue + preuves citées →
   draft → ready → merge. Ne pas attendre pour rien ; le GO humain est réservé
   à l'irréversible (§11).
5. Écarts et résiduels **déclarés dans la PR** — jamais découverts après merge.
6. **Ménage** : ne garder sur le remote que `main` + les branches à PR ouverte.
7. Nommage sessions / branches / PR (`[C-XX] <titre>`) :
   [docs/CHANTIERS.md](docs/CHANTIERS.md) §4.

## §9 — Sécurité

1. **Secrets jamais commités, jamais loggés, jamais collés dans le chat.**
   Une clé collée en clair = COMPROMISE → révoquer + recréer immédiatement.
2. `.env` gitignoré ; **`.env.example` (noms de variables, valeurs factices
   ou vides — jamais réelles) est le SEUL committé.**
3. **Scan de secrets en CI dès le jour 1** (gitleaks,
   [.github/workflows/ci.yml](.github/workflows/ci.yml)) — jamais désactivé.
4. **Moindre privilège** : les credentials d'administration ne sortent jamais
   des fonctions serveur dédiées ; le front n'autorise rien — l'autorisation
   fait autorité côté serveur ([docs/cadrage/04_SECURITE_ACCES.md](docs/cadrage/04_SECURITE_ACCES.md)).
5. **Comptes de test** : mots de passe de fixtures ≠ secrets réels ; **jamais
   de défaut silencieux vers un mot de passe committé.**
6. **Revue de durcissement AVANT toute ouverture à de vrais utilisateurs**
   (checklist : [docs/cadrage/04_SECURITE_ACCES.md](docs/cadrage/04_SECURITE_ACCES.md) §5).

## §10 — Interdits absolus

- ❌ Push direct sur `main` ; merge d'une PR rouge.
- ❌ Désactiver ou affaiblir un garde-fou CI « pour aller plus vite ».
- ❌ Activer un service payant sans GO humain explicite.
- ❌ Supprimer ou écraser sans avoir lu et compris ; force-push sur branche
  partagée.
- ❌ Cocher une case de checklist sans preuve d'exécution réelle.
- ❌ Affirmer qu'une capacité externe (outil, API, modèle) existe sans source
  datée fraîche.
- ❌ Toucher aux ressources en **lecture seule** : <à compléter à l'amorçage —
  projets voisins, environnements tiers… ; écrire « aucune » si vide>.

## §11 — En cas de doute : demander à {{PO}}

- **GO humain EXPLICITE** requis pour les cinq classes : **prod · dépense ·
  message externe · suppression de données** (sur liste chiffrée relue) **·
  changement de périmètre**. Le silence ne vaut jamais GO ; tout GO est tracé
  (décision `D-xxx` ou historique de [docs/GO_LIVE.md](docs/GO_LIVE.md)).
- {{PO}} **préfère répondre à dix questions que re-faire un module mal
  compris.** Questions **groupées, avec recommandation** ; non bloquant →
  [docs/PENDING_PO.md](docs/PENDING_PO.md).
- **Toute validation donnée dans le chat est re-consignée dans le repo le jour
  même** — sinon elle n'existe pas.
- **Délégations de GO** (par écrit uniquement — sans ligne ici, rien n'est
  délégué ; le délégataire trace comme le PO et ne sous-délègue pas) :

| Classe de GO | Délégataire | Limites | Décision | Depuis le |
|---|---|---|---|---|
| *(aucune)* | | | | |
