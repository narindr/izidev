# La sécurité

> **Ce que ce document régit :** les règles de sécurité opérationnelle de la
> méthode — secrets, scan en CI, moindre privilège, comptes de test,
> environnements, protection des données réelles, revue de durcissement,
> interdits absolus.
> **Ce qu'il ne régit pas :** le modèle d'autorisation du produit (qui voit et
> écrit quoi — défini par projet dans
> [le cadrage](../template/docs/cadrage/04_SECURITE_ACCES.md)), ni le flux git et
> la CI en général (voir [05_GIT_PR.md](05_GIT_PR.md)), ni les GO humains (voir
> [07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md)).

La leçon du projet pilote est que la sécurité y était traitée **en aval** : les
incidents étaient bien détectés, consignés et refermés — mais ils avaient eu
lieu. IZIDEV déplace ces garde-fous **en amont** : dans le template, dans la CI
du jour 1, dans les règles ci-dessous. Quand des agents exécutent vite et en
parallèle, la sécurité par relecture attentive ne suffit pas ; il faut des
règles mécaniques.

## 1. Les secrets

1. **Un secret n'est jamais commité, jamais loggé, jamais collé dans le chat.**
   Les trois canaux, pas seulement le premier : un secret dans un log ou dans
   une conversation est aussi exposé qu'un secret dans git.
2. **Une clé collée en clair = une clé COMPROMISE** : on ne débat pas, on
   révoque et on recrée, immédiatement, et on consigne l'incident (`[méta]`
   dans le journal). *Incident réel du projet pilote : une clé d'API collée en
   clair dans le chat d'une session — révoquée et recréée le jour même. La
   règle vient de là.*
3. **`.env*` est gitignored ; seul `.env.example` est versionné** — le nom
   exact de chaque variable attendue, sans valeurs réelles (factices ou vides)
   ([template/.gitignore](../template/.gitignore)). Les vrais secrets vivent
   dans le gestionnaire de secrets de la plateforme (variables d'environnement
   du déploiement, coffre du fournisseur), jamais dans le repo.
4. **Les agents n'ont pas besoin de voir les secrets.** Une session travaille
   avec `.env.example` et les noms de variables ; la valeur réelle est posée
   par un humain (ou un outil de déploiement) hors du chat.

## 2. Le scan de secrets en CI, dès le jour 1

Le kit embarque un job de **secret scanning (gitleaks)** actif dès le premier
commit ([template/.github/workflows/ci.yml](../template/.github/workflows/ci.yml)).
Ce n'est pas une option à activer « quand le projet sera sérieux » : c'est le
garde-fou le moins cher de toute la méthode, et il ne vaut que s'il précède la
première fuite. Comme tout garde-fou CI : **on en ajoute, on n'en retire
jamais** ([05_GIT_PR.md](05_GIT_PR.md)).

Si le scan sonne : traiter le secret comme compromis (règle 1.2), le purger de
l'historique si nécessaire, et chercher **pourquoi** il a atterri là — la cause
racine est souvent une règle 4 (compte de test) violée.

## 3. Le moindre privilège

1. **Les credentials à privilèges élevés ne sortent jamais des fonctions
   serveur dédiées.** Une clé d'administration (service role, clé root d'API)
   vit dans exactement UN endroit : la fonction serveur qui en a besoin. Jamais
   côté client, jamais dans un script partagé, jamais « temporairement » dans
   une variable de session.
2. **Le client n'autorise rien.** Ce que le front affiche ou masque est de
   l'UX ; l'autorisation réelle est vérifiée côté serveur (règles d'accès de la
   base, garde en tête de chaque fonction exposée). Le modèle exact est défini
   par projet au cadrage
   ([04_SECURITE_ACCES](../template/docs/cadrage/04_SECURITE_ACCES.md)).
3. **Chaque intégration reçoit le droit minimal** : un token de lecture pour
   lire, un scope par usage, jamais « la clé qui fait tout » par confort.

## 4. Les comptes de test et les fixtures

Règles nées d'un incident réel du projet pilote : un script de test avait pour
**valeur par défaut le mot de passe d'un compte réel**, committé — et le compte
a été utilisé dans un environnement quasi productif avant que les logs ne le
révèlent. La détection a fonctionné ; la prévention n'existait pas. Donc :

1. **Les mots de passe de fixtures ne sont jamais des secrets réels.** Un
   compte de test a un mot de passe de test, visiblement factice, sans aucune
   valeur hors de l'environnement de test.
2. **Jamais de défaut silencieux vers un mot de passe committé.** Un script qui
   a besoin d'un credential le lit dans l'environnement et **échoue
   explicitement** s'il est absent — il ne « dépanne » pas avec une valeur en
   dur.
3. **La politique de comptes de test est écrite au cadrage** (qui existe, dans
   quel environnement, avec quels droits, comment on les purge —
   [04_SECURITE_ACCES](../template/docs/cadrage/04_SECURITE_ACCES.md)) ; un
   compte de test n'est jamais promu en compte réel.

## 5. Les environnements : jetable d'abord, preuve, puis prod sur GO

Généralisation de la discipline de migration du projet pilote :

1. **Tout geste risqué se répète d'abord sur un environnement jetable** (base
   de dev, environnement éphémère, transaction annulée) — la répétition
   générale produit des **preuves** : sorties observées, compteurs, dry-run
   chiffré.
2. **Rien n'atteint la production hors de `main`, sur GO humain explicite**
   ([07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md)). L'irréversible se
   déroule par runbook écrit à froid, étape par étape
   ([12_EXPLOITATION.md](12_EXPLOITATION.md)).
3. **Ce qui n'a pas été répété est nommé** : le runbook liste explicitement les
   étapes jamais jouées — c'est là que l'attention humaine se concentre.

## 6. Les données réelles face aux fixtures de test

Dès qu'un environnement contient des données réelles (même « de dev »), les
tests qui écrivent deviennent un risque. Règles :

1. **Toute écriture de test dans un environnement partagé est déclarée,
   idempotente et nettoyée** — et le nettoyage est **prouvé** (requête de
   comptage avant/après, liste chiffrée), pas supposé
   ([06_PARALLELISME.md](06_PARALLELISME.md), règle R-3).
2. **Les fixtures sont marquées** (préfixe conventionnel) pour être
   identifiables et purgeables en masse ; toute purge de masse passe par un
   dry-run chiffré relu, puis un GO humain — c'est une suppression de données
   ([07_ROLES_GOUVERNANCE.md](07_ROLES_GOUVERNANCE.md)).
3. **Le vrai correctif est un environnement de test séparé** : le mélange
   données réelles / fixtures est un résiduel **assumé et daté**, pas un état
   normal — le projet pilote a payé ce mélange en purges manuelles répétées.

## 7. La revue de durcissement avant l'ouverture

**Avant toute ouverture à de vrais utilisateurs** (bascule de palier vers un
public externe), une session dédiée passe la checklist de durcissement — en
contexte frais, idéalement outillée comme une revue adversariale à lentille
sécurité ([04_QUALITE.md](04_QUALITE.md)) :

- **Surfaces publiques** : qu'est-ce qui est atteignable sans authentification ?
  Chaque endpoint, page, bucket, webhook exposé est énuméré depuis la
  configuration réelle — pas depuis la doc.
- **Self-service involontaire** : un inconnu peut-il créer un compte, réinitialiser
  un mot de passe, s'inviter dans une organisation ? Les inscriptions ouvertes
  par défaut sont le classique du genre.
- **Défauts de configuration** : modes debug, CORS permissifs, en-têtes absents,
  règles d'accès « temporaires », comptes de test encore actifs (§4).
- **Secrets et journaux** : re-scan complet, vérification que les logs de prod
  ne contiennent ni secret ni donnée personnelle inutile.

Les constats sont consignés et routés comme des restes de recette : sévérité,
`fichier:ligne` (ou ressource:paramètre), chantiers. **Le GO d'ouverture est
donné par le PO sur la base de ce rapport.**

## 8. Les interdits absolus

Le kit ([template/AGENTS.md](../template/AGENTS.md)) grave ces interdits dans la
constitution de chaque projet :

- ❌ **Désactiver ou affaiblir un garde-fou CI** « pour aller plus vite ».
- ❌ **Toucher aux ressources hors périmètre** — ressource exclusive sans son
  jeton ([06_PARALLELISME.md](06_PARALLELISME.md), règle R-2) ou ressource
  déclarée en lecture seule dans l'`AGENTS.md` du projet — le périmètre est
  déclaré, pas déduit.
- ❌ Committer, logger ou coller un secret (§1) ; committer un credential réel
  comme valeur par défaut (§4).
- ❌ Toucher à la production hors `main` et hors GO humain explicite (§5).
- ❌ Supprimer des données réelles sans dry-run chiffré relu et GO humain (§6).

Un interdit franchi n'est pas une nuance : la session s'arrête, signale, et
l'incident est consigné le jour même.
